# agent

> Read-only AI agent gateway with MCP tool discovery, permission enforcement, and sensitive-field stripping.

## Responsibilities
- Proxy read operations to entity, record, and membership services
- Enforce membership permissions before every proxied call
- Strip sensitive field values (double strip: record service + agent defense-in-depth)
- Expose MCP `Describe` for BYOK LLM tool discovery with permission-filtered tools
- Forward caller identity (`x-user-id`) to all downstream services

## Agentic AI (read-only chat)
- The UI `/api/agent/chat` endpoint answers CRM questions using any OpenAI-compatible `/v1/chat/completions` LLM (NVIDIA NIM by default) plus read-only agent gRPC tools.
- Key entry (current): the AI Agent panel has an "API key" placeholder where the user enters an OpenAI-compatible key (e.g. `sk-...` or `nvapi-...`), optional base URL, and optional model. Values are saved in browser `localStorage` (`jiffycrm.llm.apiKey` / `jiffycrm.llm.baseUrl` / `jiffycrm.llm.model`) and sent per chat request in `x-llm-api-key` / `x-llm-base-url` / `x-llm-model` headers. No client-side encryption yet.
- Runtime fallback: `NVIDIA_API_KEY` or `OPENAI_API_KEY` (or `LLM_API_KEY`) may also be provided via the UI process/CLI secret configuration at startup (not a local `.env` workflow), along with optional `NVIDIA_BASE_URL` / `OPENAI_BASE_URL` / `LLM_BASE_URL` (default `https://integrate.api.nvidia.com/v1`) and `NVIDIA_MODEL` / `OPENAI_MODEL` / `LLM_MODEL` (default `nvidia/nemotron-3.5-lightning-30b-a3b`). LLM requests time out after 60s.
- The LLM may only call read-only tools (`list_members`, `list_entities/get_entity`, `list_fields/get_field`, `list_records/get_record`, `list_filterable_fields`, `list_sortable_fields`); `ListMyOrganizations` is not exposed to the LLM. `list_members` calls the membership service's `ListMembers` (requires `org.members.read`) and returns total member count and counts by status. No create/update/delete/send tools are exposed.
- Scope: answers only JiffyCRM read-only data questions (and brief greetings/small talk). It refuses out-of-scope requests (math, general knowledge, trivia, coding, opinions, etc.) with a fixed refusal message.
- Answers never include UUIDs or opaque IDs (names/labels only), and reasoning/thinking blocks are never emitted or streamed: the LLM is called non-streaming, `reasoning_content` is ignored, and `<think>`/UUIDs are stripped before the single final SSE event.
- The agent service enforces permission checks and strips sensitive field values; the chat returns permission/service errors as user-safe messages.
- If a chat request fails (including `503` when no LLM key is configured), the chat box shows the assistant reply: "I can't answer this, but I can answer any question about read-only data." instead of a raw HTTP error.

## Key Behaviors
- Every organization-scoped RPC checks membership permission before proxying
- `ListRecords` / `GetRecord` call record service with `strip_sensitive=true` then strip again locally
- Sensitive fields excluded from filter/sort metadata and rejected in queries
- Sensitivity cache scoped by organization + entity; failures fail closed
- MCP `Describe` returns only tools the caller has effective permissions for
- `ListMyOrganizations` is an internal org-resolution RPC (authenticated caller, no org permission); not advertised by MCP `Describe`
- Caller metadata (`x-user-id`) forwarded to all downstream gRPC calls

## API

### `Health`
- **Does:** Health check (no auth required)
- **Permission:** `Internal`
- **Input**
  - (empty)
- **Output**
  - `status` — "healthy"
  - `version` — service version
- **Errors**
  - None

### `ListEntities`
- **Does:** List entity definitions for an organization
- **Permission:** `entity.definition.read`
- **Input**
  - `organization_id` (string, required) — valid UUID
- **Output**
  - `entities[]` — array of entity definitions with id, name, display_name, description, is_default, timestamps
- **Errors**
  - `Unauthenticated` — missing/invalid `x-user-id`
  - `InvalidArgument` — invalid `organization_id`
  - `PermissionDenied` — missing `entity.definition.read`
  - `Internal` — downstream error

### `GetEntity`
- **Does:** Get one entity definition by ID
- **Permission:** `entity.definition.read`
- **Input**
  - `organization_id` (string, required) — valid UUID
  - `id` (string, required) — entity UUID
- **Output**
  - `entity` — single entity definition
- **Errors**
  - `Unauthenticated` — missing/invalid `x-user-id`
  - `InvalidArgument` — invalid `organization_id` or `id`
  - `PermissionDenied` — missing `entity.definition.read`
  - `NotFound` — entity not found
  - `Internal` — downstream error

### `ListFields`
- **Does:** List field definitions for an entity
- **Permission:** `entity.field.read`
- **Input**
  - `organization_id` (string, required) — valid UUID
  - `entity_id` (string, required) — entity UUID
- **Output**
  - `fields[]` — array of field definitions with name, type, sensitivity flags, enum options, reference entity
- **Errors**
  - `Unauthenticated` — missing/invalid `x-user-id`
  - `InvalidArgument` — invalid UUIDs
  - `PermissionDenied` — missing `entity.field.read`
  - `Internal` — downstream error

### `GetField`
- **Does:** Get one field definition by ID
- **Permission:** `entity.field.read`
- **Input**
  - `organization_id` (string, required) — valid UUID
  - `id` (string, required) — field UUID
- **Output**
  - `field` — single field definition
- **Errors**
  - `Unauthenticated` — missing/invalid `x-user-id`
  - `InvalidArgument` — invalid UUIDs
  - `PermissionDenied` — missing `entity.field.read`
  - `NotFound` — field not found
  - `Internal` — downstream error

### `ListRecords`
- **Does:** List CRM records with filters, sorting, pagination; sensitive values stripped
- **Permission:** `record.read`
- **Input**
  - `organization_id` (string, required) — valid UUID
  - `entity_definition_id` (string, required) — entity UUID
  - `entity_name` (string, optional) — entity slug (resolved to ID)
  - `filters[]` (array, optional) — field, operator, value
  - `sort[]` (array, optional) — field, direction
  - `limit` (int, required) — max records
  - `offset` (int, required) — pagination offset
- **Output**
  - `records[]` — array of records with id, entity_definition_id, data (sensitive stripped), owner, creator, timestamps
  - `total_count` — total matching records
- **Errors**
  - `Unauthenticated` — missing/invalid `x-user-id`
  - `InvalidArgument` — invalid UUIDs
  - `PermissionDenied` — missing `record.read` or filter/sort targets sensitive field
  - `Internal` — downstream error

### `GetRecord`
- **Does:** Get single CRM record by ID; sensitive values stripped
- **Permission:** `record.read`
- **Input**
  - `organization_id` (string, required) — valid UUID
  - `record_id` (string, required) — record UUID
- **Output**
  - `record` — single record with data (sensitive stripped)
- **Errors**
  - `Unauthenticated` — missing/invalid `x-user-id`
  - `InvalidArgument` — invalid UUIDs
  - `PermissionDenied` — missing `record.read`
  - `NotFound` — record not found
  - `Internal` — downstream error

### `ListFilterableFields`
- **Does:** List non-sensitive fields and operators available for filtering
- **Permission:** `record.read`
- **Input**
  - `organization_id` (string, required) — valid UUID
  - `entity_definition_id` (string, required) — entity UUID
  - `entity_name` (string, optional) — entity slug
- **Output**
  - `fields[]` — non-sensitive filterable fields with operators, enum options
- **Errors**
  - `Unauthenticated` — missing/invalid `x-user-id`
  - `InvalidArgument` — invalid UUIDs
  - `PermissionDenied` — missing `record.read`
  - `Internal` — downstream error

### `ListSortableFields`
- **Does:** List non-sensitive fields available for sorting
- **Permission:** `record.read`
- **Input**
  - `organization_id` (string, required) — valid UUID
  - `entity_definition_id` (string, required) — entity UUID
  - `entity_name` (string, optional) — entity slug
- **Output**
  - `fields[]` — sortable fields with types
- **Errors**
  - `Unauthenticated` — missing/invalid `x-user-id`
  - `InvalidArgument` — invalid UUIDs
  - `PermissionDenied` — missing `record.read`
  - `Internal` — downstream error

### `ListMyOrganizations`
- **Does:** List organizations the authenticated caller belongs to
- **Permission:** `Internal` (authenticated caller only)
- **Input**
  - (empty)
- **Output**
  - `organizations[]` — array of organizations with id, name, slug, status, timestamps
- **Errors**
  - `Unauthenticated` — missing/invalid `x-user-id`
  - `Internal` — downstream error

### `GetMember`
- **Does:** Get member and roles in an organization
- **Permission:** `org.members.read`
- **Input**
  - `organization_id` (string, required) — valid UUID
  - `internal_id` (string, required) — target user UUID
- **Output**
  - `member` — member with roles, status, joined_at, highest_position
- **Errors**
  - `Unauthenticated` — missing/invalid `x-user-id`
  - `InvalidArgument` — invalid UUIDs
  - `PermissionDenied` — missing `org.members.read`
  - `NotFound` — member not found
  - `Internal` — downstream error

### `GetEffectivePermissions`
- **Does:** Get effective permissions for caller or specified user
- **Permission:** `org.members.read`
- **Input**
  - `organization_id` (string, required) — valid UUID
  - `internal_id` (string, optional) — target user UUID (defaults to caller)
- **Output**
  - `permissions` — effective permissions array
- **Errors**
  - `Unauthenticated` — missing/invalid `x-user-id`
  - `InvalidArgument` — invalid UUIDs
  - `PermissionDenied` — missing `org.members.read`
  - `Internal` — downstream error

### `Describe` (MCP)
- **Does:** Discover available tools for BYOK LLM with permission filtering
- **Permission:** `Internal` (authenticated caller)
- **Input**
  - `organization_id` (string, required) — valid UUID
  - `user_id` (string, optional) — must match caller if provided
- **Output**
  - `tools[]` — array of permitted tools with name, description, JSON schema, permission code
  - `server_version` — service version
  - `generated_at` — Unix milliseconds
- **Errors**
  - `Unauthenticated` — missing/invalid `x-user-id`
  - `InvalidArgument` — invalid `organization_id`
  - `PermissionDenied` — `user_id` mismatch
  - `Internal` — permission lookup failed

## Security
- All organization-scoped RPCs require `x-user-id` metadata and `organization_id` in request
- `ListMyOrganizations` requires `x-user-id` only (no org permission)
- Sensitive field values stripped twice: record service `strip_sensitive=true` + agent local strip
- Filter/sort targeting sensitive fields rejected with `PermissionDenied`
- Sensitive fields excluded from filterable/sortable metadata
- Sensitivity cache keyed by organization + entity; failures fail closed
- Caller identity (`x-user-id`) forwarded to all downstream gRPC calls
- MCP `Describe` requires `user_id` match caller if provided
- No write tools exposed via MCP; read-only tools only

## Dependencies
| Service / Library | Why |
|-------------------|-----|
| entity | Entity/field definitions, sensitivity flags |
| record | CRM record data, filterable/sortable metadata |
| membership | Permission checks, org/member/permission queries |
| mcp-proto | Shared MCP contract for tool discovery |