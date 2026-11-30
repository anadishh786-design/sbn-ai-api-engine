# Stage 2 Decisions

## Baseline

- Student: Ann
- Stage 1 base commit: `de1a669 Harden Stage 1 API and request validation`
- Stage 2 branch: `module-01-stage-02-api-client`
- Stage 1 source and tests are preserved.

## Architecture

```text
User / CLI
  |
  | health() or ask(question)
  v
Input validator
  | rejects invalid questions before HTTP
  v
APIClient
  | HTTPX session, timeout, request ID, elapsed time
  v
Stage 1 at 127.0.0.1:8000
  |
  v
Status classifier + JSON parser + response-schema validator
  |
  v
HealthSuccess / AnswerSuccess / ClientFailure
```

### Client-server sequence

```mermaid
sequenceDiagram
    actor User
    participant CLI
    participant Client as APIClient
    participant API as Stage 1 API

    User->>CLI: Enter a question or request health
    CLI->>Client: ask(question) or health()
    alt Ask with invalid question
        Client-->>CLI: ClientFailure(VALIDATION_ERROR)
    else Health check
        Client->>API: GET /health
        API-->>Client: 200 {"status":"ok"}
        Client->>Client: Validate status
        Client-->>CLI: HealthSuccess or ClientFailure
    else Valid question
        Client->>Client: Trim and validate question
        Client->>API: POST /ask {"question":"..."}
        API-->>Client: HTTP status and JSON response
        Client->>Client: Classify status; parse and validate JSON
        Client-->>CLI: AnswerSuccess or ClientFailure
    end
    CLI-->>User: Display success or concise failure
```

### Proposed HTTP interfaces

The base URL defaults to `http://127.0.0.1:8000` and must have a valid HTTP or
HTTPS host and port. The timeout must be finite and positive. Health checks use
`GET /health` with no request body; a valid response is HTTP 200 with a JSON object
containing a non-blank `"status": "ok"`.

Question answering uses `POST /ask` with a JSON object containing one
`"question"` string. The client trims outer whitespace and accepts 1-500
characters. A valid HTTP 200 response is a JSON object with non-blank string
fields `"answer"` and `"source"`. Example:

```json
{"question": "What is an API?"}
```

```json
{"answer": "An API allows different software applications to communicate.", "source": "mock"}
```

Non-200 responses, invalid JSON, and invalid response shapes become
`ClientFailure` results; the client does not expose an error response body as
an answer.

The CLI owns presentation only. `validation.py` owns question rules.
`config.py` owns environment configuration. `api_client.py` owns HTTP
transport, status classification, JSON parsing, and response validation.

## Proposed result contract

Success:

- `HealthSuccess(status, request_id, elapsed_ms)`
- `AnswerSuccess(answer, source, request_id, elapsed_ms)`

Failure:

- `ClientFailure(category, message, request_id, elapsed_ms, http_status=None,
  retryable=False, retry_after_seconds=None)`

Questions must be strings containing 1-500 characters after outer whitespace
is removed. Answers and sources must be non-blank strings. Extra response
fields are ignored because they do not invalidate the minimum contract.

The CLI checks whether the result is `HealthSuccess` or `AnswerSuccess`;
otherwise it prints a short `ClientFailure` message. This keeps success and
failure structurally distinct and prevents malformed or unavailable responses
from appearing as answers.

## Three technical decisions

### 1. HTTPX or basic requests

HTTPX is used because it provides a reusable client, configuration timeout,
and injectable transport. A supplied HTTPX client is externally owned. A
transport supplied alone creates an internally owned client. A client created
by `APIClient` is closed by `close()` or the context manager. After `close()`,
`health()` and `ask()` return `ClientFailure` with category `CLIENT_CLOSED`;
an injected HTTPX client remains externally owned and is not closed by
`APIClient`.

### 2. What counts as a valid answer

A usable answer is a non-empty, non-blank string. The source must also be a
non-empty, non-blank string. The response must be a JSON object. HTTP 200 alone
is not enough. Extra fields are ignored.

### 3. Failure model, retries, and safe logging

Success and failure are separate dataclasses. Categories distinguish local
validation, configuration, network, timeout, HTTP, authentication, rate-limit,
server, JSON-format, and JSON-schema failures. HTTP status and retry metadata
remain separate from the answer.

### Safe logging

Logs contain operation, category, elapsed duration, and request ID. Complete
questions, generated answer text, credentials, environment values, and response
bodies are excluded. Request IDs allow troubleshooting without exposing user or
model content.

## Failure categories and retry policy

| Status or trigger | Category | Automatic POST `/ask` retry |
|---|---|---|
| Invalid question | `VALIDATION_ERROR` | No |
| Invalid configuration | `CONFIGURATION_ERROR` | No |
| Connection/DNS failure | `NETWORK_ERROR` | No |
| Read/connect/write timeout | `TIMEOUT` | No |
| 400 or 413 | `HTTP_CLIENT_ERROR` | No |
| 401 or 403 | `AUTH_ERROR` | No |
| 404 | `HTTP_CLIENT_ERROR` | No |
| 429 | `RATE_LIMIT` | No |
| 500 | `SERVER_ERROR` | No |
| 503 | `SERVICE_UNAVAILABLE` | No |
| 200 invalid JSON/HTML | `RESPONSE_FORMAT_ERROR` | No |
| 200 invalid shape | `RESPONSE_SCHEMA_ERROR` | No |

POST `/ask` is never retried automatically because an AI request may cost money
or may have completed remotely when a timeout occurs. Retry-After is advisory
metadata only and is recorded only when it is a finite, non-negative number. A
future provider could add a controlled health retry, but only as a GET and at
most once.

Logs contain operation, category, elapsed duration, and request ID. Complete
questions, generated answer text, credentials, environment values, and response
bodies are excluded. Request IDs allow troubleshooting without exposing user
or model content.

## One unresolved technical question

Can `Retry-After` for a future provider use a date more often than seconds?
This implementation records unparseable date values and omits a sleep, leaving
date parsing for a separately reviewed provider adapter.
