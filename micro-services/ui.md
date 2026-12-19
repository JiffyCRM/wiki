# ui

> Next.js frontend and backend-for-frontend: OAuth sessions plus `/api` routes proxying backend gRPC services.

## Responsibilities
- Serve gated pages and own Google/Microsoft OAuth sign-in, resolving provider identities to identity-link internal IDs
- Expose session-authenticated `/api` routes for profile, organizations, members, roles, permissions, invitations, entities, and records
- Broker browser calls to backend gRPC services using the session user as `x-user-id` (plus a signed assertion only for email)

## Key Behaviors
- Page proxy is deny-by-default: only `/`, `/login`, `/api/auth` are public; `/api` routes skip the proxy and enforce the session in each handler (`401` JSON)
- Onboarding gate on page requests: a definitive user-profile `NotFound` redirects to `/welcome`, existing profiles on `/welcome` redirect to `/organizations`, other profile errors fail open
- Org-scoped `/api` routes first require the caller to have an active membership in the path org (via `ListMyOrganizations`), else `404`; backend services still enforce per-operation permissions
- Downstream gRPC calls are insecure-credential, 5s deadline, with `x-user-id` set to the session user; responses are normalized to snake_case with ISO timestamps

## API

### `GET|POST /api/auth/[...nextauth]`
- **Does:** Handle NextAuth sign-in, OAuth callbacks, session, CSRF, providers, and sign-out
- **Permission:** `Internal`
- **Input**
  - `[...nextauth]` (string, required) — NextAuth catch-all action/provider segments
  - `code`/`state` (string, optional) — OAuth callback query parameters on provider callback
- **Output**
  - (varies) — NextAuth JSON for session/providers/CSRF, or redirects after sign-in/sign-out
- **Errors**
  - `302` — failed sign-in redirects to `/login` with an error parameter
- **Notes:** Public by proxy allowlist; successful sign-in redirects to `/organizations`

### `signInWithGoogle` (server action)
- **Does:** Start Google OAuth sign-in
- **Permission:** `Internal`
- **Input**
  - (none) — no arguments
- **Output**
  - (redirect) — redirects to Google, then to `/organizations` after callback
- **Errors**
  - `302` — redirects to `/login?error=google_not_configured` when Google env vars are missing
- **Notes:** Signing in resolves the verified Google identity via identity-link `GetOrCreate`

### `signInWithMicrosoft` (server action)
- **Does:** Start Microsoft Entra ID OAuth sign-in
- **Permission:** `Internal`
- **Input**
  - (none) — no arguments
- **Output**
  - (redirect) — redirects to Microsoft, then to `/organizations` after callback
- **Errors**
  - `302` — redirects to `/login?error=microsoft_not_configured` when Microsoft env vars are missing
- **Notes:** Tenant allowlist (`ALLOWED_MICROSOFT_TENANT_IDS`) is enforced at callback when configured

### `signOutAction` (server action)
- **Does:** Sign out the current session
- **Permission:** `Internal`
- **Input**
  - (none) — no arguments
- **Output**
  - (redirect) — redirects to `/login`
- **Errors**
  - `302` — always redirects to `/login` after sign-out

### `GET /api/user/profile`
- **Does:** Get the caller's profile, or `null` when none exists yet
- **Permission:** `Internal`
- **Input**
  - (none) — caller is taken from the session
- **Output**
  - `profile` — profile object, or `null` when the user service returns NotFound
  - `profile.internal_id` — internal user UUID
  - `profile.name` — profile name
  - `profile.avatar_url` — avatar URL, may be empty
  - `profile.created_at` — creation timestamp
  - `profile.updated_at` — last update timestamp
- **Errors**
  - `401` — no session, or downstream `Unauthenticated`
  - `400` — downstream `InvalidArgument`
  - `403` — downstream `PermissionDenied`
  - `500` — any other downstream or unexpected failure

### `PUT /api/user/profile`
- **Does:** Create or update the caller's own profile
- **Permission:** `Internal`
- **Input**
  - `name` (string, required) — trimmed, non-empty, ≤100 chars
  - `avatar_url` (string, optional) — trimmed, ≤2048 chars; empty allowed
- **Output**
  - `profile` — saved profile object with `internal_id`, `name`, `avatar_url`, `created_at`, `updated_at`
- **Errors**
  - `401` — no session, or downstream `Unauthenticated`
  - `400` — missing/overlong `name`, overlong `avatar_url`, or downstream `InvalidArgument`
  - `403` — downstream `PermissionDenied`
  - `500` — any other downstream failure, including downstream `NotFound`

### `DELETE /api/user/profile`
- **Does:** Soft-delete the caller's profile
- **Permission:** `Internal`
- **Input**
  - (none) — caller is taken from the session
- **Output**
  - `ok` — `true`, also when the profile was already missing
- **Errors**
  - `401` — no session, or downstream `Unauthenticated`
  - `400` — downstream `InvalidArgument`
  - `403` — downstream `PermissionDenied`
  - `500` — any other downstream failure
- **Notes:** Identity-link record and session survive; a later `PUT` restores the profile

### `GET /api/user/providers`
- **Does:** List the caller's linked OAuth provider accounts, without provider subjects
- **Permission:** `Internal`
- **Input**
  - (none) — caller is taken from the session
- **Output**
  - `providers[].id` — provider account link UUID
  - `providers[].provider` — provider name, e.g. `google`
  - `providers[].created_at` — link creation timestamp
- **Errors**
  - `401` — no session, or downstream `Unauthenticated`
  - `500` — any other downstream failure

### `GET /api/organizations`
- **Does:** List organizations where the caller is an active member
- **Permission:** `Internal`
- **Input**
  - (none) — caller is taken from the session
- **Output**
  - `organizations[].organization_id` — organization UUID
  - `organizations[].name` — display name
  - `organizations[].slug` — unique slug
  - `organizations[].status` — `active` or `suspended`
  - `organizations[].created_at` — creation timestamp
  - `organizations[].updated_at` — last update timestamp
- **Errors**
  - `401` — no session, or downstream `Unauthenticated`
  - `500` — any other downstream failure

### `POST /api/organizations`
- **Does:** Create an organization owned by the caller
- **Permission:** `Internal`
- **Input**
  - `slug` (string, required) — trimmed/lowercased, ≤64 chars, `^[a-z0-9]+(?:-[a-z0-9]+)*$`
  - `name` (string, optional) — trimmed, ≤100 chars; empty defaults to the slug
- **Output**
  - `organization_id` — organization UUID
  - `name` — display name
  - `slug` — unique slug
  - `status` — `active` on creation
  - `created_at` — creation timestamp
  - `updated_at` — last update timestamp
- **Errors**
  - `401` — no session, or downstream `Unauthenticated`
  - `400` — missing/invalid slug, overlong name, or downstream `InvalidArgument`
  - `409` — downstream `AlreadyExists` (slug taken)
  - `500` — any other downstream failure

### `GET /api/organizations/[id]`
- **Does:** Get one of the caller's active organizations by ID
- **Permission:** `Internal`
- **Input**
  - `id` (string, required) — organization UUID from the path
- **Output**
  - `organization_id` — organization UUID
  - `name` — display name
  - `slug` — unique slug
  - `status` — `active` or `suspended`
  - `created_at` — creation timestamp
  - `updated_at` — last update timestamp
- **Errors**
  - `401` — no session, or downstream `Unauthenticated`
  - `404` — organization not in the caller's active memberships
  - `500` — any other downstream failure
- **Notes:** Implemented by filtering `ListMyOrganizations`; there is no membership `GetOrganization` call, so suspended memberships read as `404`

### `POST /api/organizations/join`
- **Does:** Accept an organization invitation by token for the caller
- **Permission:** `Internal`
- **Input**
  - `token` (string, required) — invitation plaintext token
  - `email` (string, required) — invited email; always required by this route even when the invitation already resolved a user
- **Output**
  - `organization_id` — organization UUID
  - `internal_id` — accepting user UUID
  - `status` — `active`
  - `joined_at` — join timestamp
  - `roles` — explicitly assigned `Role` objects from the invitation
  - `highest_position` — minimum explicit-role position, or `1000000` if none
  - `created_at` — creation timestamp
  - `updated_at` — last update timestamp
- **Errors**
  - `401` — no session, or downstream `Unauthenticated`
  - `400` — missing `token` or `email`
  - `500` — any other downstream failure, including `PermissionDenied`/`NotFound`/`FailedPrecondition`/`AlreadyExists`, and malformed JSON

### `GET /api/organizations/[id]/members`
- **Does:** List org members with profile names/avatars and caller capability flags
- **Permission:** `org.members.read`
- **Input**
  - `id` (string, required) — organization UUID from the path
- **Output**
  - `members[]` — member objects as in `POST /api/organizations/join`, plus `name` and `avatar_url` (null when no profile/lookup fails)
  - `canManageMembers` — whether the caller holds `org.members.manage`; `false` on check failure
  - `canAssignRoles` — whether the caller holds `org.roles.assign`; `false` on check failure
  - `currentUserId` — caller user UUID
- **Errors**
  - `401` — no session, or downstream `Unauthenticated`
  - `403` — downstream `PermissionDenied` (e.g. missing `org.members.read`)
  - `404` — organization not in the caller's active memberships
  - `500` — any other downstream failure

### `PUT /api/organizations/[id]/members/[memberId]`
- **Does:** Diff-assign and diff-remove a member's roles in one call
- **Permission:** `org.roles.assign`
- **Input**
  - `id` (string, required) — organization UUID from the path
  - `memberId` (string, required) — target member UUID from the path
  - `add_role_ids` (repeated string, optional) — roles to assign; absent/non-array defaults to `[]`
  - `remove_role_ids` (repeated string, optional) — roles to remove after assigning; absent/non-array defaults to `[]`
- **Output**
  - `ok` — `true`; also returned with no downstream role call when both lists are empty
- **Errors**
  - `401` — no session, or downstream `Unauthenticated`
  - `403` — downstream `PermissionDenied`
  - `404` — organization not in the caller's active memberships, or downstream `NotFound`
  - `400` — non-string-array `add_role_ids`/`remove_role_ids`, or downstream `InvalidArgument`
  - `409` — downstream `AlreadyExists`
  - `500` — any other downstream failure
- **Notes:** Non-string entries are rejected; assignments run before removals with no rollback between them

### `DELETE /api/organizations/[id]/members/[memberId]`
- **Does:** Remove (kick) a member from the organization
- **Permission:** `org.members.manage`
- **Input**
  - `id` (string, required) — organization UUID from the path
  - `memberId` (string, required) — target member UUID from the path
- **Output**
  - `ok` — `true`
- **Errors**
  - `401` — no session, or downstream `Unauthenticated`
  - `403` — downstream `PermissionDenied`
  - `404` — organization not in the caller's active memberships, or downstream `NotFound`
  - `400` — target is the caller (`You cannot kick yourself`), checked before the org gate, or downstream `InvalidArgument`
  - `409` — downstream `AlreadyExists`
  - `500` — any other downstream failure

### `GET /api/organizations/[id]/roles`
- **Does:** List org roles by ascending position, with a caller capability flag
- **Permission:** `org.roles.read`
- **Input**
  - `id` (string, required) — organization UUID from the path
- **Output**
  - `roles[]` — role objects; see `POST /api/organizations/[id]/roles` for fields
  - `canManageRoles` — whether the caller holds `org.roles.manage`; `false` on check failure
- **Errors**
  - `401` — no session, or downstream `Unauthenticated`
  - `403` — downstream `PermissionDenied`
  - `404` — organization not in the caller's active memberships, or downstream `NotFound`
  - `400` — downstream `InvalidArgument`
  - `409` — downstream `AlreadyExists`
  - `500` — any other downstream failure

### `POST /api/organizations/[id]/roles`
- **Does:** Create a custom role with a permission set
- **Permission:** `org.roles.manage`
- **Input**
  - `id` (string, required) — organization UUID from the path
  - `name` (string, required) — trimmed, non-empty role name
  - `permissions` (repeated string, required) — permission codes; must be an array (may be empty), blank/non-string entries are dropped
- **Output**
  - `role` — created role object
  - `role.role_id` — role UUID
  - `role.organization_id` — organization UUID
  - `role.name` — role name
  - `role.position` — hierarchy position; lower = higher rank
  - `role.is_everyone` — `false` for created roles
  - `role.is_default` — stored default flag
  - `role.color` — stored color, may be empty
  - `role.hoist` — display flag
  - `role.mentionable` — mentionable flag
  - `role.permissions` — granted permission codes
  - `role.created_at` — creation timestamp
  - `role.updated_at` — last update timestamp
- **Errors**
  - `401` — no session, or downstream `Unauthenticated`
  - `403` — downstream `PermissionDenied`
  - `404` — organization not in the caller's active memberships, or downstream `NotFound`
  - `400` — missing name/permissions list, or downstream `InvalidArgument`
  - `409` — role name already exists in this org (body `code: ROLE_NAME_EXISTS`)
  - `500` — any other downstream failure
- **Notes:** Only `name` and `permissions` are forwarded; color/hoist/mentionable/position cannot be set here

### `PUT /api/organizations/[id]/roles/[roleId]`
- **Does:** Update a role's name and/or replace its full permission set
- **Permission:** `org.roles.manage`
- **Input**
  - `id` (string, required) — organization UUID from the path
  - `roleId` (string, required) — role UUID from the path
  - `name` (string, optional) — trimmed non-empty replacement name; omit for `@everyone`
  - `permissions` (repeated string, optional) — if an array is present, it replaces the full set (blank/non-string entries dropped); omitted leaves the set unchanged
- **Output**
  - `role` — updated role object with the same fields as `POST /api/organizations/[id]/roles`
- **Errors**
  - `401` — no session, or downstream `Unauthenticated`
  - `403` — downstream `PermissionDenied`
  - `404` — organization not in the caller's active memberships, or downstream `NotFound`
  - `400` — nothing to update, empty name, or downstream `InvalidArgument`
  - `409` — role name already exists in this org (body `code: ROLE_NAME_EXISTS`)
  - `500` — any other downstream failure

### `DELETE /api/organizations/[id]/roles/[roleId]`
- **Does:** Delete a role from the organization
- **Permission:** `org.roles.manage`
- **Input**
  - `id` (string, required) — organization UUID from the path
  - `roleId` (string, required) — role UUID from the path
- **Output**
  - `ok` — `true`
- **Errors**
  - `401` — no session, or downstream `Unauthenticated`
  - `403` — downstream `PermissionDenied`
  - `404` — organization not in the caller's active memberships, or downstream `NotFound`
  - `400` — downstream `InvalidArgument` (e.g. `@everyone`)
  - `409` — downstream `AlreadyExists`
  - `500` — any other downstream failure

### `POST /api/organizations/[id]/roles/reorder`
- **Does:** Persist a new hierarchy order for roles below the caller's highest role
- **Permission:** `org.roles.manage`
- **Input**
  - `id` (string, required) — organization UUID from the path
  - `role_ids` (repeated string, required) — role UUIDs in desired order; must be an array (may be empty), blank/non-string entries are dropped
- **Output**
  - `roles` — full updated role list
- **Errors**
  - `401` — no session, or downstream `Unauthenticated`
  - `403` — downstream `PermissionDenied`
  - `404` — organization not in the caller's active memberships, or downstream `NotFound`
  - `400` — `role_ids` is not an array, or downstream `InvalidArgument`
  - `409` — downstream `AlreadyExists`
  - `500` — any other downstream failure, including downstream `Aborted` from membership

### `GET /api/organizations/[id]/logs`
- **Does:** List audit entries with server-side name resolution (users, entities/fields, roles) and deleted-subject fallbacks
- **Permission:** `Internal` (backend enforces `log.read`)
- **Input**
  - `id` (string, required) — organization UUID from the path
  - `filters` (string, optional) — JSON array of `{field, op, value?}`; `created_at` bounds use `gte`/`lte`
  - `sort` (string, optional) — `asc` or `desc`; absent = `desc`
  - `limit` (string, optional) — clamped to 1-200, default 50
  - `offset` (string, optional) — minimum 0, default 0
- **Output**
  - `entries[].text` — rendered sentence, e.g. "Alice created Account"; agentic entries append " via an agent"
  - `entries[].ids` — full subject UUIDs behind the sentence, exposed only via title/hover
  - `entries[].created_at` — DB timestamp (ISO); timezone/12-24h conversion is client-side
  - `entries[].is_agentic` — whether performed via an agent
  - `totalCount` — total matching entries
  - `canReadLogs` — best-effort capability flag, `false` on check failure
- **Errors**
  - `401` — no session, or downstream `Unauthenticated`
  - `403` — downstream `PermissionDenied` (missing `log.read`)
  - `404` — organization not in the caller's active memberships
  - `400` — malformed `filters` or invalid `sort`
  - `500` — any other downstream failure
- **Notes:** Unresolved subjects render "Deleted user/entity/field/role (first8id)"; records render "a record"; name lookups run in parallel and degrade to fallback labels

### Logs page (`/organizations/[id]/logs`)
- **Does:** Read-only audit log page: sidebar entry, filter toolbar, paginated table of server-rendered sentences with hover-only ids
- **Permission:** `Internal` (page gate + backend `log.read`)
- **Input**
  - Toolbar filters, all AND-combined: event type, created-date range, person (involves = actor OR target via `involves_user`), entity, role, field, and performed-by (user/agent via `is_agentic`); sort direction
  - Query params on the BFF route: `filters` (JSON), `sort` (`asc`/`desc`), `limit` (page size 20), `offset`
- **Output**
  - Table rows: action sentence (+ "agent" badge when agentic) and 12-hour local timestamp; full UUIDs in the row `title` only
  - Pagination window with first/last/current±1 and ellipses; entry count from `totalCount`
- **Errors**
  - Page renders empty state with Clear filters when the route returns no entries; route errors degrade to empty data
- **Notes:** Subject dropdown options load from the members/roles/entities routes (best-effort); client-side only presentation — reuses `GET /api/organizations/[id]/logs`

### `GET /api/organizations/[id]/permissions`
- **Does:** Get the permission catalogue plus the caller's effective permission codes
- **Permission:** `org.roles.read`
- **Input**
  - `id` (string, required) — organization UUID from the path
- **Output**
  - `permissions[].permission_id` — permission UUID
  - `permissions[].code` — permission code
  - `permissions[].description` — permission description
  - `effectivePermissions` — caller's effective codes, or `null` when that lookup fails
- **Errors**
  - `401` — no session, or downstream `Unauthenticated`
  - `403` — downstream `PermissionDenied`
  - `404` — organization not in the caller's active memberships
  - `500` — any other downstream failure

### `GET /api/organizations/[id]/invitations`
- **Does:** Return invitations for an organization
- **Permission:** `Internal`
- **Input**
  - `id` (string, required) — organization UUID from the path
- **Output**
  - `invitations` — always an empty array; Not implemented (the membership list call is not wired into this route)
- **Errors**
  - `401` — no session, or downstream `Unauthenticated` from the org gate
  - `404` — organization not in the caller's active memberships
  - `500` — any other downstream failure from the org gate

### `POST /api/organizations/[id]/invitations`
- **Does:** Create an invitation
- **Permission:** `Internal`
- **Input**
  - `id` (string, required) — organization UUID from the path
- **Output**
  - (none) — Not implemented; always returns `501` after the org gate
- **Errors**
  - `401` — no session, or downstream `Unauthenticated` from the org gate
  - `404` — organization not in the caller's active memberships
  - `500` — any other downstream failure from the org gate
  - `501` — Not implemented

### `GET /api/organizations/[id]/entities`
- **Does:** Get all entity definitions with fields, the same schema as JSON, and caller capability flags
- **Permission:** `entity.definition.read`
- **Input**
  - `id` (string, required) — organization UUID from the path
- **Output**
  - `entities[]` — entity objects merged with their `fields` arrays; entity/field fields as in `POST /api/organizations/[id]/entities`
  - `json` — protojson schema document with `createdBy` stripped; empty string when it cannot be parsed
  - `canDeleteEntities` — caller holds `entity.definition.delete`; `false` on check failure
  - `canUpdateEntities` — caller holds `entity.definition.update`; `false` on check failure
  - `canCreateRecords` — caller holds `record.create`; `false` on check failure
- **Errors**
  - `401` — no session, or downstream `Unauthenticated`
  - `403` — downstream `PermissionDenied`
  - `404` — organization not in the caller's active memberships, or downstream `NotFound`
  - `500` — any other downstream failure, including downstream `InvalidArgument`

### `POST /api/organizations/[id]/entities`
- **Does:** Create an entity and then create each submitted field in order
- **Permission:** `entity.definition.create`
- **Input**
  - `id` (string, required) — organization UUID from the path
  - `name` (string, required) — trimmed non-empty entity name; reserved field-type names are rejected
  - `displayName` (string, optional) — trimmed; empty defaults to `name`
  - `description` (string, optional) — trimmed; empty allowed
  - `fields` (array, optional) — field definitions to create after the entity; non-array defaults to `[]`
  - `fields[].name` (string, required) — field name; reserved field-type names are rejected
  - `fields[].fieldType` (string, required) — field type label, e.g. `text`, `enum`, `reference`
  - `fields[].displayName` (string, optional) — empty defaults to the field name
  - `fields[].description` (string, optional) — empty allowed
  - `fields[].isRequired`/`isUnique`/`isSensitive` (bool, optional) — coerced with `Boolean(...)`
  - `fields[].enumOptions` (repeated string, optional) — forwarded only when `fieldType` is `enum`
  - `fields[].referenceEntityId` (string, optional) — forwarded as supplied
- **Output**
  - `entity` — created entity object
  - `entity.id` — entity UUID
  - `entity.organization_id` — organization UUID
  - `entity.name` — entity name
  - `entity.display_name` — display name
  - `entity.description` — description
  - `entity.is_default` — `false` for created entities
  - `entity.created_at` — creation timestamp
  - `entity.updated_at` — last update timestamp
  - `fieldErrors` — per-field failure messages; empty on full success
- **Errors**
  - `401` — no session, or downstream `Unauthenticated`
  - `403` — downstream `PermissionDenied`
  - `404` — organization not in the caller's active memberships, or downstream `NotFound`
  - `400` — missing entity/field name or field type, or downstream `InvalidArgument`
  - `409` — reserved entity/field name, or downstream `AlreadyExists` (body `code: ENTITY_NAME_EXISTS`)
  - `207` — entity created but one or more fields failed (see `fieldErrors`)
  - `500` — any other downstream failure

### `PUT /api/organizations/[id]/entities/[entityId]`
- **Does:** Update an entity and sync its fields to the submitted list (update by ID, create without ID, delete missing)
- **Permission:** `entity.definition.update`
- **Input**
  - `id` (string, required) — organization UUID from the path
  - `entityId` (string, required) — entity UUID from the path
  - `displayName` (string, optional) — trimmed; empty is treated as absent
  - `description` (string, optional) — raw string when present; absent leaves it unchanged
  - `fields` (array, optional) — submitted field list; absent leaves fields untouched, empty array deletes all fields
  - `fields[].id` (string, optional) — existing field UUID to update; absent means create
  - `fields[].name`/`fieldType` (string, optional) — only validated/used for new fields; ignored for existing fields
  - `fields[].displayName` (string, optional) — empty defaults to the field name on update/create
  - `fields[].description` (string, optional) — omitted for locked default fields to leave their description untouched
  - `fields[].enumOptions` (repeated string, optional) — always sent on update/create from this route
  - `fields[].isRequired`/`isUnique`/`isSensitive` (bool, optional) — coerced with `Boolean(...)`
- **Output**
  - `entity` — updated entity object when an entity-level update ran, otherwise absent
  - `fieldErrors` — per-field failure messages, including fields that do not belong to this entity; empty on full success
- **Errors**
  - `401` — no session, or downstream `Unauthenticated`
  - `403` — downstream `PermissionDenied`
  - `404` — organization not in the caller's active memberships, or downstream `NotFound`
  - `400` — nothing to update, invalid new-field entries (missing name/type, unknown/reserved/duplicate type or name), or downstream `InvalidArgument`
  - `207` — entity/field sync partially failed (see `fieldErrors`)
  - `500` — any other downstream failure, including downstream `AlreadyExists`

### `DELETE /api/organizations/[id]/entities/[entityId]`
- **Does:** Delete an entity definition and cascade its fields
- **Permission:** `entity.definition.delete`
- **Input**
  - `id` (string, required) — organization UUID from the path
  - `entityId` (string, required) — entity UUID from the path
- **Output**
  - `ok` — `true`
- **Errors**
  - `401` — no session, or downstream `Unauthenticated`
  - `403` — downstream `PermissionDenied`
  - `404` — organization not in the caller's active memberships, or downstream `NotFound`
  - `400` — downstream `InvalidArgument`
  - `500` — any other downstream failure

### `GET /api/organizations/[id]/entities/[entityId]/records`
- **Does:** List records of one entity with JSON-encoded filters/sort and clamped pagination
- **Permission:** `record.read`
- **Input**
  - `id` (string, required) — organization UUID from the path
  - `entityId` (string, required) — entity definition UUID from the path
  - `filters` (string, optional) — JSON array of `{field, op, value?}`; absent means no filters
  - `sort` (string, optional) — JSON array of `{field, direction}` with direction exactly `asc` or `desc`
  - `limit` (string, optional) — page size query value; truncated and clamped to 1-200, non-finite defaults to 50
  - `offset` (string, optional) — page offset query value; truncated, minimum 0, non-finite defaults to 0
- **Output**
  - `records[]` — record objects with sensitive values included as stored
  - `records[].id` — record UUID
  - `records[].organization_id` — organization UUID
  - `records[].entity_definition_id` — entity definition UUID
  - `records[].data` — field values keyed by slug, converted from proto `Struct`
  - `records[].owner_id` — owner user UUID
  - `records[].creator_id` — creator user UUID
  - `records[].created_at` — creation timestamp
  - `records[].updated_at` — last update timestamp
  - `totalCount` — total matching records
  - `canUpdateRecords` — caller holds `record.update`; `false` on check failure
  - `canDeleteRecords` — caller holds `record.delete`; `false` on check failure
- **Errors**
  - `401` — no session, or downstream `Unauthenticated`
  - `403` — downstream `PermissionDenied`
  - `404` — organization not in the caller's active memberships, or downstream `NotFound`
  - `400` — malformed `filters`/`sort` JSON, or downstream `InvalidArgument`
  - `409` — downstream `AlreadyExists`
  - `500` — any other downstream failure

### `POST /api/organizations/[id]/entities/[entityId]/records`
- **Does:** Create a record on an entity from a JSON data object
- **Permission:** `record.create`
- **Input**
  - `id` (string, required) — organization UUID from the path
  - `entityId` (string, required) — entity definition UUID from the path
  - `data` (object, required) — field values keyed by slug; must be a non-array object
- **Output**
  - `record` — created record object with the same fields as `GET /api/organizations/[id]/entities/[entityId]/records` items
- **Errors**
  - `401` — no session, or downstream `Unauthenticated`
  - `403` — downstream `PermissionDenied`
  - `404` — organization not in the caller's active memberships, or downstream `NotFound`
  - `400` — missing/non-object `data`, or downstream `InvalidArgument`
  - `409` — downstream `AlreadyExists`
  - `500` — any other downstream failure
- **Notes:** No `strip_sensitive`, owner, or entity-name input is forwarded to the record service

### `GET /api/organizations/[id]/entities/[entityId]/records/[recordId]`
- **Does:** Fetch one record, including sensitive values, for editing
- **Permission:** `record.read`
- **Input**
  - `id` (string, required) — organization UUID from the path
  - `entityId` (string, required) — entity definition UUID from the path
  - `recordId` (string, required) — record UUID from the path
- **Output**
  - `record` — record object with the same fields as list items, sensitive values included
- **Errors**
  - `401` — no session, or downstream `Unauthenticated`
  - `403` — downstream `PermissionDenied`
  - `404` — organization not in the caller's active memberships, record not found, or the record belongs to a different entity in this org
  - `400` — downstream `InvalidArgument`
  - `409` — downstream `AlreadyExists`
  - `500` — any other downstream failure

### `PUT /api/organizations/[id]/entities/[entityId]/records/[recordId]`
- **Does:** Replace a record's data with the submitted complete object
- **Permission:** `record.update`
- **Input**
  - `id` (string, required) — organization UUID from the path
  - `entityId` (string, required) — entity definition UUID from the path
  - `recordId` (string, required) — record UUID from the path
  - `data` (object, required) — complete desired field values; must be a non-array object
- **Output**
  - `record` — updated record object with the same fields as list items
- **Errors**
  - `401` — no session, or downstream `Unauthenticated`
  - `403` — downstream `PermissionDenied`
  - `404` — organization not in the caller's active memberships, record not found, or the record belongs to a different entity in this org
  - `400` — missing/non-object `data`, or downstream `InvalidArgument`
  - `409` — downstream `AlreadyExists`
  - `500` — any other downstream failure
- **Notes:** The entity mismatch check runs after the downstream update has already applied

### `DELETE /api/organizations/[id]/entities/[entityId]/records/[recordId]`
- **Does:** Hard-delete a record after verifying it belongs to the path entity
- **Permission:** `record.delete`
- **Input**
  - `id` (string, required) — organization UUID from the path
  - `entityId` (string, required) — entity definition UUID from the path
  - `recordId` (string, required) — record UUID from the path
- **Output**
  - `ok` — `true`
- **Errors**
  - `401` — no session, or downstream `Unauthenticated`
  - `403` — downstream `PermissionDenied` (including when the pre-delete fetch is denied)
  - `404` — organization not in the caller's active memberships, record not found, or the record belongs to a different entity in this org
  - `400` — downstream `InvalidArgument`
  - `409` — downstream `AlreadyExists`
  - `500` — any other downstream failure
- **Notes:** The pre-delete fetch requires `record.read` in addition to `record.delete`

### `GET /api/organizations/[id]/entities/[entityId]/records/fields`
- **Does:** Get filterable-field metadata for an entity's records browser, deduplicated by name
- **Permission:** `record.read`
- **Input**
  - `id` (string, required) — organization UUID from the path
  - `entityId` (string, required) — entity definition UUID from the path
- **Output**
  - `fields[].name` — field slug or system column name
  - `fields[].display_name` — human-readable label
  - `fields[].field_type` — normalized field type label
  - `fields[].operators` — allowed filter operators
  - `fields[].enum_options` — enum options when applicable
  - `fields[].is_sensitive` — whether stripping would remove this field
- **Errors**
  - `401` — no session, or downstream `Unauthenticated`
  - `403` — downstream `PermissionDenied`
  - `404` — organization not in the caller's active memberships, or downstream `NotFound`
  - `400` — downstream `InvalidArgument`
  - `500` — any other downstream failure
- **Notes:** Duplicate names keep the later entry (the UI-facing system metadata wins over builder duplicates)

### `connectGmail` (server action)
- **Does:** Start a Gmail OAuth flow for an organization and redirect to the provider consent URL
- **Permission:** `Internal`
- **Input**
  - `organization_id` (string, required) — form field with the target organization UUID
- **Output**
  - (redirect) — sets a per-flow nonce cookie, then redirects to the email-service `authUrl`
- **Errors**
  - `302` — redirects to `/login` without a session, to `/gmail/connect?error=missing_organization` when blank, or to `/gmail/connect?error=init_failed&message=...` when email-service/signer setup fails
- **Notes:** The UI checks only session + non-empty org ID here; downstream proto declares `email.mailbox.manage` is required by the email service

### `GET /gmail/callback`
- **Does:** Complete a Gmail OAuth flow from provider callback parameters and redirect by outcome
- **Permission:** `Internal`
- **Input**
  - `state` (string, required) — `<flow_id>.<entropy>` returned by the provider
  - `code` (string, optional) — provider authorization code on success
  - `error` (string, optional) — provider error, e.g. `access_denied`
  - `outcome_type` (string, optional) — explicit `success`/`access_denied`/`error`, overrides `code`/`error`
  - `gmail_oauth_nonce_<flow_id>` (cookie, required) — per-flow nonce set by `connectGmail`, single-use
- **Output**
  - (redirect) — `/organizations` on success with a mailbox ID, otherwise `/gmail/connect` with an `error` (and `provider`/`message`) query parameter
- **Errors**
  - `302` — redirects to `/login` without a session, or to `/gmail/connect?error=missing_state|invalid_state|missing_nonce|complete_failed|auth_failed`
- **Notes:** Outcome is derived from query params, the nonce cookie is deleted only after a successful downstream call, and page proxy/onboarding gating also applies to this route

## Security
- Sessions are Auth.js JWTs (24h) carrying only the internal user ID; `email`/`name`/`picture` are stripped from the token and the session exposes only `user.id`
- Sign-in rejects missing/unverified (Google) emails, missing subjects, and Microsoft tenants outside `ALLOWED_MICROSOFT_TENANT_IDS` when configured; Microsoft subjects are `<tid>:<oid>` lowercased
- Caller identity for every downstream call comes from the session (`x-user-id`), never from request body/path client-supplied user IDs; org routes additionally require an active membership in the path org
- Best-effort capability/profile enrichment failures degrade to `false`/`null`/empty names and never authorize anything; backend permissions remain authoritative
- Record list/get BFF calls do not set `strip_sensitive`, so sensitive field values are returned to authorized browser callers; the entities JSON additionally strips `createdBy`
- The logs route returns only rendered display names; full UUIDs appear only in the hover-only `ids` array, and no record data or sensitive values are involved
- Gmail flow: 32-byte nonce in an `HttpOnly`/`Secure`/`SameSite=Lax` 600s cookie, only its SHA-256 hash leaves the UI, and email calls carry a 300s Ed25519 assertion (`iss=jiffycrm-ui`, `aud=jiffycrm-email`)
- All downstream gRPC uses insecure credentials with unauthenticated `x-user-id` metadata; keep backends on a private network

## Dependencies
| Service / Library | Why |
|-------------------|-----|
| identity-link | `GetOrCreate` at sign-in; `ListProviders` for linked sign-in methods |
| membership | Organizations, members, roles, permissions, effective permissions, invitations (accept/list helpers) |
| user | Caller profile get/upsert/delete, including the onboarding gate and member enrichment |
| entity-service | Entity/field definitions and whole-org schema JSON |
| record-service | Record CRUD, filtering/sorting, and filterable-field metadata |
| log | `ListLogs` for the audit log page (proto vendored in `ui/proto/log/v1`) |
| email-service | Gmail OAuth `CreateAuthRequest`/`CompleteAuth` (proto vendored in `ui/proto/email`; no email service in this workspace) |
| `next` | App Router pages, route handlers, server actions, proxy gating, and build (`next.config.ts`) |
| `react` / `react-dom` | Page and component UI runtime |
| `next-auth` | Google/Microsoft OAuth, JWT sessions, `authorized` callback, and page proxy |
| shadcn/ui (`shadcn` CLI + `components/ui/*`) | 63 vendored components (Button, Card, Dialog, Field, Input, Table, Toast, etc.) used across pages/features; `components.json` style `base-nova`, icon library `lucide` |
| `@base-ui/react` | Headless primitives underneath the shadcn components (dialog, select, popover, menu, tabs, slider, switch, tooltip, drawer, combobox, etc.) |
| `@shadcn/react` | `MessageScroller` and `Questionnaire` primitives used by vendored shadcn components |
| `@ui-sdk/react` / `@ui-sdk/core` | Agent snapshot bridge: `createAgent()` in `lib/agent.ts`, `AgentComponent` type on the homepage |
| `tailwindcss` (`@tailwindcss/turbopack`) | Utility styling and theme tokens via `app/globals.css`; Turbopack build integration |
| `tw-animate-css` | Tailwind animation utilities imported in `globals.css` |
| `class-variance-authority` | Variant styling (`cva`) for shadcn components |
| `cn` | Class-name joining utility, re-exported from `lib/utils.ts` and used throughout components |
| `lucide-react` | Icons throughout pages, features, and shadcn components |
| `cmdk` | Command-palette primitive behind `components/ui/command.tsx` |
| `embla-carousel-react` | Carousel primitive behind `components/ui/carousel.tsx` |
| `input-otp` | OTP input primitive behind `components/ui/input-otp.tsx` |
| `react-day-picker` | Calendar/date-picker behind `components/ui/calendar.tsx` |
| `date-fns` | Declared dependency of the date-picker stack; no direct source imports found |
| `react-resizable-panels` | Resizable panels in the app shell and `components/ui/resizable.tsx` |
| `recharts` | Chart primitive behind `components/ui/chart.tsx` |
| `libphonenumber-js` | Phone-number parsing/validation and country list (`lib/countries.ts`, record forms) |
| `shiki` | Syntax highlighting (`lib/highlighter.tsx`, code-block component) |
| `server-only` | Server-only import guard on the `lib/*` gRPC client modules |
| `@grpc/grpc-js` + `@grpc/proto-loader` | Server-only gRPC clients to the backend services (5s deadlines) |
| `typescript` (`@types/node`, `@types/react`, `@types/react-dom`) / `eslint` (`eslint-config-next`) / `tsx` | Type checking, linting, and the `lib/*` unit tests (`npm test`) |
