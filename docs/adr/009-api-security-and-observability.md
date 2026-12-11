# ADR 009: API Security and Observability

## Status

Accepted

## Context

The platform needs to protect authentication endpoints from excessive requests, control cross-origin browser access, trace incoming requests, and provide consistent API error responses.

## Decision

### CORS

Use a configurable allowlist of trusted origins through Spring Security.

Allow GET, POST, PUT, PATCH, DELETE, and OPTIONS methods, with Authorization and Content-Type headers.

Cache preflight responses for 3600 seconds.

### Rate Limiting

Apply IP-based rate limiting to authentication endpoints under /api/v1/auth/.

Use Caffeine Cache to maintain request counters with a configurable request limit and time window.

Return HTTP 429 with a Retry-After header when the limit is exceeded.

### Correlation IDs

Use X-Correlation-Id to identify and trace requests.

Accept valid incoming identifiers or generate a UUID when necessary.

Store the identifier in MDC and return it in the response header.

Log the request method, path, response status, and execution time without logging sensitive query strings.

### Unified Error Format

Use a consistent JSON error structure containing:

- code

- message

- timestamp

- correlationId, when available

Use GlobalExceptionHandler for application exceptions and JsonErrorWriter for security-related error responses.

## Alternatives

- Allow all origins: increases unnecessary cross-origin access.

- Disable rate limiting: leaves authentication endpoints exposed to excessive requests.

- Use distributed rate limiting: supports multiple instances but introduces additional infrastructure.

- Use independent error formats: increases client-side complexity.

- Use centralized security configuration and consistent error responses: simplifies maintenance and troubleshooting.

## Consequences

- Cross-origin access is controlled through configuration.

- Authentication endpoints are protected against excessive requests.

- Correlation IDs improve request tracing and debugging.

- Consistent error responses simplify frontend integration.

- In-memory rate limiting is local to each application instance.

- The current HTTP 429 response does not include correlationId in its JSON body.

- X-Correlation-Id is not currently included in the CORS allowed headers.

- These limitations should be reviewed in future improvements.
