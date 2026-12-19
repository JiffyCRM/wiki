## Where to start

1. Always begin by reading `INDEX.md`
2. Follow the paths it gives you
3. Do not read any service code until you have read the relevant wiki pages

## General rules

- `overview` is only orchestration. It must not contain business logic.
- `wiki` is only documentation. It must not contain business logic.
- Never assume missing information. If something is unclear, stop and ask.
- Always document what you build. Update the relevant wiki page in the same change.
- Self-document code: every method must have a short comment describing what it does, its inputs, and its outputs.
- Prefer simple solutions. If a solution feels complicated or like a workaround, it is probably wrong.
- Be critical. If you believe a design decision is bad, stop, explain why, and propose alternatives.
- Do not invent architecture, services, or behaviors that are not documented in the wiki.
- Never weaken security or privacy guarantees (especially sensitive field stripping and identity isolation).
- When touching permissions or multi-tenancy, explicitly verify organization isolation.
- Never make a security decision without explicit approval
- only update the documentations AFTER you've written the code, do not assume documentation
