# identity-link

> Maps external provider identities and emails to opaque internal user IDs.

## Responsibilities
- Map `(provider, provider_subject)` pairs to opaque internal user IDs
- Resolve or create a user from a provider identity and email
- Link, unlink, and list provider accounts for a user

## Key Behaviors
- `GetOrCreate`: provider match wins; else email match links the new provider to that user; else creates a new user
- Concurrent `GetOrCreate` calls converge on one user; persistent conflict returns `Aborted`
- `LinkProvider` links only when the email hashes to the user's stored email hash; a same-user repeat link succeeds
- Unlinking the last provider is allowed; the user is not deleted and stays resolvable by email

## API

### `GetOrCreate`
- **Does:** Resolve or create the user for a provider identity and email
- **Permission:** `Internal`
- **Input**
  - `provider` (string, required) — trimmed/lowercase, 1-64 chars, `^[a-z0-9][a-z0-9._-]*$`
  - `provider_subject` (string, required) — trimmed, 1-255 chars, case preserved
  - `email` (string, required) — trimmed/lowercase, ≤320 bytes, one `@` with non-empty parts; hashed internally
- **Output**
  - `id` — internal user UUID
  - `created_at` — creation timestamp
  - `updated_at` — last update timestamp
- **Errors**
  - `InvalidArgument` — invalid provider, provider_subject, or email
  - `Aborted` — concurrent conflict after retries; retry
  - `Internal` — unexpected failure
- **Notes:** No `x-user-id` required; an existing provider link wins over the supplied email

### `GetByProvider`
- **Does:** Resolve a user by provider identity
- **Permission:** `Internal`
- **Input**
  - `provider` (string, required) — trimmed/lowercase, 1-64 chars, `^[a-z0-9][a-z0-9._-]*$`
  - `provider_subject` (string, required) — trimmed, 1-255 chars, case preserved
- **Output**
  - `id` — internal user UUID
  - `created_at` — creation timestamp
  - `updated_at` — last update timestamp
- **Errors**
  - `InvalidArgument` — invalid provider or provider_subject
  - `NotFound` — provider identity not linked
  - `Internal` — unexpected failure
- **Notes:** No `x-user-id` required

### `GetByUserID`
- **Does:** Resolve a user by internal ID
- **Permission:** `Internal`
- **Input**
  - `user_id` (string, required) — internal user UUID
- **Output**
  - `id` — internal user UUID
  - `created_at` — creation timestamp
  - `updated_at` — last update timestamp
- **Errors**
  - `Unauthenticated` — missing/invalid `x-user-id` metadata
  - `InvalidArgument` — `user_id` is not a valid UUID
  - `NotFound` — user not found
  - `Internal` — unexpected failure
- **Notes:** Requires a valid `x-user-id`; it need not equal `user_id`

### `FindByEmail`
- **Does:** Resolve a user by email, for invitation claiming / existence checks
- **Permission:** `Internal`
- **Input**
  - `email` (string, required) — trimmed/lowercase, ≤320 bytes, one `@` with non-empty parts; hashed internally
- **Output**
  - `id` — internal user UUID
  - `created_at` — creation timestamp
  - `updated_at` — last update timestamp
- **Errors**
  - `Unauthenticated` — missing/invalid `x-user-id` metadata
  - `InvalidArgument` — invalid email
  - `NotFound` — email not known
  - `Internal` — unexpected failure
- **Notes:** Requires a valid `x-user-id`; it need not equal the resolved user

### `LinkProvider`
- **Does:** Attach a provider identity to an existing user after email verification
- **Permission:** `Internal`
- **Input**
  - `user_id` (string, required) — target internal user UUID
  - `provider` (string, required) — trimmed/lowercase, 1-64 chars, `^[a-z0-9][a-z0-9._-]*$`
  - `provider_subject` (string, required) — trimmed, 1-255 chars, case preserved
  - `email` (string, required) — must hash to the user's stored email hash; hashed internally
- **Output**
  - `id` — internal user UUID
  - `created_at` — creation timestamp
  - `updated_at` — last update timestamp
- **Errors**
  - `Unauthenticated` — missing/invalid `x-user-id` metadata
  - `PermissionDenied` — `x-user-id` does not match `user_id`
  - `InvalidArgument` — invalid user_id, provider, provider_subject, or email
  - `NotFound` — user not found
  - `FailedPrecondition` — email does not match the user's stored email
  - `AlreadyExists` — provider identity linked to another user
  - `Aborted` — concurrent conflict; retry
  - `Internal` — unexpected failure
- **Notes:** `x-user-id` must equal `user_id`; repeat link for the same user succeeds

### `UnlinkProvider`
- **Does:** Remove a provider identity from its user
- **Permission:** `Internal`
- **Input**
  - `user_id` (string, required) — owner internal user UUID
  - `provider` (string, required) — trimmed/lowercase, 1-64 chars, `^[a-z0-9][a-z0-9._-]*$`
  - `provider_subject` (string, required) — trimmed, 1-255 chars, case preserved
- **Output**
  - `Empty` — `google.protobuf.Empty`, no fields
- **Errors**
  - `Unauthenticated` — missing/invalid `x-user-id` metadata
  - `PermissionDenied` — `x-user-id` does not match `user_id`
  - `InvalidArgument` — invalid user_id, provider, or provider_subject
  - `NotFound` — provider link not found for this user
  - `Internal` — unexpected failure
- **Notes:** `x-user-id` must equal `user_id`; last provider may be removed, user remains

### `ListProviders`
- **Does:** List the provider accounts attached to a user, with no email data
- **Permission:** `Internal`
- **Input**
  - `user_id` (string, required) — owner internal user UUID
- **Output**
  - `providers` — ordered by `created_at`, then `id`
  - `providers[].id` — provider account UUID
  - `providers[].provider` — normalized provider
  - `providers[].provider_subject` — provider subject
  - `providers[].created_at` — link creation timestamp
- **Errors**
  - `Unauthenticated` — missing/invalid `x-user-id` metadata
  - `InvalidArgument` — `user_id` is not a valid UUID
  - `NotFound` — user not found
  - `Internal` — unexpected failure
- **Notes:** Requires a valid `x-user-id`; empty list if the user has no providers

## Security
- Emails are stored only as HMAC-SHA256 hashes (`EMAIL_HMAC_SECRET`, ≥32 bytes); no RPC returns an email or email hash
- A valid UUID in `x-user-id` metadata is required for every RPC except `GetOrCreate` and `GetByProvider`
- `LinkProvider` and `UnlinkProvider` additionally require `x-user-id` to equal `user_id`
- `x-user-id` is not authenticated by this service and no TLS/mTLS is implemented; trust only backend callers on a private network
- Invalid input is rejected before storage, and `Internal` errors return no failure details

## Dependencies
| Service / Library | Why |
|-------------------|-----|
| PostgreSQL | Stores users, provider accounts, and email hashes |
| `google.golang.org/grpc` | Serves `identity.v1.IdentityService` |
| `github.com/jackc/pgx/v5` | PostgreSQL pool/driver |
| `github.com/google/uuid` | Internal ID generation and UUID parsing |
| `google.golang.org/protobuf` | Proto runtime and well-known types (`Timestamp`, `Empty`) |
| `github.com/testcontainers/testcontainers-go/modules/postgres` | Postgres integration tests only |
