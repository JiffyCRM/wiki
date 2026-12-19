# entity

> Owns per-organization entity and field definitions (DDL) and their default seeds.

## Responsibilities
- Own entity definitions per organization (`name`, `display_name`, `description`, `is_default`)
- Own field definitions per entity (type, required/unique/sensitive flags, enum options, references, sort order)
- Serve the whole organization schema as structured entities with fields, as JSON, and seed platform defaults

## Key Behaviors
- Except `SeedDefaultEntities`, every RPC authorizes via membership `CheckPermission` for the supplied org; a permission-check error fails closed as `Internal`; successful entity/field create/update/delete appends an audit entry to log after commit, best-effort and async (`is_agentic` comes from the request field; the agent service sets `true`, UI omits)
- Access is scoped by `organization_id` in SQL; `CreateField` does not verify `entity_id` or `reference_entity_id` belong to that org, only that they exist
- Default entity/field `description` is locked: changing it on an `is_default` record returns `PermissionDenied`; other updates and deletes of defaults are allowed
- `UpdateField` always overwrites `enum_options` with the supplied list and clears `reference_entity_id`

## API

### `CreateEntity`
- **Does:** Create a custom entity definition in an organization
- **Permission:** `entity.definition.create`
- **Input**
  - `organization_id` (string, required) — valid UUID, not trimmed
  - `name` (string, required) — non-empty exact string, stored as supplied; unique per org
  - `display_name` (string, optional) — stored as supplied, empty allowed
  - `description` (string, optional) — stored as supplied, empty allowed
- **Output**
  - `entity.id` — entity UUID
  - `entity.organization_id` — organization UUID
  - `entity.name` — entity name as supplied
  - `entity.display_name` — display name
  - `entity.description` — description
  - `entity.is_default` — `false` for created entities
  - `entity.created_by` — caller user UUID
  - `entity.created_at` — creation timestamp
  - `entity.updated_at` — last update timestamp
- **Errors**
  - `Unauthenticated` — missing/invalid `x-user-id` metadata
  - `InvalidArgument` — invalid `organization_id`, or empty `name`
  - `PermissionDenied` — missing `entity.definition.create`
  - `Internal` — permission check failed or unexpected failure, including duplicate `name` in this org

### `GetEntity`
- **Does:** Get one entity definition by ID in an organization
- **Permission:** `entity.definition.read`
- **Input**
  - `organization_id` (string, required) — valid UUID, not trimmed
  - `id` (string, required) — entity UUID, not trimmed
- **Output**
  - `entity.id` — entity UUID
  - `entity.organization_id` — organization UUID
  - `entity.name` — entity name as supplied
  - `entity.display_name` — display name
  - `entity.description` — description
  - `entity.is_default` — whether this is a seeded default entity
  - `entity.created_by` — creator user UUID
  - `entity.created_at` — creation timestamp
  - `entity.updated_at` — last update timestamp
- **Errors**
  - `Unauthenticated` — missing/invalid `x-user-id` metadata
  - `InvalidArgument` — invalid `organization_id` or `id`
  - `PermissionDenied` — missing `entity.definition.read`
  - `NotFound` — entity not found in this org
  - `Internal` — permission check failed or unexpected failure

### `UpdateEntity`
- **Does:** Update an entity's display name and/or description
- **Permission:** `entity.definition.update`
- **Input**
  - `organization_id` (string, required) — valid UUID, not trimmed
  - `id` (string, required) — entity UUID, not trimmed
  - `display_name` (string, optional) — if present, replaces display name, empty allowed
  - `description` (string, optional) — if present, replaces description unless `is_default` and changed
- **Output**
  - `entity.id` — entity UUID
  - `entity.organization_id` — organization UUID
  - `entity.name` — entity name, unchanged
  - `entity.display_name` — display name
  - `entity.description` — description
  - `entity.is_default` — whether this is a seeded default entity
  - `entity.created_by` — creator user UUID
  - `entity.created_at` — creation timestamp
  - `entity.updated_at` — refreshed update timestamp
- **Errors**
  - `Unauthenticated` — missing/invalid `x-user-id` metadata
  - `InvalidArgument` — invalid `organization_id` or `id`
  - `PermissionDenied` — missing `entity.definition.update`, or changing a default entity's `description`
  - `NotFound` — entity not found in this org
  - `Internal` — permission check failed or unexpected failure
- **Notes:** Absent optional fields keep current values; an all-absent update succeeds and only refreshes `updated_at`

### `DeleteEntity`
- **Does:** Delete an entity definition and all its fields in an organization
- **Permission:** `entity.definition.delete`
- **Input**
  - `organization_id` (string, required) — valid UUID, not trimmed
  - `id` (string, required) — entity UUID, not trimmed
- **Output**
  - (empty) — `DeleteEntityResponse` has no fields
- **Errors**
  - `Unauthenticated` — missing/invalid `x-user-id` metadata
  - `InvalidArgument` — invalid `organization_id` or `id`
  - `PermissionDenied` — missing `entity.definition.delete`
  - `NotFound` — entity not found in this org
  - `Internal` — permission check failed or unexpected failure
- **Notes:** Default entities can be deleted; fields referencing it get `reference_entity_id` set to empty

### `ListEntities`
- **Does:** List entity definitions in an organization
- **Permission:** `entity.definition.read`
- **Input**
  - `organization_id` (string, required) — valid UUID, not trimmed
- **Output**
  - `entities[].id` — entity UUID
  - `entities[].organization_id` — organization UUID
  - `entities[].name` — entity name as supplied
  - `entities[].display_name` — display name
  - `entities[].description` — description
  - `entities[].is_default` — whether this is a seeded default entity
  - `entities[].created_by` — creator user UUID
  - `entities[].created_at` — creation timestamp
  - `entities[].updated_at` — last update timestamp
- **Errors**
  - `Unauthenticated` — missing/invalid `x-user-id` metadata
  - `InvalidArgument` — invalid `organization_id`
  - `PermissionDenied` — missing `entity.definition.read`
  - `Internal` — permission check failed or unexpected failure
- **Notes:** Ordered by `created_at`, then `id`

### `GetOrganizationEntitiesJson`
- **Does:** Get every entity in an organization with its fields, structured and as one JSON document
- **Permission:** `entity.definition.read`
- **Input**
  - `organization_id` (string, required) — valid UUID, not trimmed
- **Output**
  - `entities` — `EntityWithFields` list; entities ordered by `created_at`/`id`, each `fields` ordered by `sort_order`/`id`
  - `json` — protojson encoding of the structured `entities`
- **Errors**
  - `Unauthenticated` — missing/invalid `x-user-id` metadata
  - `InvalidArgument` — invalid `organization_id`
  - `PermissionDenied` — missing `entity.definition.read`
  - `Internal` — permission check failed, unexpected failure, or JSON encoding failure
- **Notes:** `json` duplicates `entities` as a single document for schema consumers

### `CreateField`
- **Does:** Create a field definition on an entity
- **Permission:** `entity.field.create`
- **Input**
  - `organization_id` (string, required) — valid UUID, not trimmed
  - `entity_id` (string, required) — entity UUID, not trimmed; existence is enforced by FK only
  - `name` (string, required) — non-empty exact string, stored as supplied; unique per entity
  - `display_name` (string, optional) — stored as supplied, empty allowed
  - `description` (string, optional) — stored as supplied, empty allowed
  - `field_type` (enum, required) — `text`, `number`, `enum`, `boolean`, `date`, `datetime`, `reference`, `email`, `phone`, or `url`
  - `is_required` (bool, optional) — required flag; absent = `false`
  - `is_unique` (bool, optional) — unique flag; absent = `false`
  - `is_sensitive` (bool, optional) — sensitive flag; absent = `false`
  - `enum_options` (repeated string, optional) — stored as supplied for any `field_type`
  - `reference_entity_id` (string, optional) — entity UUID stored for any `field_type`; empty means none
  - `sort_order` (int32, optional) — any value, negative allowed; absent = `0`
- **Output**
  - `field.id` — field UUID
  - `field.entity_id` — parent entity UUID
  - `field.organization_id` — organization UUID as supplied
  - `field.name` — field name as supplied
  - `field.display_name` — display name
  - `field.description` — description
  - `field.field_type` — field type enum
  - `field.is_required` — required flag
  - `field.is_unique` — unique flag
  - `field.is_sensitive` — sensitive flag
  - `field.is_default` — `false` for created fields
  - `field.enum_options` — stored enum options, may be empty
  - `field.reference_entity_id` — referenced entity UUID, empty when none
  - `field.sort_order` — sort order
  - `field.created_by` — caller user UUID
  - `field.created_at` — creation timestamp
  - `field.updated_at` — last update timestamp
- **Errors**
  - `Unauthenticated` — missing/invalid `x-user-id` metadata
  - `InvalidArgument` — invalid UUIDs, empty `name`, unspecified `field_type`, or malformed `reference_entity_id`
  - `PermissionDenied` — missing `entity.field.create`
  - `Internal` — permission check failed or unexpected failure, including duplicate `name` per entity and nonexistent `entity_id`/`reference_entity_id`
- **Notes:** No same-org check on `entity_id`/`reference_entity_id`, and no type-based requirement for `enum_options`/`reference_entity_id`

### `GetField`
- **Does:** Get one field definition by ID in an organization
- **Permission:** `entity.field.read`
- **Input**
  - `organization_id` (string, required) — valid UUID, not trimmed
  - `id` (string, required) — field UUID, not trimmed
- **Output**
  - `field.id` — field UUID
  - `field.entity_id` — parent entity UUID
  - `field.organization_id` — organization UUID
  - `field.name` — field name as supplied
  - `field.display_name` — display name
  - `field.description` — description
  - `field.field_type` — field type enum
  - `field.is_required` — required flag
  - `field.is_unique` — unique flag
  - `field.is_sensitive` — sensitive flag
  - `field.is_default` — whether this is a seeded default field
  - `field.enum_options` — stored enum options, may be empty
  - `field.reference_entity_id` — referenced entity UUID, empty when none
  - `field.sort_order` — sort order
  - `field.created_by` — creator user UUID
  - `field.created_at` — creation timestamp
  - `field.updated_at` — last update timestamp
- **Errors**
  - `Unauthenticated` — missing/invalid `x-user-id` metadata
  - `InvalidArgument` — invalid `organization_id` or `id`
  - `PermissionDenied` — missing `entity.field.read`
  - `NotFound` — field not found in this org
  - `Internal` — permission check failed or unexpected failure

### `UpdateField`
- **Does:** Update a field's display name, description, flags, enum options, and sort order
- **Permission:** `entity.field.update`
- **Input**
  - `organization_id` (string, required) — valid UUID, not trimmed
  - `id` (string, required) — field UUID, not trimmed
  - `display_name` (string, optional) — if present, replaces display name, empty allowed
  - `description` (string, optional) — if present, replaces description unless `is_default` and changed
  - `is_required` (bool, optional) — if present, replaces required flag
  - `is_unique` (bool, optional) — if present, replaces unique flag
  - `is_sensitive` (bool, optional) — if present, replaces sensitive flag
  - `enum_options` (repeated string, optional) — always replaces stored options; absent clears to empty
  - `sort_order` (int32, optional) — if present, replaces sort order
- **Output**
  - `field.id` — field UUID
  - `field.entity_id` — parent entity UUID, unchanged
  - `field.organization_id` — organization UUID
  - `field.name` — field name, unchanged
  - `field.display_name` — display name
  - `field.description` — description
  - `field.field_type` — field type, unchanged
  - `field.is_required` — required flag
  - `field.is_unique` — unique flag
  - `field.is_sensitive` — sensitive flag
  - `field.is_default` — whether this is a seeded default field
  - `field.enum_options` — stored enum options after update
  - `field.reference_entity_id` — always empty after update
  - `field.sort_order` — sort order
  - `field.created_by` — creator user UUID
  - `field.created_at` — creation timestamp
  - `field.updated_at` — refreshed update timestamp
- **Errors**
  - `Unauthenticated` — missing/invalid `x-user-id` metadata
  - `InvalidArgument` — invalid `organization_id` or `id`
  - `PermissionDenied` — missing `entity.field.update`, or changing a default field's `description`
  - `NotFound` — field not found in this org
  - `Internal` — permission check failed or unexpected failure
- **Notes:** `name`, `field_type`, and `is_default` cannot be updated; every update clears `reference_entity_id`

### `DeleteField`
- **Does:** Delete a field definition in an organization
- **Permission:** `entity.field.delete`
- **Input**
  - `organization_id` (string, required) — valid UUID, not trimmed
  - `id` (string, required) — field UUID, not trimmed
- **Output**
  - (empty) — `DeleteFieldResponse` has no fields
- **Errors**
  - `Unauthenticated` — missing/invalid `x-user-id` metadata
  - `InvalidArgument` — invalid `organization_id` or `id`
  - `PermissionDenied` — missing `entity.field.delete`
  - `NotFound` — field not found in this org
  - `Internal` — permission check failed or unexpected failure
- **Notes:** Default fields can be deleted

### `ListFields`
- **Does:** List fields of one entity in an organization
- **Permission:** `entity.field.read`
- **Input**
  - `organization_id` (string, required) — valid UUID, not trimmed
  - `entity_id` (string, required) — entity UUID, not trimmed; existence in this org is not verified
- **Output**
  - `fields[].id` — field UUID
  - `fields[].entity_id` — parent entity UUID
  - `fields[].organization_id` — organization UUID
  - `fields[].name` — field name as supplied
  - `fields[].display_name` — display name
  - `fields[].description` — description
  - `fields[].field_type` — field type enum
  - `fields[].is_required` — required flag
  - `fields[].is_unique` — unique flag
  - `fields[].is_sensitive` — sensitive flag
  - `fields[].is_default` — whether this is a seeded default field
  - `fields[].enum_options` — stored enum options, may be empty
  - `fields[].reference_entity_id` — referenced entity UUID, empty when none
  - `fields[].sort_order` — sort order
  - `fields[].created_by` — creator user UUID
  - `fields[].created_at` — creation timestamp
  - `fields[].updated_at` — last update timestamp
- **Errors**
  - `Unauthenticated` — missing/invalid `x-user-id` metadata
  - `InvalidArgument` — invalid `organization_id` or `entity_id`
  - `PermissionDenied` — missing `entity.field.read`
  - `Internal` — permission check failed or unexpected failure
- **Notes:** Ordered by `sort_order`, then `id`; a nonexistent/cross-org `entity_id` simply returns an empty list

### `SeedDefaultEntities`
- **Does:** Seed the six platform default entities and their fields into an organization
- **Permission:** `Internal`
- **Input**
  - `organization_id` (string, required) — valid UUID, not trimmed
  - `created_by` (string, required) — arbitrary user UUID recorded as creator; need not match the caller
- **Output**
  - `entities[].id` — seeded entity UUID
  - `entities[].organization_id` — organization UUID
  - `entities[].name` — default entity slug (`account`, `contact`, `lead`, `deal`, `activity`, `task`)
  - `entities[].display_name` — default display name
  - `entities[].description` — default description
  - `entities[].is_default` — `true`
  - `entities[].created_by` — supplied `created_by` UUID
  - `entities[].created_at` — creation timestamp
  - `entities[].updated_at` — last update timestamp
- **Errors**
  - `Unauthenticated` — missing/invalid `x-user-id` metadata
  - `InvalidArgument` — invalid `organization_id` or `created_by`
  - `Internal` — unexpected failure, including any default entity/field name already existing in this org
- **Notes:** No permission check; not idempotent or transactional across defaults, and `reference` seed fields are created with empty `reference_entity_id`

## Security
- Every RPC requires a valid non-nil `x-user-id`; specified RPCs authorize via membership `CheckPermission` for the supplied `organization_id`, failing closed as `Internal` on permission-check errors
- `SeedDefaultEntities` performs no permission authorization; any valid `x-user-id` may seed any organization with any `created_by`
- Entity/field reads, updates, deletes, and lists are scoped by `organization_id` in SQL, so cross-org IDs return `NotFound` or empty lists
- `CreateField` only enforces global FK existence for `entity_id`/`reference_entity_id`, not same-organization ownership
- Request UUID fields are parsed without trimming and the nil UUID is accepted by the parser; only `x-user-id` rejects nil
- `x-user-id` is not authenticated by this service and no TLS/mTLS is used, including to membership and log; trust only backend callers on a private network
- Audit appends to log are best-effort and never fail a completed entity/field action; failures are only logged

## Dependencies
| Service / Library | Why |
|-------------------|-----|
| membership | `CheckPermission` authorization for every RPC except `SeedDefaultEntities` |
| log | `AppendLog` audit entries after successful entity/field mutations |
| PostgreSQL | Stores entity and field definitions |
| `google.golang.org/grpc` | Serves `entity.v1.EntityService` |
| `github.com/jackc/pgx/v5` | PostgreSQL pool/driver |
| `github.com/google/uuid` | UUID parsing and ID generation |
| `google.golang.org/protobuf` | Proto runtime, `Timestamp`, and `protojson` for `GetOrganizationEntitiesJson` |
| `github.com/testcontainers/testcontainers-go/modules/postgres` | Postgres integration tests only |
