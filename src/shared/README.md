# Shared Modules

Shared modules are available to both server and client through ReplicatedStorage.

Suitable contents:
- Item and recipe identifiers.
- Shared type definitions and constants.
- Pure utility functions that do not grant authority.
- UI labels or safe presentation configuration.

Do not place secrets, private server data, anti-exploit decisions, or authoritative economy rules here. Replicated code can be inspected by clients.

Keep shared modules deterministic and lightweight. Server code must still validate all gameplay requests independently.
