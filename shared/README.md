# shared

Code reused by two or more services. Never deployed on its own.

| Folder | Holds |
|---|---|
| `ai/` | AI interfaces, implementations, canary routing, evaluators, registry |
| `events/` | Event and message schemas for the message bus |
| `contracts/` | API definitions between services |
| `libs/` | Common functions (utilities) |

Rules: no business logic here; anything used by only one service stays in that service.
