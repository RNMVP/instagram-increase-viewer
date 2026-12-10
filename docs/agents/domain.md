# Domain Docs

How the engineering skills should consume this workspace's domain documentation when exploring the codebase.

This workspace is **multi-context**. The layout is defined in `instagram-increase-viewer-api/AGENTS.md` ("Arquitetura por bounded context"); this file only tells the skills where to read.

## Before exploring, read these

- **`GLOSSARY-MAP.md`** at the workspace root (`instagram-invrease-viewer/`): it lists the bounded contexts and their subdomain, and points at one `GLOSSARY.md` per context in `instagram-increase-viewer-api/src/<bc>/`. Read each one relevant to the topic.
- **`docs/adr/`** at the workspace root: system-wide decisions.
- **`instagram-increase-viewer-api/src/<bc>/docs/adr/`**: context-scoped decisions, including the architecture chosen for that context. Read the ones that touch the area you're about to work in.

If any of these files don't exist, **proceed silently**. Don't flag their absence; don't suggest creating them upfront. The `/domain-modeling` skill (reached via `/grill-with-docs` and `/improve-codebase-architecture`) creates them lazily when terms or decisions actually get resolved.

## File structure

```
instagram-invrease-viewer/                 ← workspace root (skills live here)
├── GLOSSARY-MAP.md
├── docs/adr/                              ← system-wide decisions
├── instagram-increase-viewer-api/
│   └── src/
│       ├── <bc>/
│       │   ├── GLOSSARY.md
│       │   ├── <bc>.module.ts
│       │   └── docs/adr/                  ← context-specific decisions
│       └── shared/
└── instagram-increase-viewer-client/      ← no bounded context of its own
```

`GLOSSARY.md` is glossary only, no implementation detail.

## Use the glossary's vocabulary

When your output names a domain concept (in an issue title, a refactor proposal, a hypothesis, a test name), use the term as defined in `GLOSSARY.md`. Don't drift to synonyms the glossary explicitly avoids.

If the concept you need isn't in the glossary yet, that's a signal: either you're inventing language the project doesn't use (reconsider) or there's a real gap (note it for `/domain-modeling`).

## Flag ADR conflicts

If your output contradicts an existing ADR, surface it explicitly rather than silently overriding:

> _Contradicts ADR-0007 (event-sourced orders), but worth reopening because…_
