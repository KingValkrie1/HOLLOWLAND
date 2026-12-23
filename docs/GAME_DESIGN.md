# HOLLOWLAND — Game Design Document

**Status:** Pre-production design baseline  
**Platform:** Roblox, mobile + PC  
**Genre:** Open-world multiplayer PvPvE survival  
**Design rule:** Build a small, complete, fun survival loop before expanding the world.

## 1. High Concept

HOLLOWLAND is a persistent-feeling open-world survival game where players explore a dangerous wilderness, gather materials, craft equipment, construct shelters, face hostile creatures, and decide whether other survivors are allies or threats.

The world should feel hostile but not unfair. Players should be able to make progress alone, while cooperation makes dangerous expeditions and large projects safer and faster.

### Core pillars
1. **Explore with a purpose:** locations contain resources, secrets, threats, and reasons to return.
2. **Build something worth protecting:** shelters grow from temporary camps into useful bases.
3. **PvPvE creates stories:** monsters pressure players into decisions; other players add uncertainty.
4. **Progress survives setbacks:** long-term unlocks and character development are not casually erased.
5. **Mobile is a first-class platform:** touch controls, readable UI, and performance are designed from day one.

## 2. Target Experience

A new player should understand the first objective quickly: find basic resources, make a tool, and establish a safe place. Over time, they learn the map, discover better materials, prepare for dangerous zones, and choose a social identity: solo scavenger, builder, hunter, trader, or clan member.

The game should support short mobile sessions as well as longer PC sessions. Important actions should be save-safe and not require a player to remain online for hours.

## 3. Core Gameplay Loop

**Moment-to-moment loop**
1. Observe surroundings and choose a destination.
2. Gather, hunt, loot, or investigate.
3. Manage health, stamina, equipment durability, and inventory space.
4. Avoid, fight, or escape environmental and creature threats.
5. Return to a shelter or safe location.
6. Store resources, craft upgrades, and improve the base.
7. Prepare for a more dangerous expedition.

**Long-term loop**
- Unlock crafting recipes/blueprints.
- Improve equipment and base capabilities.
- Explore new biomes and points of interest.
- Defeat stronger creatures and world encounters.
- Form or join a clan, trade, and build shared infrastructure.
- Take calculated PvP risks for valuable rewards.

## 4. World & Exploration

### World structure
Use a connected world divided into readable regions rather than one enormous empty map. Each region should have a distinct visual identity, resource profile, and threat level.

Initial region concepts:
- **Overgrown Forest:** beginner-friendly gathering, small wildlife, abandoned camps.
- **Rusted Outskirts:** abandoned structures, useful salvage, higher player conflict.
- **Deep Caves:** rare minerals, limited visibility, dangerous creatures.
- **Highlands:** exposed terrain, weather pressure, valuable deposits.
- **Hollow Zones:** late-game high-risk areas with unique threats and rewards.

These are design targets, not a requirement to build every region in the first release.

### Points of interest
Every major landmark should provide at least one reason to visit: resources, environmental storytelling, a crafting station, a challenge, a shortcut, or a valuable discovery. Avoid loot containers that respawn without context everywhere.

### Navigation
Use landmarks, map markers discovered by exploration, and simple compass guidance. Do not make the mobile HUD depend on tiny text or constant map opening.

## 5. Survival Systems

Start with a small set of understandable systems:
- **Health:** reduced by combat, falls, and selected hazards.
- **Stamina:** used for sprinting and selected actions; recovers when resting.
- **Food:** supports recovery and preparation; avoid constant punishing hunger drain.
- **Temperature/weather:** a later system, introduced only when it creates meaningful choices.

Survival meters should create decisions, not busywork. Early game should teach one system at a time. Death should have clear consequences and clear recovery rules.

## 6. Gathering, Inventory & Crafting

### Gathering
Initial resources: wood, stone, and basic salvage. Nodes must communicate whether they can be harvested and what tool is useful.

### Inventory
- Use a clear grid or slot layout with readable item icons and quantities.
- Show stack limits and explain why an item cannot be collected.
- Support quick-use slots for essential tools and consumables.
- Avoid making players manage dozens of nearly identical materials early on.

### Crafting
Crafting recipes should have clear ingredients, station requirements, and output previews. The first recipes should enable a basic tool, a simple storage container, a campfire, and a starter shelter.

Blueprints may unlock more advanced recipes. Unlocks should be permanent unless a future balance decision explicitly changes this rule.

## 7. Building & Base Systems

Building is a major identity feature, not a decorative side activity.

### Initial building set
- Foundation/floor, wall, doorway, roof.
- Storage container.
- Campfire.
- Basic workbench.
- Simple defensive obstacle.

### Placement rules
- Show a placement preview before confirmation.
- Validate collisions, distance, terrain, ownership, and build permissions on the server.
- Give clear feedback when placement is invalid.
- Keep mobile placement controls simple: rotate, move, confirm, cancel.

### Base progression
Players start with a small shelter and gradually improve storage, crafting, defense, and appearance. Shared clan structures need explicit permissions for owner, trusted members, and visitors.

### Raiding and offline protection
PvP raiding is part of the concept, but offline destruction must not turn the game into a second job. The first version should test limited raid windows or other predictable vulnerability rules, protected starter storage, and clear raid alerts/logs. Do not implement unrestricted offline base destruction by default.

## 8. PvPvE Combat

Combat should be readable and responsive on touchscreens:
- Clear attack wind-up and hit feedback.
- Distinct roles for light, heavy, ranged, and defensive equipment.
- Stamina and equipment condition create trade-offs.
- Avoid excessive visual effects that obscure threats on mobile.

PvP should be dangerous but not the only viable activity. Gathering, building, exploration, and PvE should remain rewarding.

Balance principles:
- Avoid beginner spawn camping.
- Keep early equipment useful for its intended tier.
- Make damage, range, and status effects server-validated.
- Add safe onboarding space or protected beginner progression if testing shows repeated spawn harassment.

## 9. Creatures & AI

Creature concepts:
- **Stalker:** tracks isolated or noisy survivors; creates pressure rather than instantly killing players.
- **Brute:** slow, durable threat that can pressure barricades and poorly defended structures.
- **Screecher:** alerts nearby creatures, turning one encounter into a larger threat.
- **Burrower:** ambush predator telegraphed by environmental cues.
- **Alpha:** major encounter intended for prepared groups.

AI should use simple, bounded state machines (idle, investigate, pursue, attack, retreat/reset). Use server-side authority for damage and important decisions. Limit active AI and pathfinding frequency; do not run expensive pathfinding every frame.

## 10. Multiplayer, Clans & Trading

Players can play solo or cooperate. Clan features should be introduced only after the basic multiplayer loop is stable.

Future clan features:
- Invite, leave, and member roles.
- Shared build permissions.
- Optional shared storage with logs and permissions.
- Group expeditions and boss encounters.
- Trade interface with confirmation from both parties.

Never trust the client to declare a trade complete, award an item, or change ownership. The server must validate both inventories and commit trades safely.

## 11. Permanent Progression & Persistence

The intended direction is **long-term progression without routine full wipes**.

Candidate permanent progress:
- Character level or mastery.
- Discovered blueprints.
- Cosmetic unlocks and exploration records.
- Account-level milestones.

World possessions such as carried resources, equipment, and structures may still be lost through gameplay, subject to clear rules. Permanent unlocks should not be confused with permanent ownership of every item.

Saving requirements:
- Save on important changes with throttling and retry handling.
- Save on player departure where possible, but do not rely on departure events alone.
- Handle server shutdown and failed writes safely.
- Use versioned data schemas and a migration plan.
- Never overwrite valid player data with an empty default after a load failure.

## 12. Mobile & PC Experience

Both platforms share the same world and progression. A startup choice may select a preferred control layout, but it should not lock a player to a platform or dictate graphics quality.

**Mobile**
- Large touch targets and contextual buttons.
- Adjustable camera sensitivity and graphics options.
- Minimal HUD clutter; safe-area-aware layout.
- Avoid precision-only interactions and tiny inventory controls.
- Test on low- and mid-range devices early.

**PC**
- Keyboard/mouse bindings and remappable essentials.
- Optional quick access to inventory/building.
- UI scales cleanly at common resolutions.

Detect input type where useful and allow players to change preferences. Never assume every mobile device has the same performance.

## 13. UI/UX & Accessibility

Priorities:
- The next useful action is obvious.
- Important warnings use icon + text, not color alone.
- Damage, interaction range, and placement state have clear feedback.
- Settings include sensitivity, audio, graphics, and control preferences.
- Tutorials are short, contextual, and dismissible after learning.

## 14. Monetization Principles

If monetization is added, prioritize cosmetics, emotes, and convenience that does not invalidate survival competition. Avoid pay-to-win equipment, paid raid immunity, or purchases that make PvP outcomes depend mainly on spending.

## 15. First Playable Scope

The first prototype is deliberately small:
- One compact forest test area.
- Basic movement and camera.
- One harvestable tree and one stone node.
- Small inventory with stack counts.
- One craftable tool.
- One placeable shelter piece or camp.
- Data save/load test.
- Mobile and PC control test.

Do not add clans, trading, bosses, multiple biomes, or complex raids before this loop is stable.

## 16. Open Decisions

These need playtesting or later design decisions:
- Server player count and world size.
- Exact death/drop rules.
- Final raid vulnerability model.
- Food/temperature drain rates.
- Trading restrictions and anti-scam UX.
- Progression curve and endgame loop.
- Monetization boundaries.

Record decisions in this document when they are made. Avoid treating untested guesses as final facts.
