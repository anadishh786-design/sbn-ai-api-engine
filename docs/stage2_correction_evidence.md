# Stage 2 Correction Evidence

## Root causes, corrections, and regression coverage

### Invalid API URLs

- **Root cause:** `urllib.parse.urlparse` can raise `ValueError` for malformed
  bracketed IPv6 URLs, while a non-numeric port can remain unnoticed until
  HTTPX builds the request URL. The configuration validator did not access the
  parsed port or normalize parser errors into `ConfigurationError`.
- **Correction:** Validate the parsed hostname and port, and convert URL parser
  errors into `ConfigurationError`. The CLI handles that configuration error
  without a traceback; direct client calls return `CONFIGURATION_ERROR`.
- **Evidence:** Regression tests cover `http://localhost:abc` and
  `http://[::1` through configuration loading, client calls, and the CLI.

### Non-finite timeouts

- **Root cause:** `nan <= 0` is false and positive infinity is greater than
  zero, so a `timeout <= 0` guard accepted both.
- **Correction:** Require the parsed timeout to be finite as well as positive.
- **Evidence:** The configuration regression test includes `nan` and `inf` and
  asserts each raises `ConfigurationError`.

### Non-finite `Retry-After`

- **Root cause:** `float()` accepts `nan` and `inf`; the negative-only check did
  not reject either value.
- **Correction:** Treat non-finite retry delays as absent advisory metadata.
- **Evidence:** Mock HTTP 429 responses with `Retry-After: nan` and
  `Retry-After: inf` assert `retry_after_seconds` is `None`.

### Calls after client close

- **Root cause:** Closing an internally owned client set its HTTPX handle to
  `None`, but `health()` and `ask()` did not check lifecycle state before using
  it, causing an unhandled `AttributeError`.
- **Correction:** Once `close()` is called, both methods return
  `ClientFailure(category="CLIENT_CLOSED")`. This is explicit and consistent
  with the client's normal result-based error handling; it also applies when
  the wrapped HTTPX client is externally owned, without closing that external
  resource.
- **Evidence:** A regression test closes the client and verifies both methods
  return `CLIENT_CLOSED` failures rather than raising.

## Complete test execution output

Command:

```text
python -m unittest discover -s tests -v
```

Output:

```text
test_connect_failure_is_network_error (test_api_client.TestHTTPAndNetworkFailures.test_connect_failure_is_network_error) ... ok
test_health_timeout_may_be_considered_retryable (test_api_client.TestHTTPAndNetworkFailures.test_health_timeout_may_be_considered_retryable) ... ok
test_http_error_statuses_are_classified (test_api_client.TestHTTPAndNetworkFailures.test_http_error_statuses_are_classified) ... ok
test_non_finite_retry_after_values_are_ignored (test_api_client.TestHTTPAndNetworkFailures.test_non_finite_retry_after_values_are_ignored) ... ok
test_rate_limit_exposes_retry_after_without_sleeping (test_api_client.TestHTTPAndNetworkFailures.test_rate_limit_exposes_retry_after_without_sleeping) ... ok
test_request_timeout_is_timeout_error (test_api_client.TestHTTPAndNetworkFailures.test_request_timeout_is_timeout_error) ... ok
test_service_unavailable_is_retryable_metadata (test_api_client.TestHTTPAndNetworkFailures.test_service_unavailable_is_retryable_metadata) ... ok
test_500_character_boundary_is_valid (test_api_client.TestInputAndConfiguration.test_500_character_boundary_is_valid) ... ok
test_501_characters_is_invalid (test_api_client.TestInputAndConfiguration.test_501_characters_is_invalid) ... ok
test_cli_reports_malformed_urls_as_configuration_errors (test_api_client.TestInputAndConfiguration.test_cli_reports_malformed_urls_as_configuration_errors) ... ok
test_empty_question_is_invalid (test_api_client.TestInputAndConfiguration.test_empty_question_is_invalid) ... ok
test_invalid_timeout_values_are_rejected (test_api_client.TestInputAndConfiguration.test_invalid_timeout_values_are_rejected) ... ok
test_invalid_url_configuration_is_a_client_failure (test_api_client.TestInputAndConfiguration.test_invalid_url_configuration_is_a_client_failure) ... ok
test_missing_and_invalid_base_urls_are_rejected (test_api_client.TestInputAndConfiguration.test_missing_and_invalid_base_urls_are_rejected) ... ok
test_non_string_question_is_invalid (test_api_client.TestInputAndConfiguration.test_non_string_question_is_invalid) ... ok
test_whitespace_question_is_invalid (test_api_client.TestInputAndConfiguration.test_whitespace_question_is_invalid) ... ok
test_invalid_json_is_format_error (test_api_client.TestMalformedResponses.test_invalid_json_is_format_error) ... ok
test_json_array_is_schema_error (test_api_client.TestMalformedResponses.test_json_array_is_schema_error) ... ok
test_malformed_health_response_is_schema_error (test_api_client.TestMalformedResponses.test_malformed_health_response_is_schema_error) ... ok
test_missing_answer_is_schema_error (test_api_client.TestMalformedResponses.test_missing_answer_is_schema_error) ... ok
test_missing_or_blank_source_is_schema_error (test_api_client.TestMalformedResponses.test_missing_or_blank_source_is_schema_error) ... ok
test_null_answer_is_schema_error (test_api_client.TestMalformedResponses.test_null_answer_is_schema_error) ... ok
test_whitespace_answer_is_schema_error (test_api_client.TestMalformedResponses.test_whitespace_answer_is_schema_error) ... ok
test_answer_request_method_url_and_body_are_correct (test_api_client.TestRequestsAndSuccess.test_answer_request_method_url_and_body_are_correct) ... ok
test_health_request_method_and_url_are_correct (test_api_client.TestRequestsAndSuccess.test_health_request_method_and_url_are_correct) ... ok
test_invalid_input_makes_no_request (test_api_client.TestRequestsAndSuccess.test_invalid_input_makes_no_request) ... ok
test_multiple_sequential_requests (test_api_client.TestRequestsAndSuccess.test_multiple_sequential_requests) ... ok
test_valid_answer_and_source_contract (test_api_client.TestRequestsAndSuccess.test_valid_answer_and_source_contract) ... ok
test_valid_health_contract (test_api_client.TestRequestsAndSuccess.test_valid_health_contract) ... ok
test_error_never_contains_secret_or_answer (test_api_client.TestSafetyAndMetadata.test_error_never_contains_secret_or_answer) ... ok
test_logs_exclude_question_and_answer (test_api_client.TestSafetyAndMetadata.test_logs_exclude_question_and_answer) ... ok
test_methods_after_close_return_client_closed_failure (test_api_client.TestSafetyAndMetadata.test_methods_after_close_return_client_closed_failure) ... ok
test_request_id_and_elapsed_duration_are_present (test_api_client.TestSafetyAndMetadata.test_request_id_and_elapsed_duration_are_present) ... ok
test_health_against_real_local_server (test_client_integration.LocalClientIntegrationTest.test_health_against_real_local_server) ... ok
test_known_question_against_real_local_server (test_client_integration.LocalClientIntegrationTest.test_known_question_against_real_local_server) ... ok
test_malformed_question_produces_http_400 (test_client_integration.LocalClientIntegrationTest.test_malformed_question_produces_http_400) ... ok
test_unknown_question_preserves_fallback (test_client_integration.LocalClientIntegrationTest.test_unknown_question_preserves_fallback) ... ok
test_empty_question_is_invalid (test_simulated_api.SimulatedAPITest.test_empty_question_is_invalid) ... ok
test_health_returns_ok (test_simulated_api.SimulatedAPITest.test_health_returns_ok) ... ok
test_known_question_returns_mock_answer (test_simulated_api.SimulatedAPITest.test_known_question_returns_mock_answer) ... ok
test_malformed_json_returns_bad_request (test_simulated_api.SimulatedAPITest.test_malformed_json_returns_bad_request) ... ok
test_missing_question_is_invalid (test_simulated_api.SimulatedAPITest.test_missing_question_is_invalid) ... ok
test_negative_content_length_is_rejected (test_simulated_api.SimulatedAPITest.test_negative_content_length_is_rejected) ... ok
test_non_string_question_is_invalid (test_simulated_api.SimulatedAPITest.test_non_string_question_is_invalid) ... ok
test_oversized_content_length_is_rejected (test_simulated_api.SimulatedAPITest.test_oversized_content_length_is_rejected) ... ok
test_unknown_question_uses_safe_fallback (test_simulated_api.SimulatedAPITest.test_unknown_question_uses_safe_fallback) ... ok
test_unknown_route_returns_not_found (test_simulated_api.SimulatedAPITest.test_unknown_route_returns_not_found) ... ok

----------------------------------------------------------------------
Ran 47 tests in 3.838s

OK
127.0.0.1 - "GET /health HTTP/1.1" 200 -
127.0.0.1 - "POST /ask HTTP/1.1" 200 -
127.0.0.1 - "POST /ask HTTP/1.1" 400 -
127.0.0.1 - "POST /ask HTTP/1.1" 200 -
127.0.0.1 - "POST /ask HTTP/1.1" 400 -
127.0.0.1 - "GET /health HTTP/1.1" 200 -
127.0.0.1 - "POST /ask HTTP/1.1" 200 -
127.0.0.1 - "POST /ask HTTP/1.1" 400 -
127.0.0.1 - "POST /ask HTTP/1.1" 400 -
127.0.0.1 - "POST /ask HTTP/1.1" 400 -
127.0.0.1 - "POST /ask HTTP/1.1" 400 -
127.0.0.1 - "POST /ask HTTP/1.1" 413 -
127.0.0.1 - "POST /ask HTTP/1.1" 200 -
127.0.0.1 - "GET /unknown HTTP/1.1" 404 -
```

## CLI interaction evidence

The CLI ran in a separate process against the live local simulated API using an
ephemeral localhost port. It exited with code `0`; both API requests returned
HTTP 200.

```text
SBN Local AI Client
Commands: health, ask, exit
> Health: ok
Request ID: 3516ccdd9b204042bdd0109372b011bf
> Question: Answer: Python is a programming language.
Source: mock
Request ID: 3c4e11a76328419c90e057263358645e
>
```

## Stage 2 AI-assistance disclosure

AI assistance (Copilot SDK in VS Code) was used to help analyze the reported
failures, draft focused regression tests and code changes, and prepare this
evidence. The student reviewed the changes, reproduced the defects before
fixing them, and ran the complete test suite and CLI verification. The student
is responsible for the submitted work.
