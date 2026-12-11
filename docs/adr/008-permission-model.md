# ADR 008: Role-Based Permission Model

## Status

Accepted

## Context

The platform allows users to contribute village information while protecting sensitive operations from unauthorized access. Reviewing contributed records, managing villages, and changing user roles require different levels of permission.

## Decision

Use Role-Based Access Control (RBAC) with Spring Security and JWT authentication.

The platform defines four roles:

- VIEWER: intended for browsing village information.

- CONTRIBUTOR: submits village-related information.

- VERIFIER: reviews contributed records.

- ADMIN: performs administrative operations and reviews records.

Newly registered users receive the CONTRIBUTOR role.

Review operations require the VERIFIER or ADMIN role. Village update and delete operations and user role changes require the ADMIN role.

Authorization is enforced on the backend using Spring Security and @PreAuthorize annotations.

Several contribution endpoints currently require authentication rather than a specific role. Their permissions must not be interpreted as CONTRIBUTOR-only restrictions.

## Alternatives

- Allow all authenticated users to perform every operation: provides insufficient protection for sensitive operations.

- Assign individual permissions to every user: increases implementation and maintenance complexity.

- Use predefined roles: provides a clear and manageable authorization model.

## Consequences

- Administrative operations are restricted to authorized administrators.

- Record verification is separated from ordinary contributions.

- Unauthorized requests are rejected by the backend.

- Permission rules can be tested through integration tests.

- Existing JWTs retain their issued role until expiration, so role changes may not take effect immediately.

- Authentication-only contribution endpoints require further review if stricter role restrictions are needed.
