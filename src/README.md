# Source Code

This directory contains Luau source mapped into Roblox Studio by `default.project.json`.

## Structure

- `server/`: server-only scripts and services. The server owns gameplay outcomes.
- `client/`: local input, camera, UI, and presentation.
- `shared/`: shared modules and non-secret configuration.

## Rules

1. Do not put authoritative inventory, damage, crafting, building, trading, or save logic on the client.
2. Validate every client request on the server.
3. Keep modules focused and named consistently.
4. Avoid giant scripts; separate responsibilities when a system grows.
5. Do not add empty placeholder modules just to make the folder look complete.
6. Document any required RemoteEvent/RemoteFunction and its payload contract.
7. Test in Studio with multiple clients before calling multiplayer features complete.

## Suggested naming

- Server entry points: `*.server.lua`
- Client entry points: `*.client.lua`
- Reusable modules: `PascalCase.lua`

These conventions are guidelines for source organization. Confirm the exact Rojo mapping and file extensions with the installed Rojo version before the first sync.
