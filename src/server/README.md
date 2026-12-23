# Server Scripts

Server code lives here and is authoritative for gameplay outcomes.

## Responsibilities

- Player profile loading, validation, saving, and migration.
- Inventory and item transactions.
- Resource node state and gathering rewards.
- Crafting requirements and outputs.
- Building placement, ownership, and permissions.
- Combat damage and creature decisions.
- Clan/trade transactions when those phases are reached.

## Security checklist

- Treat all client input as untrusted.
- Validate player state, IDs, types, ranges, ownership, costs, and cooldowns.
- Rate-limit remote requests.
- Do not trust client-calculated damage, rewards, item quantities, or transforms.
- Avoid yielding halfway through a transaction in a way that permits duplication.
- Fail safely if player data did not load.

Keep server services independent where practical. Do not implement every future service at once; follow the roadmap.
