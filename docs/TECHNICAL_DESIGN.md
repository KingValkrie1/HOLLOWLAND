# HOLLOWLAND — Technical Design

**Status:** Initial architecture proposal  
**Engine:** Roblox  
**Language:** Luau  
**Project mapping:** Rojo configuration in `default.project.json`

## 1. Technical Principles

- Server-authoritative for inventory, resources, crafting, building, combat, trading, and persistence.
- Client handles presentation and input; it may request actions but cannot decide outcomes.
- Small modules with clear responsibilities.
- Validate every RemoteEvent/RemoteFunction request.
- Prefer simple systems that can be profiled and tested.
- Never claim a system is secure or bug-free without tests.

## 2. Proposed Runtime Layout

```text
ReplicatedStorage/
  Shared/                 # Shared definitions and safe configuration
  Remotes/                # RemoteEvent/RemoteFunction instances

ServerScriptService/
  Server/
    Bootstrap.server.lua
    Services/
      PlayerDataService.lua
      InventoryService.lua
      ResourceService.lua
      CraftingService.lua
      BuildingService.lua
      CombatService.lua
      CreatureService.lua

StarterPlayer/
  StarterPlayerScripts/
    Client/
      Bootstrap.client.lua
      Controllers/
        InputController.lua
        HUDController.lua
        InteractionController.lua
        CameraController.lua
```

This is a target layout, not a claim that these modules already exist. Create systems only when their phase is reached.

## 3. Responsibilities

### Server
- Owns authoritative player state and world state.
- Validates interaction range, cooldowns, ownership, costs, and permissions.
- Calculates damage, resource rewards, crafting results, and placement validity.
- Performs persistence and handles data versioning.
- Rate-limits remote requests and rejects malformed payloads.

### Client
- Reads input and presents UI, camera, animation, and local effects.
- Shows previews, but the server makes final placement decisions.
- Sends intent requests with minimal arguments.
- Displays server-confirmed results.
- Does not store secrets or authoritative currency/item counts.

### Shared
- Shared item identifiers, type definitions, constants, and pure utility modules.
- No private keys, data-store credentials, or trust decisions.
- Shared code is not automatically trusted just because it is replicated.

## 4. Networking Contract

Use remotes with explicit request/response intent. Example conceptual contracts:

| Request | Client sends | Server validates |
|---|---|---|
| GatherResource | node reference / ID | node exists, range, tool, cooldown, remaining resources |
| CraftItem | recipe ID, quantity | recipe exists, station, ingredients, capacity |
| PlaceBuilding | build ID, transform | ownership, cost, bounds, collisions, placement rules |
| Attack | target reference, attack type | weapon, range, cooldown, state, line of sight as appropriate |
| TradeOffer | trade session ID, offer | session membership, item ownership, quantities, confirmation |

Never accept client-supplied final damage, item count, reward amount, ownership, or arbitrary instance paths as truth. Validate types, lengths, ranges, and request frequency. Use server-side IDs where practical.

## 5. Data Model Proposal

Keep persisted data compact and versioned. Example conceptual shape:

```lua
{
    schemaVersion = 1,
    progression = {
        level = 1,
        experience = 0,
        unlockedBlueprints = {},
    },
    inventory = {
        -- itemId -> quantity or serialized slot data
    },
    equipment = {},
    world = {
        -- owned structures and placement data, if persistence scope allows
    },
    settings = {
        -- non-sensitive player preferences
    }
}
```

This is a design sketch, not a final schema. Decide inventory slot representation and structure persistence before implementation. Validate loaded data and migrate older schema versions deliberately.

## 6. Persistence Safety

- Use DataStoreService from server scripts only.
- Use UpdateAsync for conflict-aware updates where appropriate.
- Add retry/backoff with bounded attempts; avoid request spam.
- Throttle saves and batch related changes.
- Save on important milestones and player departure, but do not rely only on PlayerRemoving.
- Handle BindToClose within Roblox shutdown constraints.
- If loading fails, do not initialize and save a blank profile over existing data.
- Consider a session-lock strategy to reduce simultaneous writes from multiple servers.
- Test in a separate test experience/data-store namespace before live use.
- Log failures without exposing private player data.

## 7. Exploit Resistance

Assume every client request can be forged, replayed, delayed, or spammed.
- Check player state and permissions on every action.
- Validate instance ancestry and expected class/type.
- Enforce server-side cooldowns and distance checks.
- Clamp numeric inputs and reject NaN/infinite values.
- Rate-limit requests per player and action.
- Make transactions atomic where possible: verify all costs before applying any result.
- Prevent duplicate rewards from repeated requests.
- Keep server logs for important economy and trade events.
- Do not rely on client-side anti-cheat as the primary defense.

## 8. Performance

- Avoid per-frame server loops for systems that can be event-driven or ticked at a controlled rate.
- Bound active creature AI and pathfinding frequency.
- Use streaming and sensible world partitioning for larger maps.
- Keep replicated state minimal.
- Pool or reuse transient effects when useful.
- Limit physics-heavy assemblies and excessive unanchored parts.
- Use distance-based update rates for distant AI/effects.
- Profile server memory, script activity, network traffic, and client frame rate.
- Test low-end Android devices throughout development.

## 9. Testing Strategy

- Unit-style tests for pure inventory, recipe, and validation functions.
- Studio server/client tests for remotes and replication.
- Multi-client tests for trading, building permissions, and combat.
- Persistence tests for load failure, save retry, disconnect, and schema migration.
- Abuse tests: spam, invalid IDs, negative quantities, oversized values, distant interactions, duplicate requests.
- Device tests on actual mobile hardware and PC.

## 10. Development Workflow

1. Make one small change.
2. Run Luau/static checks available in the workflow.
3. Open the project in Roblox Studio.
4. Test in Play mode and, when relevant, Start Server with multiple clients.
5. Check Output for errors and warnings.
6. Commit the tested change with a focused message.
7. Record known limitations.

Do not add placeholder functions that silently pretend to succeed. If a feature is not implemented, return a clear failure or leave it out.
