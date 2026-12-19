# membership

> Owns organizations, membership, roles, hierarchy, permissions, and invitations.

## Responsibilities
- Own organizations and per-organization membership and member status
- Own roles, hierarchy positions, and permission assignments per organization
- Compute effective permissions and manage invitations

## Key Behaviors
- Tenant data is scoped by `organization_id`; authorized RPCs check the caller's active membership in that organization; successful create-organization, remove-member, role create/update/delete/reorder, and assign/remove-roles append an audit entry to log after commit, best-effort and async (`is_agentic` comes from the request field; the agent service sets `true`, UI omits)
- Effective permissions are the union of explicitly assigned roles plus `@everyone`; `*` expands to all concrete codes, inactive members get none
- Lower `position` = higher rank (Owner `0`, `@everyone` `1000000`); `highest_position` is the minimum explicit-role position, or `1000000` if none
- Effective permissions are cached in-process per org/user for 30s; `UpdateRole` does not invalidate the cache

## API

### `CreateOrganization`
- **Does:** Create an organization and make the caller its Owner
- **Permission:** `Internal`
- **Input**
  - `name` (string, optional) — trimmed, ≤100 bytes, no `\r\n\t`; empty defaults to `slug`
  - `slug` (string, required) — trimmed/lowercase, ≤64 bytes, `^[a-z0-9]+(?:-[a-z0-9]+)*$`
- **Output**
  - `organization_id` — organization UUID
  - `name` — display name
  - `slug` — unique slug
  - `status` — `active` on creation
  - `created_at` — creation timestamp
  - `updated_at` — last update timestamp
- **Errors**
  - `Unauthenticated` — missing/invalid `x-user-id` metadata
  - `InvalidArgument` — missing/invalid slug, or invalid name
  - `AlreadyExists` — slug already taken
  - `Internal` — unexpected failure
- **Notes:** Bootstrap also creates `@everyone`, Owner (`*`), and the caller's active membership in one transaction

### `GetOrganization`
- **Does:** Get an organization in the caller's tenant scope
- **Permission:** `org.organization.read`
- **Input**
  - `organization_id` (string, required) — valid non-nil UUID, trimmed
- **Output**
  - `organization_id` — organization UUID
  - `name` — display name
  - `slug` — unique slug, may be empty
  - `status` — `active` or `suspended`
  - `created_at` — creation timestamp
  - `updated_at` — last update timestamp
- **Errors**
  - `Unauthenticated` — missing/invalid `x-user-id` metadata
  - `InvalidArgument` — invalid `organization_id`
  - `PermissionDenied` — caller not an active member
  - `Internal` — unexpected failure
- **Notes:** A nonexistent organization is indistinguishable from non-membership (`PermissionDenied`)

### `UpdateOrganization`
- **Does:** Update organization name, slug, and/or status
- **Permission:** `org.organization.update`
- **Input**
  - `organization_id` (string, required) — valid non-nil UUID, trimmed
  - `name` (string, optional) — if present, trimmed, 1-100 bytes, no `\r\n\t`
  - `slug` (string, optional) — if present and non-empty, normalized as in `CreateOrganization`; present and empty clears it
  - `status` (string, optional) — `active` or `suspended`
- **Output**
  - `organization_id` — organization UUID
  - `name` — display name
  - `slug` — unique slug, may be empty
  - `status` — `active` or `suspended`
  - `created_at` — creation timestamp
  - `updated_at` — last update timestamp
- **Errors**
  - `Unauthenticated` — missing/invalid `x-user-id` metadata
  - `InvalidArgument` — invalid UUID, no fields set, or invalid name/slug/status
  - `PermissionDenied` — caller not an active member
  - `AlreadyExists` — slug already taken
  - `Internal` — unexpected failure
- **Notes:** At least one optional field must be set; suspended status does not itself block other RPCs

### `ListMyOrganizations`
- **Does:** List organizations where the caller is an active member
- **Permission:** `Internal`
- **Input**
  - (none) — no request fields
- **Output**
  - `organizations[].organization_id` — organization UUID
  - `organizations[].name` — display name
  - `organizations[].slug` — unique slug, may be empty
  - `organizations[].status` — `active` or `suspended`
  - `organizations[].created_at` — creation timestamp
  - `organizations[].updated_at` — last update timestamp
- **Errors**
  - `Unauthenticated` — missing/invalid `x-user-id` metadata
  - `Internal` — unexpected failure
- **Notes:** Suspended/invited memberships excluded; suspended organizations still listed

### `ListMembers`
- **Does:** List members of an organization, optionally filtered by status
- **Permission:** `org.members.read`
- **Input**
  - `organization_id` (string, required) — valid non-nil UUID, trimmed
  - `status_filter` (string, optional) — `invited`, `active`, or `suspended`
- **Output**
  - `members[].organization_id` — organization UUID
  - `members[].internal_id` — member user UUID
  - `members[].status` — `invited`, `active`, or `suspended`
  - `members[].joined_at` — join timestamp, may be absent
  - `members[].roles` — explicitly assigned `Role` objects only, excludes implicit `@everyone`
  - `members[].highest_position` — minimum explicit-role position, or `1000000` if none
  - `members[].created_at` — creation timestamp
  - `members[].updated_at` — last update timestamp
- **Errors**
  - `Unauthenticated` — missing/invalid `x-user-id` metadata
  - `InvalidArgument` — invalid `organization_id` or `status_filter`
  - `PermissionDenied` — caller not an active member, or missing `org.members.read`
  - `Internal` — unexpected failure
- **Notes:** Ordered by `joined_at`, then `created_at`, then `internal_id`

### `GetMember`
- **Does:** Get one member of an organization
- **Permission:** `org.members.read`
- **Input**
  - `organization_id` (string, required) — valid non-nil UUID, trimmed
  - `internal_id` (string, required) — target member UUID, trimmed
- **Output**
  - `organization_id` — organization UUID
  - `internal_id` — member user UUID
  - `status` — `invited`, `active`, or `suspended`
  - `joined_at` — join timestamp, may be absent
  - `roles` — explicitly assigned `Role` objects only, excludes implicit `@everyone`
  - `highest_position` — minimum explicit-role position, or `1000000` if none
  - `created_at` — creation timestamp
  - `updated_at` — last update timestamp
- **Errors**
  - `Unauthenticated` — missing/invalid `x-user-id` metadata
  - `InvalidArgument` — invalid `organization_id` or `internal_id`
  - `PermissionDenied` — caller not an active member, or missing `org.members.read`
  - `Internal` — unexpected failure, including target lookup failure in this org

### `RemoveMember`
- **Does:** Remove a member and their role assignments from an organization
- **Permission:** `org.members.manage`
- **Input**
  - `organization_id` (string, required) — valid non-nil UUID, trimmed
  - `internal_id` (string, required) — target member UUID, trimmed
- **Output**
  - `Empty` — `google.protobuf.Empty`, no fields
- **Errors**
  - `Unauthenticated` — missing/invalid `x-user-id` metadata
  - `InvalidArgument` — invalid `organization_id` or `internal_id`
  - `PermissionDenied` — caller not active/missing `org.members.manage`, or `target.highest_position >= actor.highest_position`
  - `Internal` — unexpected failure, including target lookup failure in this org
- **Notes:** Cannot remove yourself; removal deletes the membership row and cascades role assignments

### `UpdateMemberStatus`
- **Does:** Set a member's status to `active` or `suspended`
- **Permission:** `org.members.manage`
- **Input**
  - `organization_id` (string, required) — valid non-nil UUID, trimmed
  - `internal_id` (string, required) — target member UUID, trimmed
  - `status` (string, required) — `active` or `suspended`
- **Output**
  - `organization_id` — organization UUID
  - `internal_id` — member user UUID
  - `status` — `active` or `suspended`
  - `joined_at` — join timestamp, may be absent
  - `roles` — explicitly assigned `Role` objects only, excludes implicit `@everyone`
  - `highest_position` — minimum explicit-role position, or `1000000` if none
  - `created_at` — creation timestamp
  - `updated_at` — last update timestamp
- **Errors**
  - `Unauthenticated` — missing/invalid `x-user-id` metadata
  - `InvalidArgument` — invalid UUID, or `status` not `active`/`suspended`
  - `PermissionDenied` — caller not active/missing `org.members.manage`, or `target.highest_position >= actor.highest_position`
  - `Internal` — unexpected failure, including target lookup failure in this org
- **Notes:** Cannot change your own status; suspended members have no effective permissions

### `CreateRole`
- **Does:** Create a custom role in an organization
- **Permission:** `org.roles.manage`
- **Input**
  - `organization_id` (string, required) — valid non-nil UUID, trimmed
  - `name` (string, required) — role name, unique per org case-insensitively
  - `position` (int32, optional) — if present, ≥1 and > caller's `highest_position`; ignored in favor of a server-assigned position
  - `color` (string, optional) — stored as supplied; empty means no color
  - `hoist` (bool, optional) — display-in-separate-group flag; absent = `false`
  - `mentionable` (bool, optional) — mentionable flag; absent = `false`
  - `permissions` (repeated string, optional) — concrete permission codes; `*` is rejected
- **Output**
  - `role_id` — role UUID
  - `organization_id` — organization UUID
  - `name` — role name
  - `position` — server-assigned; lower = higher rank
  - `is_everyone` — `false` for created roles
  - `is_default` — `false` for created roles
  - `color` — stored color, may be empty
  - `hoist` — display-in-separate-group flag
  - `mentionable` — mentionable flag
  - `permissions` — granted permission codes, sorted
  - `created_at` — creation timestamp
  - `updated_at` — last update timestamp
- **Errors**
  - `Unauthenticated` — missing/invalid `x-user-id` metadata
  - `InvalidArgument` — invalid `organization_id`, invalid supplied `position`, or `*` permission
  - `PermissionDenied` — caller not active, or granting a permission the caller does not hold
  - `AlreadyExists` — role name already exists in this org (case-insensitive)
  - `Internal` — unexpected failure, including unknown permission codes and position conflicts
- **Notes:** Granted codes must be a subset of the caller's explicit-role permissions

### `UpdateRole`
- **Does:** Update a role's name, color, flags, and optionally its full permission set
- **Permission:** `org.roles.manage`
- **Input**
  - `organization_id` (string, required) — valid non-nil UUID, trimmed
  - `role_id` (string, required) — target role UUID, trimmed
  - `name` (string, optional) — if present, replaces name; not allowed on `@everyone`
  - `color` (string, optional) — if present, replaces color; present and empty clears it
  - `hoist` (bool, optional) — if present, replaces flag
  - `mentionable` (bool, optional) — if present, replaces flag
  - `permissions` (repeated string, optional) — new permission codes, used only when `replace_permissions` is true
  - `replace_permissions` (bool, required) — true replaces the full permission set with `permissions`
- **Output**
  - `role_id` — role UUID
  - `organization_id` — organization UUID
  - `name` — role name
  - `position` — unchanged by this RPC
  - `is_everyone` — whether this is the `@everyone` role
  - `is_default` — stored default flag
  - `color` — stored color, may be empty
  - `hoist` — display-in-separate-group flag
  - `mentionable` — mentionable flag
  - `permissions` — current permission codes, sorted
  - `created_at` — creation timestamp
  - `updated_at` — last update timestamp
- **Errors**
  - `Unauthenticated` — missing/invalid `x-user-id` metadata
  - `InvalidArgument` — invalid UUIDs, or renaming `@everyone`
  - `PermissionDenied` — caller not an active member, or `role.position <= actor.highest_position`
  - `AlreadyExists` — role name already exists in this org (case-insensitive)
  - `Internal` — unexpected failure, including role not found in this org and unknown permission codes on replace
- **Notes:** `replace_permissions=true` replaces the full set; the domain layer does not recheck the permission subset

### `DeleteRole`
- **Does:** Delete a custom role and its assignments in an organization
- **Permission:** `org.roles.manage`
- **Input**
  - `organization_id` (string, required) — valid non-nil UUID, trimmed
  - `role_id` (string, required) — target role UUID, trimmed
- **Output**
  - `Empty` — `google.protobuf.Empty`, no fields
- **Errors**
  - `Unauthenticated` — missing/invalid `x-user-id` metadata
  - `InvalidArgument` — invalid UUIDs, or target is `@everyone`
  - `PermissionDenied` — caller not active/missing `org.roles.manage`, or `role.position <= actor.highest_position`
  - `Internal` — unexpected failure, including role not found in this org
- **Notes:** Deleting cascades role permissions, member assignments, and invitation roles

### `ListRoles`
- **Does:** List all roles in an organization by ascending `position`
- **Permission:** `org.roles.read`
- **Input**
  - `organization_id` (string, required) — valid non-nil UUID, trimmed
- **Output**
  - `roles[].role_id` — role UUID
  - `roles[].organization_id` — organization UUID
  - `roles[].name` — role name
  - `roles[].position` — lower = higher rank; Owner `0`, `@everyone` `1000000`
  - `roles[].is_everyone` — whether this is the `@everyone` role
  - `roles[].is_default` — stored default flag
  - `roles[].color` — stored color, may be empty
  - `roles[].hoist` — display-in-separate-group flag
  - `roles[].mentionable` — mentionable flag
  - `roles[].permissions` — granted permission codes, sorted; Owner includes `*`
  - `roles[].created_at` — creation timestamp
  - `roles[].updated_at` — last update timestamp
- **Errors**
  - `Unauthenticated` — missing/invalid `x-user-id` metadata
  - `InvalidArgument` — invalid `organization_id`
  - `PermissionDenied` — caller not an active member, or missing `org.roles.read`
  - `Internal` — unexpected failure

### `ReorderRoles`
- **Does:** Rewrite positions `1..N` for every custom role below the caller, in supplied order
- **Permission:** `org.roles.manage`
- **Input**
  - `organization_id` (string, required) — valid non-nil UUID, trimmed
  - `role_ids` (repeated string, required) — top-to-bottom order; the first ID is assigned position `1` (highest rank). Every manageable role ID exactly once, no duplicates; `@everyone` and Owner excluded
- **Output**
  - `roles[].role_id` — role UUID
  - `roles[].organization_id` — organization UUID
  - `roles[].name` — role name
  - `roles[].position` — rewritten position; lower = higher rank
  - `roles[].is_everyone` — whether this is the `@everyone` role
  - `roles[].is_default` — stored default flag
  - `roles[].color` — stored color, may be empty
  - `roles[].hoist` — display-in-separate-group flag
  - `roles[].mentionable` — mentionable flag
  - `roles[].permissions` — granted permission codes, sorted
  - `roles[].created_at` — creation timestamp
  - `roles[].updated_at` — last update timestamp
- **Errors**
  - `Unauthenticated` — missing/invalid `x-user-id` metadata
  - `InvalidArgument` — invalid `organization_id`, duplicate IDs, or IDs not exactly the manageable set
  - `PermissionDenied` — caller not an active member, or missing `org.roles.manage`
  - `Aborted` — manageable-set mismatch or concurrent conflict; retry
  - `Internal` — unexpected failure
- **Notes:** Manageable = `position > actor.highest_position` and `< 1000000`; first supplied ID gets position `1`

### `AssignRoles`
- **Does:** Assign existing org roles to a member (additive, idempotent)
- **Permission:** `org.roles.assign`
- **Input**
  - `organization_id` (string, required) — valid non-nil UUID, trimmed
  - `internal_id` (string, required) — target member UUID, trimmed
  - `role_ids` (repeated string, required) — non-empty role UUIDs, duplicates removed
- **Output**
  - `organization_id` — organization UUID
  - `internal_id` — member user UUID
  - `status` — member status, unchanged by assignment
  - `joined_at` — join timestamp, may be absent
  - `roles` — all explicitly assigned roles after assignment, excludes implicit `@everyone`
  - `highest_position` — minimum explicit-role position, or `1000000` if none
  - `created_at` — creation timestamp
  - `updated_at` — last update timestamp, refreshed by assignment
- **Errors**
  - `Unauthenticated` — missing/invalid `x-user-id` metadata
  - `InvalidArgument` — invalid UUIDs, empty `role_ids`, `@everyone` role, or a role containing `*`
  - `PermissionDenied` — caller not active/missing `org.roles.assign`, target or role at/above caller (`position <= actor.highest_position`), or unheld permission in a role
  - `NotFound` — target member or any role not found in this org
  - `Internal` — unexpected failure
- **Notes:** Already-assigned roles are no-ops; target may have any member status

### `RemoveRoles`
- **Does:** Remove role assignments from a member (unassigned roles are no-ops)
- **Permission:** `org.roles.assign`
- **Input**
  - `organization_id` (string, required) — valid non-nil UUID, trimmed
  - `internal_id` (string, required) — target member UUID, trimmed
  - `role_ids` (repeated string, required) — non-empty role UUIDs, duplicates removed
- **Output**
  - `organization_id` — organization UUID
  - `internal_id` — member user UUID
  - `status` — member status, unchanged by removal
  - `joined_at` — join timestamp, may be absent
  - `roles` — remaining explicitly assigned roles, excludes implicit `@everyone`
  - `highest_position` — minimum explicit-role position, or `1000000` if none
  - `created_at` — creation timestamp
  - `updated_at` — last update timestamp, refreshed by removal
- **Errors**
  - `Unauthenticated` — missing/invalid `x-user-id` metadata
  - `InvalidArgument` — invalid UUIDs, empty `role_ids`, or `@everyone` role
  - `PermissionDenied` — caller not active/missing `org.roles.assign`, or target/role at or above caller (`position <= actor.highest_position`)
  - `NotFound` — target member or any role not found in this org
  - `Internal` — unexpected failure
- **Notes:** Roles must exist in this org and be below the caller, even if not assigned to the target

### `ListPermissions`
- **Does:** List the global permission catalogue, excluding `*`, sorted by code
- **Permission:** `org.roles.read`
- **Input**
  - `organization_id` (string, required) — valid non-nil UUID, trimmed; catalogue itself is global
- **Output**
  - `permissions[].permission_id` — permission UUID
  - `permissions[].code` — permission code
  - `permissions[].description` — permission description
- **Errors**
  - `Unauthenticated` — missing/invalid `x-user-id` metadata
  - `InvalidArgument` — invalid `organization_id`
  - `PermissionDenied` — caller not an active member, or missing `org.roles.read`
  - `Internal` — unexpected failure
- **Notes:** Catalogue includes `log.read` (owned by log; not seeded to `@everyone`; Owner `*` expands to it)

### `GetEffectivePermissions`
- **Does:** Get a user's effective permission codes in an organization
- **Permission:** `Internal`
- **Input**
  - `organization_id` (string, required) — valid non-nil UUID, trimmed
  - `internal_id` (string, optional) — target user UUID; absent defaults to the caller
- **Output**
  - `organization_id` — organization UUID
  - `internal_id` — resolved target user UUID
  - `permissions` — sorted concrete codes; `*` expanded, never returned as `*`
- **Errors**
  - `Unauthenticated` — missing/invalid `x-user-id` metadata
  - `InvalidArgument` — invalid `organization_id` or `internal_id`
  - `Internal` — unexpected failure
- **Notes:** No caller-to-target check: any valid `x-user-id` may query any target; non-active/non-member targets return an empty list

### `CheckPermission`
- **Does:** Check whether a user effectively holds one permission code in an organization
- **Permission:** `Internal`
- **Input**
  - `organization_id` (string, required) — valid non-nil UUID, trimmed
  - `permission` (string, required) — trimmed, ≤128 bytes, dotted code format; `*` rejected
  - `internal_id` (string, optional) — target user UUID; absent/blank defaults to the caller
- **Output**
  - `allowed` — whether the target holds `permission`
  - `permission` — normalized permission code checked
- **Errors**
  - `Unauthenticated` — missing/invalid `x-user-id` metadata
  - `InvalidArgument` — invalid UUIDs, or empty/`*`/malformed/>128-byte `permission`
  - `Internal` — unexpected failure
- **Notes:** No caller-to-target check; well-formed unknown codes return `allowed=false`, not an error

### `CheckPermissions`
- **Does:** Check a set of permission codes, reporting each result and all missing codes
- **Permission:** `Internal`
- **Input**
  - `organization_id` (string, required) — valid non-nil UUID, trimmed
  - `permissions` (repeated string, required) — non-empty trimmed dotted codes, duplicates removed; `*` rejected
  - `internal_id` (string, optional) — target user UUID; absent defaults to the caller
- **Output**
  - `allowed` — true only when every requested code is held
  - `missing_permissions` — sorted codes not held
  - `results` — per-code boolean results for the normalized requested codes
- **Errors**
  - `Unauthenticated` — missing/invalid `x-user-id` metadata
  - `InvalidArgument` — invalid UUIDs, empty list, or any empty/`*`/malformed/>128-byte code
  - `Internal` — unexpected failure
- **Notes:** No caller-to-target check; well-formed unknown codes count as missing, not errors

### `CreateInvitation`
- **Does:** Create a pending invitation by email, optionally with preset roles
- **Permission:** `org.invitations.manage`
- **Input**
  - `organization_id` (string, required) — valid non-nil UUID, trimmed
  - `email` (string, required) — transient; trimmed/lowercase, ≤320 bytes, one `@` with non-empty parts, no whitespace; only its HMAC is stored
  - `role_ids` (repeated string, optional) — org role UUIDs to grant on accept; may be empty
  - `expires_in_hours` (int32, optional) — `0` = 168 hours (7 days); otherwise 1-720
- **Output**
  - `invitation.invitation_id` — invitation UUID
  - `invitation.organization_id` — organization UUID
  - `invitation.invited_internal_id` — resolved user UUID, empty when the email has no account yet
  - `invitation.roles` — preset `Role` objects
  - `invitation.status` — `pending` on creation
  - `invitation.invited_by` — inviting user UUID
  - `invitation.expires_at` — expiry timestamp
  - `invitation.created_at` — creation timestamp
  - `invitation.accepted_at` — absent until accepted
  - `token` — plaintext invitation token, returned exactly once
- **Errors**
  - `Unauthenticated` — missing/invalid `x-user-id` metadata
  - `InvalidArgument` — invalid UUIDs/email/expiry, `@everyone` role, or a role containing `*`
  - `PermissionDenied` — caller not active/missing `org.invitations.manage`, role at/above caller, or unheld permission in a role
  - `NotFound` — any `role_ids` not found in this org
  - `AlreadyExists` — invited user is already a member, or a pending invitation already exists for this email in this org
  - `Unavailable` — identity-link email lookup unavailable
  - `Aborted` — concurrent/unique conflict; retry
  - `Internal` — unexpected failure, including other identity-link lookup failures
- **Notes:** The service does not send email; deliver `token` out of band. Expired pending invitations for the same org+email are lazily expired first

### `AcceptInvitation`
- **Does:** Accept a pending invitation, creating an active membership with its preset roles
- **Permission:** `Internal`
- **Input**
  - `token` (string, required) — plaintext token from `CreateInvitation`; trimmed, must decode to 32 bytes
  - `email` (string, optional) — required only when the invitation has no `invited_internal_id`; then it must hash-match the invitation and resolve to the caller in identity-link
- **Output**
  - `organization_id` — organization UUID
  - `internal_id` — accepting user UUID
  - `status` — `active`
  - `joined_at` — join timestamp
  - `roles` — explicitly assigned roles from the invitation, excludes implicit `@everyone`
  - `highest_position` — minimum explicit-role position, or `1000000` if none
  - `created_at` — creation timestamp
  - `updated_at` — last update timestamp
- **Errors**
  - `Unauthenticated` — missing/invalid `x-user-id` metadata
  - `InvalidArgument` — malformed `token`, or missing/invalid `email` when required
  - `NotFound` — invitation token not found
  - `FailedPrecondition` — invitation not pending, expired, or (unresolved path) email not registered in identity-link
  - `PermissionDenied` — invitation belongs to another user, email hash mismatch, or email resolves to another user
  - `AlreadyExists` — caller is already a member of the organization
  - `Unavailable` — identity-link email lookup unavailable (unresolved path only)
  - `Internal` — unexpected failure, including other identity-link lookup failures
- **Notes:** When `invited_internal_id` is set, `email` is ignored and the caller must match it

### `ListInvitations`
- **Does:** List invitations in an organization, optionally filtered by effective status
- **Permission:** `org.invitations.read`
- **Input**
  - `organization_id` (string, required) — valid non-nil UUID, trimmed
  - `status_filter` (string, optional) — `pending`, `accepted`, `revoked`, or `expired`
- **Output**
  - `invitations[].invitation_id` — invitation UUID
  - `invitations[].organization_id` — organization UUID
  - `invitations[].invited_internal_id` — resolved user UUID, empty when unresolved
  - `invitations[].roles` — preset `Role` objects
  - `invitations[].status` — effective status; past-expiry pending invitations read as `expired`
  - `invitations[].invited_by` — inviting user UUID
  - `invitations[].expires_at` — expiry timestamp
  - `invitations[].created_at` — creation timestamp
  - `invitations[].accepted_at` — acceptance timestamp, may be absent
- **Errors**
  - `Unauthenticated` — missing/invalid `x-user-id` metadata
  - `InvalidArgument` — invalid `organization_id` or `status_filter`
  - `PermissionDenied` — caller not an active member, or missing `org.invitations.read`
  - `Internal` — unexpected failure
- **Notes:** Ordered by `created_at` descending; no email, email hash, or token is ever returned

### `RevokeInvitation`
- **Does:** Revoke a pending invitation in an organization
- **Permission:** `org.invitations.manage`
- **Input**
  - `organization_id` (string, required) — valid non-nil UUID, trimmed
  - `invitation_id` (string, required) — target invitation UUID, trimmed
- **Output**
  - `Empty` — `google.protobuf.Empty`, no fields
- **Errors**
  - `Unauthenticated` — missing/invalid `x-user-id` metadata
  - `InvalidArgument` — invalid `organization_id` or `invitation_id`
  - `PermissionDenied` — caller not an active member, or missing `org.invitations.manage`
  - `NotFound` — invitation not found in this org
  - `FailedPrecondition` — invitation is no longer pending
  - `Internal` — unexpected failure

## Security
- Tenant rows and queries are scoped by `organization_id`; authorized RPCs check the caller's active membership in that organization
- `GetEffectivePermissions`, `CheckPermission`, and `CheckPermissions` perform no caller membership or permission authorization; any valid `x-user-id` may query any target
- Assign/remove-roles, role write, and invitation-role paths require targets strictly below the caller (`position` numerically greater than `actor.highest_position`)
- Create-role, assign-roles, and create-invitation paths reject granting concrete permissions the caller does not hold, and reject `*` everywhere it is an input
- Invitation emails are stored only as HMAC-SHA256 hashes (`INVITATION_HMAC_SECRET`, ≥32 bytes) and tokens only as SHA-256 digests; plaintext tokens are returned exactly once
- Only opaque `internal_id` user identifiers are stored; no plaintext email, name, or avatar is stored or returned
- `x-user-id` is not authenticated by this service and no TLS/mTLS is used, including to identity-link and log; trust only backend callers on a private network
- Audit appends to log are best-effort and never fail a completed action; failures are only logged

## Dependencies
| Service / Library | Why |
|-------------------|-----|
| identity-link | `FindByEmail` resolution for invitation create/accept only |
| log | `AppendLog` audit entries after successful in-org mutations |
| PostgreSQL | Stores organizations, members, roles, permissions, and invitations |
| `google.golang.org/grpc` | Serves `membership.v1.MembershipService` |
| `github.com/jackc/pgx/v5` | PostgreSQL pool/driver |
| `github.com/google/uuid` | UUID parsing and ID generation |
| `google.golang.org/protobuf` | Proto runtime and well-known types (`Timestamp`, `Empty`) |
| `github.com/testcontainers/testcontainers-go/modules/postgres` | Postgres integration tests only |
