# orchestra

> Single backend entry point for browser traffic; v1 serves UI screens (gate + fan-out) over user, membership, entity, record, and identity-link. All UI dependencies on domain services have been dropped — the UI calls only Orchestra.

## Responsibilities
- Serve UI screens (members, roles, permissions, entities, bootstrap) instead of mirroring domain RPCs 1:1
- Enforce caller identity (`x-user-id`) before every downstream call
- Emit local system logs via slog per movement/request (trace/debug/info/warn/error by outcome; never audit-log RPCs)
- All UI read and write calls route through Orchestra when `ORCHESTRA_ADDR` is set; direct domain-service clients have been removed from the UI

## Key Behaviors
- Screen movements gate on membership (404 parity) then fan out independent legs concurrently (WaitGroup, fail-fast; capability/profile legs best-effort); no storage, no business audit
- Downstream status codes pass through unchanged (e.g. `NotFound`, `Unavailable`)
- UI uses Orchestra only when `ORCHESTRA_ADDR` is set; unset keeps direct domain clients (strangler slice)
- Readiness is `SERVING` only while user and membership health checks pass

## API

### `GetUserProfile`
- **Does:** Get one user profile by internal ID via the user service
- **Permission:** `Internal`
- **Input**
  - `internal_id` (string, required) — non-nil UUID; need not equal the caller
- **Output**
  - `profile.internal_id` — internal user UUID
  - `profile.name` — profile name
  - `profile.avatar_url` — avatar URL, may be empty
  - `profile.created_at` — creation timestamp
  - `profile.updated_at` — last update timestamp
- **Errors**
  - `Unauthenticated` — missing/invalid `x-user-id` metadata
  - `InvalidArgument` — `internal_id` not a valid non-nil UUID
  - `NotFound` — no non-deleted profile (from user service)
  - `Unavailable` — user service unreachable (passed through)
  - `Internal` — unexpected failure, including empty downstream response
- **Notes:** Caller identity is forwarded unchanged; any authenticated caller may read any profile (user-service rule)

### `ListMyOrganizations`
- **Does:** List organizations where the caller is an active member via the membership service
- **Permission:** `Internal`
- **Input**
  - (none) — caller is taken from `x-user-id` metadata
- **Output**
  - `organizations[].organization_id` — organization UUID
  - `organizations[].name` — display name
  - `organizations[].slug` — unique slug, may be empty
  - `organizations[].status` — `active` or `suspended`
  - `organizations[].created_at` — creation timestamp
  - `organizations[].updated_at` — last update timestamp
- **Errors**
  - `Unauthenticated` — missing/invalid `x-user-id` metadata
  - `Unavailable` — membership service unreachable (passed through)
  - `Internal` — unexpected failure, including empty downstream response

### `GetBootstrap`
- **Does:** Fetch profile, caller organizations, and optionally caller's effective permissions for one organization, concurrently
- **Permission:** `Internal`
- **Input**
  - `internal_id` (string, required) — non-nil UUID; need not equal the caller
  - `organization_id` (string, optional) — non-nil UUID when set; empty skips the permissions leg
- **Output**
  - `profile` — profile, absent when none exists (downstream `NotFound` is not an error here)
  - `organizations[]` — organizations where the caller is an active member
  - `permissions[]` — caller's effective codes for `organization_id`; empty when not requested
- **Errors**
  - `Unauthenticated` — missing/invalid `x-user-id` metadata
  - `InvalidArgument` — `internal_id` or set `organization_id` not a valid non-nil UUID
  - `Unavailable` — a downstream service unreachable (passed through; sibling legs cancelled)
  - `Internal` — unexpected failure, including empty downstream response
- **Notes:** Legs are independent given the inputs and run in parallel; any non-`NotFound`-profile failure fails the RPC

### `GetOrganizationMembers`
- **Does:** Members screen: gate, member list, batched capability check, and profile enrichment in one RPC
- **Permission:** `Internal` (downstream enforces `org.members.read`)
- **Input**
  - `organization_id` (string, required) — non-nil org UUID the caller belongs to
- **Output**
  - `members[]` — member fields plus `name`/`avatar_url` (empty when profile missing/unreachable)
  - `can_manage_members` — caller holds `org.members.manage`; `false` on check failure
  - `can_assign_roles` — caller holds `org.roles.assign`; `false` on check failure
  - `current_user_id` — caller UUID
- **Errors**
  - `Unauthenticated` — missing/invalid `x-user-id` metadata
  - `InvalidArgument` — `organization_id` not a valid non-nil UUID
  - `NotFound` — caller is not an active member of this organization (gate)
  - `PermissionDenied` — missing `org.members.read` (from membership)
  - `Unavailable` — a downstream service unreachable (passed through)
  - `Internal` — unexpected failure, including empty downstream response
- **Notes:** Profiles resolve in parallel (bounded at 8 in flight), pipelined inside the member-list leg so they overlap the capability check; capability check is one batched `CheckPermissions` call

### `GetOrganizationRoles`
- **Does:** Roles screen: gate, roles by position, and caller manage flag in one RPC
- **Permission:** `Internal` (downstream enforces `org.roles.read`)
- **Input**
  - `organization_id` (string, required) — non-nil org UUID the caller belongs to
- **Output**
  - `roles[]` — roles by ascending position
  - `can_manage_roles` — caller holds `org.roles.manage`; `false` on check failure
- **Errors**
  - `Unauthenticated` — missing/invalid `x-user-id` metadata
  - `InvalidArgument` — `organization_id` not a valid non-nil UUID
  - `NotFound` — caller is not an active member of this organization (gate)
  - `PermissionDenied` — missing `org.roles.read` (from membership)
  - `Unavailable` — membership service unreachable (passed through)
  - `Internal` — unexpected failure, including empty downstream response

### `GetOrganizationPermissions`
- **Does:** Permissions screen: gate, catalogue, and caller effective codes in one RPC
- **Permission:** `Internal` (downstream enforces `org.roles.read`)
- **Input**
  - `organization_id` (string, required) — non-nil org UUID the caller belongs to
- **Output**
  - `permissions[]` — catalogue entries (code, description)
  - `effective_permissions` — caller effective codes; empty when lookup failed
  - `has_effective_permissions` — whether the effective lookup succeeded
- **Errors**
  - `Unauthenticated` — missing/invalid `x-user-id` metadata
  - `InvalidArgument` — `organization_id` not a valid non-nil UUID
  - `NotFound` — caller is not an active member of this organization (gate)
  - `PermissionDenied` — missing `org.roles.read` (from membership)
  - `Unavailable` — membership service unreachable (passed through)
  - `Internal` — unexpected failure, including empty downstream response

### `GetOrganizationEntities`
- **Does:** Entities screen: gate, whole-org schema, and batched capability flags in one RPC
- **Permission:** `Internal` (downstream enforces `entity.definition.read`)
- **Input**
  - `organization_id` (string, required) — non-nil org UUID the caller belongs to
- **Output**
  - `entities[]` — entities with fields (`created_by` never included)
  - `json` — schema JSON document, passed through for UI sanitization
  - `can_delete_entities` — caller holds `entity.definition.delete`; `false` on check failure
  - `can_update_entities` — caller holds `entity.definition.update`; `false` on check failure
  - `can_create_records` — caller holds `record.create`; `false` on check failure
- **Errors**
  - `Unauthenticated` — missing/invalid `x-user-id` metadata
  - `InvalidArgument` — `organization_id` not a valid non-nil UUID
  - `NotFound` — caller is not an active member of this organization (gate)
  - `PermissionDenied` — missing `entity.definition.read` (from entity service)
  - `Unavailable` — a downstream service unreachable (passed through)
  - `Internal` — unexpected failure, including empty downstream response
- **Notes:** All three flags come from one batched `CheckPermissions` call, concurrent with the schema read

### `GetOrganizationRecords`
- **Does:** Records screen: gate, list records with filters/sort/pagination, and batched capability flags (can_update/can_delete) in one RPC
- **Permission:** `Internal` (downstream enforces record.read/update/delete)
- **Input**
  - `organization_id` (string, required) — non-nil org UUID the caller belongs to
  - `entity_definition_id` (string, required) — non-nil entity UUID
  - `filters[]` (optional) — filter clauses (field, op, value)
  - `sort[]` (optional) — sort clauses (field, direction)
  - `limit` (optional) — max records, defaults to 50
  - `offset` (optional) — record offset, defaults to 0
- **Output**
  - `records[]` — records with data, owner, creator, timestamps
  - `total_count` — total matching records for pagination
  - `can_update_records` — caller holds `record.update`; `false` on check failure
  - `can_delete_records` — caller holds `record.delete`; `false` on check failure
- **Errors**
  - `Unauthenticated` — missing/invalid `x-user-id` metadata
  - `InvalidArgument` — `organization_id` or `entity_definition_id` not a valid non-nil UUID
  - `NotFound` — caller is not an active member of this organization (gate)
  - `Unavailable` — a downstream service unreachable (passed through)
  - `Internal` — unexpected failure, including empty downstream response
- **Notes:** List records and capability check run concurrently; capability check is one batched `CheckPermissions` call

### `CreateRecord`
- **Does:** Create a record for an entity via the record service
- **Permission:** `Internal` (downstream enforces `record.create`)
- **Input**
  - `organization_id` (string, required) — non-nil org UUID the caller belongs to
  - `entity_definition_id` (string, required) — non-nil entity UUID
  - `data` (required) — record field values as a structured object
  - `is_agentic` (optional) — whether the write is agent-driven; forwarded to audit
- **Output**
  - `record` — the created record
- **Errors**
  - `Unauthenticated` — missing/invalid `x-user-id` metadata
  - `InvalidArgument` — missing `organization_id`, `entity_definition_id`, or `data`
  - `NotFound` — caller is not an active member (gate)
  - `Unavailable` — record service unreachable (passed through)
  - `Internal` — unexpected failure, including empty downstream response

### `GetRecord`
- **Does:** Fetch a single record by ID via the record service
- **Permission:** `Internal` (downstream enforces `record.read`)
- **Input**
  - `organization_id` (string, required) — non-nil org UUID the caller belongs to
  - `record_id` (string, required) — non-nil record UUID
- **Output**
  - `record` — the record
- **Errors**
  - `Unauthenticated` — missing/invalid `x-user-id` metadata
  - `InvalidArgument` — missing `organization_id` or `record_id`
  - `NotFound` — caller is not an active member (gate) or record missing
  - `Unavailable` — record service unreachable (passed through)
  - `Internal` — unexpected failure, including empty downstream response

### `UpdateRecord`
- **Does:** Replace a record's field values via the record service
- **Permission:** `Internal` (downstream enforces `record.update`)
- **Input**
  - `organization_id` (string, required) — non-nil org UUID the caller belongs to
  - `record_id` (string, required) — non-nil record UUID
  - `data` (required) — complete desired field values
  - `is_agentic` (optional) — whether the write is agent-driven; forwarded to audit
- **Output**
  - `record` — the updated record
- **Errors**
  - `Unauthenticated` — missing/invalid `x-user-id` metadata
  - `InvalidArgument` — missing `organization_id`, `record_id`, or `data`
  - `NotFound` — caller is not an active member (gate) or record missing
  - `Unavailable` — record service unreachable (passed through)
  - `Internal` — unexpected failure, including empty downstream response

### `DeleteRecord`
- **Does:** Delete a record by ID via the record service
- **Permission:** `Internal` (downstream enforces `record.delete`)
- **Input**
  - `organization_id` (string, required) — non-nil org UUID the caller belongs to
  - `record_id` (string, required) — non-nil record UUID
  - `is_agentic` (optional) — whether the write is agent-driven; forwarded to audit
- **Output**
  - (empty success)
- **Errors**
  - `Unauthenticated` — missing/invalid `x-user-id` metadata
  - `InvalidArgument` — missing `organization_id` or `record_id`
  - `NotFound` — caller is not an active member (gate) or record missing
  - `Unavailable` — record service unreachable (passed through)
  - `Internal` — unexpected failure, including empty downstream response

### `ListFilterableFields`
- **Does:** List filterable field metadata for an entity via the record service
- **Permission:** `Internal` (downstream enforces record.read)
- **Input**
  - `organization_id` (string, required) — non-nil org UUID the caller belongs to
  - `entity_definition_id` (string, required) — non-nil entity UUID
- **Output**
  - `fields[]` — filterable fields (name, display_name, field_type, operators, enum_options, is_sensitive)
- **Errors**
  - `Unauthenticated` — missing/invalid `x-user-id` metadata
  - `InvalidArgument` — missing `organization_id` or `entity_definition_id`
  - `NotFound` — caller is not an active member (gate)
  - `Unavailable` — record service unreachable (passed through)
  - `Internal` — unexpected failure, including empty downstream response

### `CreateRole`
- **Does:** Create a role in an organization via the membership service
- **Permission:** `Internal` (downstream enforces `org.roles.manage`)
- **Input**
  - `organization_id` (string, required) — non-nil org UUID the caller belongs to
  - `name` (string, required) — role name
  - `permissions[]` (optional) — permission codes to grant
  - `is_agentic` (optional) — whether the write is agent-driven
- **Output**
  - `role` — the created role
- **Errors**
  - `Unauthenticated` — missing/invalid `x-user-id` metadata
  - `InvalidArgument` — missing `organization_id` or `name`
  - `NotFound` — caller is not an active member (gate)
  - `PermissionDenied` — caller lacks `org.roles.manage` or requested permissions
  - `Unavailable` — membership service unreachable (passed through)
  - `Internal` — unexpected failure, including empty downstream response

### `UpdateRole`
- **Does:** Update a role's name and/or permissions via the membership service
- **Permission:** `Internal` (downstream enforces `org.roles.manage`)
- **Input**
  - `organization_id` (string, required) — non-nil org UUID the caller belongs to
  - `role_id` (string, required) — non-nil role UUID
  - `name` (optional) — new role name
  - `permissions[]` (optional) — replacement permission set
  - `is_agentic` (optional) — whether the write is agent-driven
- **Output**
  - `role` — the updated role
- **Errors**
  - `Unauthenticated` — missing/invalid `x-user-id` metadata
  - `InvalidArgument` — missing `organization_id` or `role_id`
  - `NotFound` — caller is not an active member (gate) or role missing
  - `PermissionDenied` — caller lacks `org.roles.manage` or requested permissions
  - `Unavailable` — membership service unreachable (passed through)
  - `Internal` — unexpected failure, including empty downstream response

### `DeleteRole`
- **Does:** Delete a role via the membership service
- **Permission:** `Internal` (downstream enforces `org.roles.manage`)
- **Input**
  - `organization_id` (string, required) — non-nil org UUID the caller belongs to
  - `role_id` (string, required) — non-nil role UUID
  - `is_agentic` (optional) — whether the write is agent-driven
- **Output**
  - (empty success)
- **Errors**
  - `Unauthenticated` — missing/invalid `x-user-id` metadata
  - `InvalidArgument` — missing `organization_id` or `role_id`
  - `NotFound` — caller is not an active member (gate) or role missing
  - `PermissionDenied` — caller lacks `org.roles.manage`
  - `Unavailable` — membership service unreachable (passed through)
  - `Internal` — unexpected failure, including empty downstream response

### `ReorderRoles`
- **Does:** Persist a new role hierarchy order via the membership service
- **Permission:** `Internal` (downstream enforces `org.roles.manage`)
- **Input**
  - `organization_id` (string, required) — non-nil org UUID the caller belongs to
  - `role_ids[]` (required) — role IDs in desired top-to-bottom order
  - `is_agentic` (optional) — whether the write is agent-driven
- **Output**
  - `roles[]` — reordered roles
- **Errors**
  - `Unauthenticated` — missing/invalid `x-user-id` metadata
  - `InvalidArgument` — missing `organization_id` or empty `role_ids`
  - `NotFound` — caller is not an active member (gate)
  - `PermissionDenied` — caller lacks `org.roles.manage`
  - `Unavailable` — membership service unreachable (passed through)
  - `Internal` — unexpected failure, including empty downstream response

### `AssignRoles`
- **Does:** Assign roles to a member via the membership service
- **Permission:** `Internal` (downstream enforces `org.roles.assign`)
- **Input**
  - `organization_id` (string, required) — non-nil org UUID the caller belongs to
  - `internal_id` (string, required) — non-nil target user UUID
  - `role_ids[]` (required) — role IDs to assign
  - `is_agentic` (optional) — whether the write is agent-driven
- **Output**
  - `member` — the updated member
- **Errors**
  - `Unauthenticated` — missing/invalid `x-user-id` metadata
  - `InvalidArgument` — missing `organization_id` or `internal_id`
  - `NotFound` — caller is not an active member (gate) or target missing
  - `PermissionDenied` — caller lacks `org.roles.assign`
  - `Unavailable` — membership service unreachable (passed through)
  - `Internal` — unexpected failure, including empty downstream response

### `RemoveRoles`
- **Does:** Remove roles from a member via the membership service
- **Permission:** `Internal` (downstream enforces `org.roles.assign`)
- **Input**
  - `organization_id` (string, required) — non-nil org UUID the caller belongs to
  - `internal_id` (string, required) — non-nil target user UUID
  - `role_ids[]` (required) — role IDs to remove
  - `is_agentic` (optional) — whether the write is agent-driven
- **Output**
  - `member` — the updated member
- **Errors**
  - `Unauthenticated` — missing/invalid `x-user-id` metadata
  - `InvalidArgument` — missing `organization_id` or `internal_id`
  - `NotFound` — caller is not an active member (gate) or target missing
  - `PermissionDenied` — caller lacks `org.roles.assign`
  - `Unavailable` — membership service unreachable (passed through)
  - `Internal` — unexpected failure, including empty downstream response

### `RemoveMember`
- **Does:** Remove a member from an organization via the membership service
- **Permission:** `Internal` (downstream enforces `org.members.manage`)
- **Input**
  - `organization_id` (string, required) — non-nil org UUID the caller belongs to
  - `internal_id` (string, required) — non-nil target user UUID
  - `is_agentic` (optional) — whether the write is agent-driven
- **Output**
  - (empty success)
- **Errors**
  - `Unauthenticated` — missing/invalid `x-user-id` metadata
  - `InvalidArgument` — missing `organization_id` or `internal_id`
  - `NotFound` — caller is not an active member (gate) or target missing
  - `PermissionDenied` — caller lacks `org.members.manage`
  - `Unavailable` — membership service unreachable (passed through)
  - `Internal` — unexpected failure, including empty downstream response

### `CreateInvitation`
- **Does:** Create an invitation for an organization via the membership service
- **Permission:** `Internal` (downstream enforces `org.invitations.manage`)
- **Input**
  - `organization_id` (string, required) — non-nil org UUID the caller belongs to
  - `email` (string, required) — invitee email (hashed server-side)
  - `role_ids[]` (optional) — roles to grant on acceptance
  - `expires_in_hours` (optional) — invitation expiry, 0 = 168h (7 days), max 720h
- **Output**
  - `invitation` — the created invitation
  - `token` — plaintext invitation token (returned exactly once)
- **Errors**
  - `Unauthenticated` — missing/invalid `x-user-id` metadata
  - `InvalidArgument` — missing `organization_id` or `email`
  - `NotFound` — caller is not an active member (gate)
  - `PermissionDenied` — caller lacks `org.invitations.manage` or requested roles
  - `Unavailable` — membership service unreachable (passed through)
  - `Internal` — unexpected failure, including empty downstream response

### `AcceptInvitation`
- **Does:** Accept an invitation via the membership service
- **Permission:** `Internal`
- **Input**
  - `token` (string, required) — invitation token
  - `email` (optional) — required unless the invitation resolved an internal_id
- **Output**
  - `member` — the member that was created
- **Errors**
  - `Unauthenticated` — missing/invalid `x-user-id` metadata
  - `InvalidArgument` — missing `token`
  - `NotFound` — invitation missing or expired
  - `Unavailable` — membership service unreachable (passed through)
  - `Internal` — unexpected failure, including empty downstream response

### `CreateEntity`
- **Does:** Create an entity definition via the entity service
- **Permission:** `Internal` (downstream enforces `entity.definition.create`)
- **Input**
  - `organization_id` (string, required) — non-nil org UUID the caller belongs to
  - `name` (string, required) — entity slug, unique per org
  - `display_name` (string, required) — human-readable name
  - `description` (string, required) — entity description
  - `is_agentic` (optional) — whether the write is agent-driven
- **Output**
  - `entity` — the created entity definition
- **Errors**
  - `Unauthenticated` — missing/invalid `x-user-id` metadata
  - `InvalidArgument` — missing `organization_id` or `name`
  - `NotFound` — caller is not an active member (gate)
  - `AlreadyExists` — entity name already taken
  - `Unavailable` — entity service unreachable (passed through)
  - `Internal` — unexpected failure, including empty downstream response

### `UpdateEntity`
- **Does:** Update an entity definition via the entity service
- **Permission:** `Internal` (downstream enforces `entity.definition.update`)
- **Input**
  - `organization_id` (string, required) — non-nil org UUID the caller belongs to
  - `id` (string, required) — non-nil entity UUID
  - `display_name` (optional) — new display name
  - `description` (optional) — new description (rejected for default entities)
  - `is_agentic` (optional) — whether the write is agent-driven
- **Output**
  - `entity` — the updated entity definition
- **Errors**
  - `Unauthenticated` — missing/invalid `x-user-id` metadata
  - `InvalidArgument` — missing `organization_id` or `id`
  - `NotFound` — caller is not an active member (gate) or entity missing
  - `PermissionDenied` — caller lacks `entity.definition.update`
  - `Unavailable` — entity service unreachable (passed through)
  - `Internal` — unexpected failure, including empty downstream response

### `DeleteEntity`
- **Does:** Delete an entity definition via the entity service
- **Permission:** `Internal` (downstream enforces `entity.definition.delete`)
- **Input**
  - `organization_id` (string, required) — non-nil org UUID the caller belongs to
  - `id` (string, required) — non-nil entity UUID
  - `is_agentic` (optional) — whether the write is agent-driven
- **Output**
  - (empty success)
- **Errors**
  - `Unauthenticated` — missing/invalid `x-user-id` metadata
  - `InvalidArgument` — missing `organization_id` or `id`
  - `NotFound` — caller is not an active member (gate) or entity missing
  - `PermissionDenied` — caller lacks `entity.definition.delete`
  - `Unavailable` — entity service unreachable (passed through)
  - `Internal` — unexpected failure, including empty downstream response

### `CreateField`
- **Does:** Create a field definition on an entity via the entity service
- **Permission:** `Internal` (downstream enforces `entity.field.create`)
- **Input**
  - `organization_id` (string, required) — non-nil org UUID the caller belongs to
  - `entity_id` (string, required) — non-nil entity UUID
  - `name` (string, required) — field slug
  - `display_name` (string, required) — human-readable name
  - `description` (string, required) — field description
  - `field_type` (string, required) — UI label (text, number, enum, ...)
  - `is_required` (boolean) — whether the field is required
  - `is_unique` (boolean) — whether values must be unique
  - `is_sensitive` (boolean) — whether values are sensitive
  - `enum_options[]` (optional) — enum values for enum fields
  - `reference_entity_id` (optional) — referenced entity for reference fields
  - `sort_order` (int32) — display order
  - `is_agentic` (optional) — whether the write is agent-driven
- **Output**
  - `field` — the created field definition
- **Errors**
  - `Unauthenticated` — missing/invalid `x-user-id` metadata
  - `InvalidArgument` — missing `organization_id`, `entity_id`, or `name`
  - `NotFound` — caller is not an active member (gate) or entity missing
  - `AlreadyExists` — field name already taken
  - `Unavailable` — entity service unreachable (passed through)
  - `Internal` — unexpected failure, including empty downstream response

### `UpdateField`
- **Does:** Update a field definition via the entity service
- **Permission:** `Internal` (downstream enforces `entity.field.update`)
- **Input**
  - `organization_id` (string, required) — non-nil org UUID the caller belongs to
  - `id` (string, required) — non-nil field UUID
  - `display_name` (optional) — new display name
  - `description` (optional) — new description (rejected for default fields)
  - `is_required` (optional) — new required flag
  - `is_unique` (optional) — new unique flag
  - `is_sensitive` (optional) — new sensitive flag
  - `enum_options[]` (optional) — replacement enum values
  - `sort_order` (optional) — new display order
  - `is_agentic` (optional) — whether the write is agent-driven
- **Output**
  - `field` — the updated field definition
- **Errors**
  - `Unauthenticated` — missing/invalid `x-user-id` metadata
  - `InvalidArgument` — missing `organization_id` or `id`
  - `NotFound` — caller is not an active member (gate) or field missing
  - `PermissionDenied` — caller lacks `entity.field.update`
  - `Unavailable` — entity service unreachable (passed through)
  - `Internal` — unexpected failure, including empty downstream response

### `DeleteField`
- **Does:** Delete a field definition via the entity service
- **Permission:** `Internal` (downstream enforces `entity.field.delete`)
- **Input**
  - `organization_id` (string, required) — non-nil org UUID the caller belongs to
  - `id` (string, required) — non-nil field UUID
  - `is_agentic` (optional) — whether the write is agent-driven
- **Output**
  - (empty success)
- **Errors**
  - `Unauthenticated` — missing/invalid `x-user-id` metadata
  - `InvalidArgument` — missing `organization_id` or `id`
  - `NotFound` — caller is not an active member (gate) or field missing
  - `PermissionDenied` — caller lacks `entity.field.delete`
  - `Unavailable` — entity service unreachable (passed through)
  - `Internal` — unexpected failure, including empty downstream response

### `UpsertUserProfile`
- **Does:** Create or update the caller's own profile via the user service
- **Permission:** `Internal` (user service enforces caller match)
- **Input**
  - `name` (string, required) — display name
  - `avatar_url` (string, optional) — avatar URL
- **Output**
  - `profile` — the upserted profile
- **Errors**
  - `Unauthenticated` — missing/invalid `x-user-id` metadata
  - `Unavailable` — user service unreachable (passed through)
  - `Internal` — unexpected failure, including empty downstream response

### `DeleteUserProfile`
- **Does:** Soft-delete the caller's own profile via the user service
- **Permission:** `Internal` (user service enforces caller match)
- **Input**
  - (none) — caller is taken from `x-user-id` metadata
- **Output**
  - (empty success)
- **Errors**
  - `Unauthenticated` — missing/invalid `x-user-id` metadata
  - `NotFound` — no profile to delete (acceptable goal state)
  - `Unavailable` — user service unreachable (passed through)
  - `Internal` — unexpected failure, including empty downstream response

### `ListProviders`
- **Does:** List the caller's linked OAuth provider accounts via identity-link
- **Permission:** `Internal`
- **Input**
  - (none) — caller is taken from `x-user-id` metadata
- **Output**
  - `providers[]` — provider accounts (id, provider, created_at)
- **Errors**
  - `Unauthenticated` — missing/invalid `x-user-id` metadata
  - `Unavailable` — identity-link unreachable (passed through)
  - `Internal` — unexpected failure, including empty downstream response

### `EnsureUser`
- **Does:** Sign-in workflow: resolve-or-create identity, then create the profile from the OAuth name only if none exists
- **Permission:** `Internal` (no `x-user-id` required; exempt like identity-link sign-in entry points)
- **Input**
  - `provider` (string, required) — normalized provider id (e.g. `google`)
  - `provider_subject` (string, required) — provider subject id
  - `email` (string, required) — verified email; hashed by identity-link, never returned
  - `name` (string, optional) — OAuth display name; empty skips profile handling
  - `avatar_url` (string, optional) — OAuth avatar URL for a newly created profile
- **Output**
  - `user_id` — internal user UUID
  - `profile_created` — true when this call created the profile
  - `profile_existed` — true when a profile already existed (never overwritten)
- **Errors**
  - `InvalidArgument` — empty `provider`, `provider_subject`, or `email`
  - `Unavailable` — identity-link unreachable (passed through)
  - `Internal` — identity-link returned no user, or unexpected failure
- **Notes:** Profile legs are best-effort (identity without profile is accepted); no audit entry is written

### `CreateOrganizationWithDefaults`
- **Does:** Create an organization (caller becomes Owner), then seed the platform default entities into it
- **Permission:** `Internal` (downstream membership create; caller must be authenticated)
- **Input**
  - `name` (string, optional) — display name; empty defaults downstream
  - `slug` (string, required) — unique org slug
- **Output**
  - `organization` — created organization (id, name, slug, status, timestamps)
  - `seeded_entity_count` — number of default entities seeded
- **Errors**
  - `Unauthenticated` — missing/invalid `x-user-id` metadata
  - `InvalidArgument` — empty `slug`, or downstream validation failure
  - `AlreadyExists` — slug already taken (from membership)
  - `Unavailable` — a downstream service unreachable (passed through)
  - `Internal` — unexpected failure, including empty downstream response
- **Notes:** Seed failure after creation fails the RPC (org exists without defaults; retrying the slug returns `AlreadyExists`); audit append stays in membership

## Security
- Every RPC except health requires a valid non-nil `x-user-id`; the caller ID is forwarded unchanged, never synthesized or replaced
- No privileged/superuser identity is used; downstream services enforce all permissions and tenancy as before
- No business audit is written by Orchestra in v1; domain services keep audit ownership (reads produce none; workflow legs rely on the domain appends, e.g. membership `create-organization`)
- `EnsureUser` is exempt from `x-user-id` (no session exists yet) and synthesizes downstream caller metadata from the resolved identity for its profile legs only
- No PII, emails, or record data are stored or logged; slog system logs carry movement/downstream names, opaque IDs, method, code, counts, and latency only (`LOG_LEVEL=trace|debug|info|warn|error`)
- Downstream calls use insecure credentials with a 4s timeout (`DOWNSTREAM_TIMEOUT`); keep services on the private network

## Dependencies
| Service / Library | Why |
|-------------------|-----|
| user | `GetUser`/`UpsertUser`/`DeleteUser` profile reads and mutations |
| membership | Gate, members/roles/permissions reads, batched capability checks, org create, role/field mutations, invitations |
| entity | `GetOrganizationEntitiesJson` whole-org schema; `SeedDefaultEntities` for create-org workflow; entity/field mutations |
| record | `CreateRecord`/`GetRecord`/`UpdateRecord`/`DeleteRecord`/`ListRecords`/`ListFilterableFields` |
| identity-link | `GetOrCreate` for `EnsureUser`; `ListProviders` for OAuth accounts |
| `google.golang.org/grpc` | Serves `orchestra.v1.OrchestraService` and downstream clients |
| `github.com/google/uuid` | `x-user-id` validation and request IDs |
| `google.golang.org/protobuf` | Proto runtime and well-known types (`Timestamp`) |

> The UI no longer imports or calls any domain service directly. Every UI → backend call goes through Orchestra (or is a pure client-side operation). The log and agent services remain out of Orchestra's scope in v1.
