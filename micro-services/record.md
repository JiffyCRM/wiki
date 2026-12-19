# record

> Owns generic CRM record data (`data` JSONB) per organization and entity definition.

## Responsibilities
- Store generic records keyed by field slug in one `records` table per organization/entity definition
- Validate record data against entity-service field definitions on create and update
- Provide dynamic filter/sort/list metadata and MCP tool discovery for frontends and agents

## Key Behaviors
- Except `MCPDescribe`, every RPC authorizes via membership `record.*` for the supplied org; permission-check errors fail closed as `Internal`; successful create/update/delete publishes an audit entry to log after commit, best-effort and async (`is_agentic` comes from the request field; the agent service sets `true`, UI omits)
- `entity_definition_id` is used as-is (parsed only, not existence-checked); `entity_name` is exact-match resolved via entity-service, and field definitions are fetched per request
- Sensitivity stripping is opt-in on `GetRecord`/`ListRecords` only; create/update responses never strip, and `GetRecord` returns unstripped data if field loading fails
- `UpdateRecord` fully replaces `data` with the supplied Struct (omitted keys are deleted); `DeleteRecord` hard-deletes

## API

### `CreateRecord`
- **Does:** Create a record for an entity definition
- **Permission:** `record.create`
- **Input**
  - `organization_id` (string, required) — valid UUID, not trimmed
  - `entity_definition_id` (string, optional) — entity UUID; takes precedence over `entity_name`, not existence-checked here
  - `entity_name` (string, optional) — exact entity slug, resolved server-side when no ID is given
  - `data` (Struct, required) — field values keyed by field slug; keys must be defined fields, required fields must be present (null counts as present), values only broadly type-checked
  - `owner_id` (string, optional) — if present must parse as a UUID, then is ignored; owner is always the caller
  - `strip_sensitive` (bool, optional) — ignored on create
- **Output**
  - `record.id` — record UUID
  - `record.organization_id` — organization UUID
  - `record.entity_definition_id` — resolved entity definition UUID
  - `record.data` — stored field values keyed by slug
  - `record.owner_id` — caller user UUID
  - `record.creator_id` — caller user UUID
  - `record.created_at` — creation timestamp
  - `record.updated_at` — last update timestamp
- **Errors**
  - `Unauthenticated` — missing/invalid `x-user-id` metadata
  - `InvalidArgument` — invalid UUIDs, entity resolution failure (both keys missing, malformed ID, unknown name, entity lookup error), undefined/missing-required/wrong-typed `data` fields, or malformed `owner_id`
  - `PermissionDenied` — missing `record.create`
  - `Internal` — permission check failed, failed to load field definitions, or unexpected store failure
- **Notes:** `creator_id` and `owner_id` are both always the authenticated caller

### `GetRecord`
- **Does:** Get one record by ID in an organization
- **Permission:** `record.read`
- **Input**
  - `organization_id` (string, required) — valid UUID, not trimmed
  - `record_id` (string, required) — record UUID, not trimmed
  - `strip_sensitive` (bool, optional) — remove fields marked sensitive in entity-service
- **Output**
  - `record.id` — record UUID
  - `record.organization_id` — organization UUID
  - `record.entity_definition_id` — entity definition UUID
  - `record.data` — stored field values, sensitive keys removed when stripping applies
  - `record.owner_id` — owner user UUID
  - `record.creator_id` — creator user UUID
  - `record.created_at` — creation timestamp
  - `record.updated_at` — last update timestamp
- **Errors**
  - `Unauthenticated` — missing/invalid `x-user-id` metadata
  - `InvalidArgument` — invalid `organization_id` or `record_id`
  - `PermissionDenied` — missing `record.read`
  - `NotFound` — record not found in this org
  - `Internal` — permission check failed or unexpected store failure
- **Notes:** If field definitions fail to load while stripping, the full unstripped record is returned

### `UpdateRecord`
- **Does:** Replace a record's data and optionally reassign ownership to the caller
- **Permission:** `record.update`
- **Input**
  - `organization_id` (string, required) — valid UUID, not trimmed
  - `record_id` (string, required) — record UUID, not trimmed
  - `data` (Struct, required) — full replacement field values; keys must be defined fields and broadly type-checked, required fields are not rechecked
  - `owner_id` (string, optional) — if present must parse as a UUID and equal the caller; absent/empty preserves the existing owner
  - `strip_sensitive` (bool, optional) — ignored on update
- **Output**
  - `record.id` — record UUID
  - `record.organization_id` — organization UUID
  - `record.entity_definition_id` — entity definition UUID, unchanged
  - `record.data` — replaced field values keyed by slug
  - `record.owner_id` — resulting owner user UUID
  - `record.creator_id` — creator user UUID, unchanged
  - `record.created_at` — creation timestamp
  - `record.updated_at` — refreshed update timestamp
- **Errors**
  - `Unauthenticated` — missing/invalid `x-user-id` metadata
  - `InvalidArgument` — invalid UUIDs or `owner_id`, undefined or wrong-typed `data` fields
  - `PermissionDenied` — missing `record.update`, or `owner_id` is another user
  - `NotFound` — record not found in this org
  - `Internal` — permission check failed, failed to load field definitions, or unexpected store failure
- **Notes:** Omitted data keys are deleted; ownership can only move to the caller themselves

### `DeleteRecord`
- **Does:** Permanently delete a record in an organization
- **Permission:** `record.delete`
- **Input**
  - `organization_id` (string, required) — valid UUID, not trimmed
  - `record_id` (string, required) — record UUID, not trimmed
- **Output**
  - `Empty` — `google.protobuf.Empty`, no fields
- **Errors**
  - `Unauthenticated` — missing/invalid `x-user-id` metadata
  - `InvalidArgument` — invalid `organization_id` or `record_id`
  - `PermissionDenied` — missing `record.delete`
  - `NotFound` — record not found in this org
  - `Internal` — permission check failed or unexpected store failure
- **Notes:** Hard delete only, no restore; the record is read first, then deleted

### `ListRecords`
- **Does:** List records of one entity with AND filters, multi-field sort, and pagination
- **Permission:** `record.read`
- **Input**
  - `organization_id` (string, required) — valid UUID, not trimmed
  - `entity_definition_id` (string, optional) — entity UUID; takes precedence over `entity_name`, not existence-checked here
  - `entity_name` (string, optional) — exact entity slug, resolved server-side when no ID is given
  - `filters[].field` (string, required) — data field slug or system column (`id`, `entity_definition_id`, `owner_id`, `creator_id`, `created_at`, `updated_at`)
  - `filters[].op` (string, required) — `eq`, `neq`, `gt`, `gte`, `lt`, `lte`, `ilike`, `like`, `in`, `is_null`, or `is_not_null`, subject to field-type whitelist
  - `filters[].value` (Value, optional) — typed comparison value; must be a list for `in`, ignored for null checks
  - `sort[].field` (string, required) — data field slug or system column
  - `sort[].direction` (string, optional) — `asc` or `desc`, case-insensitive; empty means `asc`
  - `limit` (int32, optional) — page size; ≤0 defaults to 50, no maximum cap in code
  - `offset` (int32, optional) — page offset; <0 defaults to 0
  - `strip_sensitive` (bool, optional) — remove sensitive fields from each listed record
- **Output**
  - `records[].id` — record UUID
  - `records[].organization_id` — organization UUID
  - `records[].entity_definition_id` — entity definition UUID
  - `records[].data` — stored field values, sensitive keys removed when stripping
  - `records[].owner_id` — owner user UUID
  - `records[].creator_id` — creator user UUID
  - `records[].created_at` — creation timestamp
  - `records[].updated_at` — last update timestamp
  - `total_count` — total matching records, from a separate count query
- **Errors**
  - `Unauthenticated` — missing/invalid `x-user-id` metadata
  - `InvalidArgument` — invalid `organization_id`, entity resolution failure, unknown/non-filterable field, disallowed operator, non-list `in` value, or invalid sort field/direction
  - `PermissionDenied` — missing `record.read`
  - `Internal` — permission check failed, failed to load field definitions, or unexpected store failure (including cast errors on filter/sort values)
- **Notes:** Default order `created_at DESC, id DESC`; custom sorts append `id DESC` as tiebreaker

### `ListFilterableFields`
- **Does:** List fields usable in `ListRecords` filters for an entity, plus system columns
- **Permission:** `record.read`
- **Input**
  - `organization_id` (string, required) — valid UUID, not trimmed
  - `entity_definition_id` (string, optional) — entity UUID; takes precedence over `entity_name`, not existence-checked here
  - `entity_name` (string, optional) — exact entity slug, resolved server-side when no ID is given
- **Output**
  - `fields[].name` — field slug or system column name
  - `fields[].display_name` — human-readable label
  - `fields[].field_type` — normalized type; `reference`/`email`/`phone`/`url` are reported as `text`
  - `fields[].operators` — allowed filter operators for the field type
  - `fields[].enum_options` — enum options, only for `enum` fields
  - `fields[].is_sensitive` — whether the field is stripped when `strip_sensitive` is true
- **Errors**
  - `Unauthenticated` — missing/invalid `x-user-id` metadata
  - `InvalidArgument` — invalid `organization_id` or entity resolution failure
  - `PermissionDenied` — missing `record.read`
  - `Internal` — permission check failed, failed to load field definitions, or unexpected failure
- **Notes:** Data fields sorted by name first, then the six system columns in fixed order

### `ListSortableFields`
- **Does:** List fields usable in `ListRecords` sort for an entity, including system columns
- **Permission:** `record.read`
- **Input**
  - `organization_id` (string, required) — valid UUID, not trimmed
  - `entity_definition_id` (string, optional) — entity UUID; takes precedence over `entity_name`, not existence-checked here
  - `entity_name` (string, optional) — exact entity slug, resolved server-side when no ID is given
- **Output**
  - `fields[].name` — field slug or system column name
  - `fields[].display_name` — human-readable label
  - `fields[].field_type` — normalized type; `reference`/`email`/`phone`/`url` are reported as `text`
- **Errors**
  - `Unauthenticated` — missing/invalid `x-user-id` metadata
  - `InvalidArgument` — invalid `organization_id` or entity resolution failure
  - `PermissionDenied` — missing `record.read`
  - `Internal` — permission check failed, failed to load field definitions, or unexpected failure
- **Notes:** All filterable fields are sortable; entries are sorted by `name` across data and system fields

### `MCPDescribe`
- **Does:** Advertise the five static record CRUD tools for AI agents
- **Permission:** `Internal`
- **Input**
  - `organization_id` (string, optional) — ignored, not validated
  - `user_id` (string, optional) — ignored, not validated
- **Output**
  - `tools[].name` — tool name (`CreateRecord`, `GetRecord`, `UpdateRecord`, `DeleteRecord`, `ListRecords`)
  - `tools[].description` — tool description
  - `tools[].schema` — JSON Schema string for the tool input
  - `tools[].requires_permission` — `true` for all advertised tools
  - `tools[].permission_code` — required `record.*` code for the tool
  - `server_version` — hardcoded `v0.1.0`
  - `generated_at` — current Unix time in milliseconds
- **Errors**
  - `Unauthenticated` — missing/invalid `x-user-id` metadata (interceptor only; the handler itself checks nothing)
- **Notes:** Static response with no per-org/user filtering; the separate `mcp.v1.MCPService` endpoint is not registered

## Security
- Every RPC requires a valid non-nil `x-user-id`; specified RPCs authorize via membership `CheckPermission` for the supplied `organization_id`, failing closed as `Internal` on permission-check errors
- Record queries are scoped by `organization_id` in SQL and run in transactions setting the RLS organization context
- Sensitivity stripping is per-request opt-in on `GetRecord`/`ListRecords` only, and `GetRecord` fails open (returns full data) if field definitions cannot be loaded
- Filter values are parameterized and operators/directions are whitelisted, but entity field names are embedded raw in SQL filter/sort expressions
- A directly supplied `entity_definition_id` is not verified to exist or belong to the org before use
- `x-user-id` is not authenticated by this service and no TLS/mTLS is used, including to membership, entity-service, and log; trust only backend callers on a private network
- Audit appends to log are best-effort, asynchronous, and IDs-only; record `data` is never forwarded to log

## Dependencies
| Service / Library | Why |
|-------------------|-----|
| membership | `CheckPermission` authorization (`record.create`/`read`/`update`/`delete`) |
| entity-service | Entity resolution, field definitions for validation, stripping, and filter/sort metadata |
| log | `AppendLog` audit entries after successful record create/update/delete |
| PostgreSQL | Stores generic records (`data` JSONB) under RLS |
| `google.golang.org/grpc` | Serves `record.v1.RecordService` |
| `github.com/jackc/pgx/v5` | PostgreSQL pool/driver |
| `github.com/google/uuid` | UUID parsing and ID generation |
| `google.golang.org/protobuf` | Proto runtime and well-known types (`Struct` record data, `Timestamp`, `Empty`) |
| `github.com/stretchr/testify` | Test assertions only |
| `github.com/testcontainers/testcontainers-go/modules/postgres` | Postgres integration tests only |
