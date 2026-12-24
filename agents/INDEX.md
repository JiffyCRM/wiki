# Wiki Index

Start here. Follow the paths below.

## Agents

- [`AGENTS.md`](agents/AGENTS.md) — Rules every agent must follow
- [`WIKI_RULES.md`](agents/WIKI_RULES.md) — Strict rules for writing and updating documentation

## Microservices

One file per service. Contains responsibilities, behavior, API, security, and dependencies.

- [`entity.md`](micro-services/entity.md) — Entity and field definitions (DDL)
- [`identity-link.md`](micro-services/identity-link.md) — External identity → internal user ID mapping
- [`log.md`](micro-services/log.md) — Append-only per-organization audit log of in-org backend actions
- [`membership.md`](micro-services/membership.md) — Organizations, roles, permissions, invitations
- [`record.md`](micro-services/record.md) — Actual CRM record data (DML)
- [`agent.md`](micro-services/agent.md) — Read-only AI agent gateway with MCP tool discovery
- [`ui.md`](micro-services/ui.md) — Frontend and authentication
- [`user.md`](micro-services/user.md) — User profiles
- [`orchestra.md`](micro-services/orchestra.md) — Single backend entry point for browser traffic (read-only pass-throughs in v1)

## Overview

- [`ALL_MICRO_SERVICES.md`](ALL_MICRO_SERVICES.md) — Full service catalog and high-level architecture
