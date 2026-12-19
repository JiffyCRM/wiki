# log

> Owns append-only, per-organization audit entries of in-org backend actions, stored as a core event row plus subject references.

## Responsibilities
- Store one entry per in-org backend action: actor, event type, organization, and affected subject references
- Serve org-scoped audit entries filtered by combinable filters (including `created_at` time bounds), sorted by time

## Key Behaviors
- Affected objects are subject rows (kind + UUID): kinds `entity`, `record`, `field`, `role`, `user`, any number per kind; absent kinds store nothing
- Supplied subject kinds must exactly match the event's required kinds; duplicates within a kind are deduplicated
- `ListLogs` authorizes via membership `log.read` for the supplied org, failing closed as `Internal` on permission-check errors
- Entries older than the retention period (default 180 days, `LOG_RETENTION_DAYS`) are purged periodically by the server process; subjects cascade

## API

### `AppendLog`
- **Does:** Append one audit entry for a completed in-org action
- **Permission:** `Internal`
- **Input**
  - `organization_id` (string, required) — trimmed non-nil UUID; the created org for `create-organization`
  - `actor_id` (string, required) — trimmed non-nil committer UUID
  - `event_type` (string, required) — `create-organization`, `create-entity`, `update-entity`, `delete-entity`, `create-field`, `update-field`, `delete-field`, `create-record`, `update-record`, `delete-record`, `create-role`, `update-role`, `delete-role`, `reorder-roles`, `assign-roles`, `remove-roles`, `remove-member`
  - `entity_ids` (repeated string, optional) — at least one required for entity/record/field events, absent otherwise
  - `record_ids` (repeated string, optional) — at least one required for record events, absent otherwise
  - `field_ids` (repeated string, optional) — at least one required for field events, absent otherwise
  - `role_ids` (repeated string, optional) — at least one required for role events except `reorder-roles`, absent otherwise
  - `target_user_ids` (repeated string, optional) — at least one required for `assign-roles`, `remove-roles`, `remove-member`
  - `is_agentic` (bool, optional) — true when performed via an agent (backend services copy it from their own RPC request field, set by the agent service); absent = `false`
- **Output**
  - `created_at` — DB timestamp assigned on append
- **Errors**
  - `Unauthenticated` — missing/invalid `x-user-id` metadata
  - `InvalidArgument` — invalid UUID, unknown `event_type`, or supplied subject kinds not matching the event's required kinds
  - `Internal` — unexpected store failure
- **Notes:** Callers append after the action succeeds, best-effort and asynchronously; entity, record, and membership mutations are wired; core row and subjects are inserted in one transaction

### `ListLogs`
- **Does:** List audit entries in an organization, newest or oldest first
- **Permission:** `log.read`
- **Input**
  - `organization_id` (string, required) — trimmed non-nil UUID
  - `filters[]` (optional) — zero or more AND filters: `event_type`/`actor_id` (`eq`/`neq`/`in`), `is_agentic` (`eq`/`neq`), `created_at` (`eq`/`neq`/`gt`/`gte`/`lt`/`lte`/`in`, RFC3339 string values; time bounds are `gte`/`lte` filters), subject selectors `entity`/`record`/`field`/`role`/`target_user` (`eq`/`neq`/`in`/`is_null`/`is_not_null`), and `involves_user` (`eq`/`neq`/`in`) which matches entries where the user is the actor OR a user subject
  - `sort_direction` (string, optional) — `asc` or `desc`, case-insensitive; absent = `desc`
  - `limit` (int32, optional) — page size; ≤0 defaults to 50, no maximum cap
  - `offset` (int32, optional) — page offset; <0 defaults to 0
- **Output**
  - `entries[].organization_id` — organization UUID
  - `entries[].actor_id` — committer UUID
  - `entries[].event_type` — event type
  - `entries[].entity_ids` — affected entity UUIDs, possibly empty
  - `entries[].record_ids` — affected record UUIDs, possibly empty
  - `entries[].field_ids` — affected field UUIDs, possibly empty
  - `entries[].role_ids` — affected role UUIDs, possibly empty
  - `entries[].target_user_ids` — affected user UUIDs, possibly empty
  - `entries[].is_agentic` — whether performed via an agent
  - `entries[].created_at` — DB timestamp
  - `total_count` — total matching entries
- **Errors**
  - `Unauthenticated` — missing/invalid `x-user-id` metadata
  - `InvalidArgument` — invalid `organization_id`, unknown filter field/operator/value (including non-RFC3339 `created_at` values), or invalid `sort_direction`
  - `PermissionDenied` — missing `log.read`
  - `Internal` — permission check failed or unexpected store failure
- **Notes:** Sort is by `created_at` only; subject `neq`/`is_null` match entries with no such subject row

### `PurgeOrganizationLogs`
- **Does:** Delete all audit entries of an organization, for organization deletion
- **Permission:** `Internal`
- **Input**
  - `organization_id` (string, required) — trimmed non-nil UUID
- **Output**
  - `deleted_count` — number of entries deleted
- **Errors**
  - `Unauthenticated` — missing/invalid `x-user-id` metadata
  - `InvalidArgument` — invalid `organization_id`
  - `Internal` — unexpected store failure
- **Notes:** Internal-only; subjects cascade with their core row

## Security
- Every RPC requires a valid non-nil `x-user-id` (health checks exempt); `AppendLog` does not verify `actor_id` equals `x-user-id`
- `ListLogs` requires `log.read` via membership for the supplied `organization_id`, failing closed as `Internal` on permission-check errors; the Owner `*` expands to `log.read` through the catalogue
- List queries are scoped by the bound `organization_id` predicate; filter values are parameterized and fields/operators are allowlisted; subject filters use `EXISTS` over subject rows; all SQL text lives in named embedded `.sql` fragments, never inline in Go code
- There is no update or caller-facing entry-delete RPC; the only deletion paths are the periodic retention purge and internal-only `PurgeOrganizationLogs`
- Event types and subject kinds are allowlisted in the service and by DB check constraints; entries store organization/actor IDs plus subject kind/ID rows only, and the internal entry key is never exposed
- `x-user-id` is not authenticated by this service and no TLS/mTLS is used, including to membership; trust only backend callers on a private network

## Dependencies
| Service / Library | Why |
|-------------------|-----|
| membership | `CheckPermission` authorization (`log.read`) for `ListLogs` |
| PostgreSQL | Stores core audit rows and subject rows |
| `google.golang.org/grpc` | Serves `log.v1.Log` |
| `github.com/jackc/pgx/v5` | PostgreSQL pool/driver |
| `github.com/google/uuid` | UUID parsing |
| `google.golang.org/protobuf` | Proto runtime and well-known types (`Timestamp`, `Value`) |
| `github.com/testcontainers/testcontainers-go/modules/postgres` | Postgres integration tests only |
