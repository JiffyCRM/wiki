# API Documentation Rules (Mandatory)

Agents and humans must follow these rules when writing or updating any `..wiki/micro-services/{service-name}.md`.

1. Use the exact template structure. Do not add or remove top-level sections.
2. Everything must be written as bullet lists or very short labeled lines.
3. Never write paragraphs longer than 2 sentences.
4. Responsibilities + Key Behaviors combined must stay under 8 bullets.
5. Every RPC/endpoint must contain these fields in this exact order:
  - Does
  - Permission (or Internal if not user-facing)
  - Input
  - Output
  - Errors
  - Notes (optional, max 1 line)
6. Keep every description extremely short.
7. Do not document internal implementation details unless they affect callers.
8. Security section only lists real decisions.
9. Dependencies must be a markdown table with two columns: name and why.
10. If something is not implemented, write Not implemented.
11. When updating an existing file, preserve the structure and only change the relevant parts.

## Documentation Standard

- Prefer lists over prose
- Keep every section short and scannable
- Agents must follow the rules strictly — no extra sections, no long paragraphs

Refer to the following template:

```md
# {Service Name}

> One-sentence summary of what this service owns.

## Responsibilities
- ...
- ...

## Key Behaviors
- ...
- ...

## API

### `{RPC Name}`
- **Does:** ...
- **Permission:** `code` or `Internal`
- **Input**
  - `field` (type, required) — meaning
- **Output**
  - `field` — meaning
- **Errors**
  - `Code` — when
- **Notes:** optional one-liner

## Security
- ...

## Dependencies
| Service / Library | Why |
|-------------------|-----|
| ...               | ... |

## Changelog
See `changelog.md`
```
