# user

> Owns user profiles (`name`, `avatar_url`) keyed by opaque `internal_id`.

## Responsibilities
- Store one profile per `internal_id`, with `name`, `avatar_url`, and timestamps
- Create or update a profile on `UpsertUser`, and soft-delete it on `DeleteUser`
- Serve a profile by `internal_id` on `GetUser`

## Key Behaviors
- `UpsertUser` creates if absent, else replaces `name`/`avatar_url`, preserves `created_at`, and restores a soft-deleted profile
- `UpsertUser` verifies `internal_id` exists in identity-link before writing; a failed check writes nothing
- Soft-deleted profiles are invisible: `GetUser` and repeat `DeleteUser` return `NotFound`
- `GetUser` does not call identity-link; any valid `x-user-id` caller may read any non-deleted profile

## API

### `UpsertUser`
- **Does:** Create or update the caller's own profile
- **Permission:** `Internal`
- **Input**
  - `internal_id` (string, required) — valid non-nil UUID, trimmed
  - `name` (string, required) — trimmed, 1-100 chars, no control characters
  - `avatar_url` (string, optional) — trimmed, ≤2048 chars, no control characters; empty allowed, no URL-format check
- **Output**
  - `internal_id` — identity-link user UUID
  - `name` — profile name
  - `created_at` — creation timestamp
  - `updated_at` — last update timestamp
  - `avatar_url` — stored avatar URL, may be empty
- **Errors**
  - `Unauthenticated` — missing/invalid `x-user-id` metadata
  - `PermissionDenied` — `internal_id` does not match `x-user-id`
  - `InvalidArgument` — invalid internal_id, name, or avatar_url
  - `NotFound` — `internal_id` not found in identity-link
  - `Unavailable` — identity-link check failed; nothing written
  - `Internal` — unexpected failure
- **Notes:** `x-user-id` must equal `internal_id`; identity-link `GetByUserID` is checked before writing

### `GetUser`
- **Does:** Get a profile by `internal_id`
- **Permission:** `Internal`
- **Input**
  - `internal_id` (string, required) — valid non-nil UUID, trimmed
- **Output**
  - `internal_id` — identity-link user UUID
  - `name` — profile name
  - `created_at` — creation timestamp
  - `updated_at` — last update timestamp
  - `avatar_url` — stored avatar URL, may be empty
- **Errors**
  - `Unauthenticated` — missing/invalid `x-user-id` metadata
  - `InvalidArgument` — `internal_id` is not a valid UUID
  - `NotFound` — no non-deleted profile for `internal_id`
  - `Internal` — unexpected failure
- **Notes:** Any valid `x-user-id` caller may read any profile; responses may be cached up to `USER_CACHE_TTL` (default 30s)

### `DeleteUser`
- **Does:** Soft-delete the caller's own profile
- **Permission:** `Internal`
- **Input**
  - `internal_id` (string, required) — valid non-nil UUID, trimmed
- **Output**
  - `Empty` — `google.protobuf.Empty`, no fields
- **Errors**
  - `Unauthenticated` — missing/invalid `x-user-id` metadata
  - `PermissionDenied` — `internal_id` does not match `x-user-id`
  - `InvalidArgument` — `internal_id` is not a valid UUID
  - `NotFound` — no non-deleted profile for `internal_id`
  - `Internal` — unexpected failure
- **Notes:** `x-user-id` must equal `internal_id`; soft-delete only, restorable via `UpsertUser`

## Security
- Every `UserService` RPC requires a valid non-nil UUID in `x-user-id` metadata; missing/invalid returns `Unauthenticated`
- `UpsertUser` and `DeleteUser` require `x-user-id` to equal `internal_id`; `GetUser` allows any valid caller
- `UpsertUser` writes only after identity-link confirms `internal_id` exists; a failed check writes nothing
- No email is stored or returned; `User` contains only `internal_id`, `name`, `avatar_url`, and timestamps
- `x-user-id` is not authenticated by this service and no TLS/mTLS is used, including to identity-link; trust only backend callers on a private network

## Dependencies
| Service / Library | Why |
|-------------------|-----|
| identity-link | `internal_id` existence check before `UpsertUser` |
| PostgreSQL | Stores profiles and soft-delete state |
| `google.golang.org/grpc` | Serves `user.v1.UserService` |
| `github.com/jackc/pgx/v5` | PostgreSQL pool/driver |
| `github.com/google/uuid` | UUID parsing for `internal_id` and `x-user-id` |
| `google.golang.org/protobuf` | Proto runtime and well-known types (`Timestamp`, `Empty`) |
| `github.com/spf13/cobra` | `cmd/cli` profile CLI (upsert/get/delete commands) |
| `github.com/stretchr/testify` | Test assertions only |
| `github.com/testcontainers/testcontainers-go/modules/postgres` | Postgres integration tests only |
