# Bibliosoph Architecture

State-of-now documentation, written from the source rather than from plans. If a document here disagrees with the code, the document is wrong — fix it.

| Document | Covers |
|---|---|
| [architecture-bibliosoph](architecture-bibliosoph) | Module shape, boot, Blacksmith integration, toolbar, settings, typed pages, sockets |
| [architecture-injuries](architecture-injuries) | Injury schema, triggers, application, ticks, expiry, unwind, treatment rolls |
| [architecture-outcomes](architecture-outcomes) | Criticals and fumbles — one schema, two kinds |
| [architecture-inspiration](architecture-inspiration) | Inspiration cards as real inventory items |
| [architecture-toasts](architecture-toasts) | Channels, roll toasts, social toasts, the socket relay |
| [architecture-encounters](architecture-encounters) | Quick Encounter: cache, habitats, detection levels, deployment |
| [architecture-messages](architecture-messages) | Journal-backed conversations and the Messages window |

## Live contracts

These are not architecture notes — they are the authoring contracts that the generator, validator, and page sheets all read from. Keep them current.

- [spec-injury-schema](spec-injury-schema)
- [spec-outcome-schema](spec-outcome-schema)
- [spec-inspiration-schema](spec-inspiration-schema)

## Elsewhere

- Suite ownership rules: [architecture-ownership](https://github.com/Drowbe/coffee-pub-blacksmith/wiki/architecture-ownership)
- dnd5e condition gotchas: [guide-dnd5e-conditions](https://github.com/Drowbe/coffee-pub-blacksmith/wiki/guide-dnd5e-conditions)
- Blacksmith API reference: https://github.com/Drowbe/coffee-pub-blacksmith/wiki
