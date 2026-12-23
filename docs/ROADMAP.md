# HOLLOWLAND — Development Roadmap

**Status:** Practical first-pass roadmap  
**Rule:** Each phase must produce something playable or verifiable. Do not start the next major system while the current one is unstable.

## Phase 0 — Project Foundation

- [ ] Install/use Roblox Studio on Windows or macOS when available.
- [ ] Choose a repeatable sync workflow (Rojo + Git, or manual Studio/GitHub workflow).
- [ ] Keep GitHub as the source of truth; make small commits.
- [ ] Agree on naming conventions and folder ownership.
- [ ] Create a blank place and verify it opens and runs.
- [ ] Record Studio version and project setup instructions.

**Exit criteria:** The project opens in Studio and a tiny test Script runs without errors.

## Phase 1 — First Playable Prototype

- [ ] Build a compact greybox forest test map.
- [ ] Verify default character movement and camera.
- [ ] Add one server-controlled tree resource node.
- [ ] Add one server-controlled stone resource node.
- [ ] Add gathering interaction with range and cooldown checks.
- [ ] Add a small inventory and stack limits.
- [ ] Add one craftable basic tool.
- [ ] Add one simple placeable shelter object.
- [ ] Add initial save/load test with safe failure handling.
- [ ] Test touch controls and keyboard/mouse.

**Exit criteria:** A player can join, gather, craft, place an object, leave, rejoin, and see valid saved progress. Test failures must not erase existing data.

## Phase 2 — Survival Foundation

- [ ] Add health and damage feedback.
- [ ] Add stamina and sprinting.
- [ ] Add one food item and a simple food effect.
- [ ] Add death/respawn and clearly documented item-loss rules.
- [ ] Add basic day/night lighting.
- [ ] Add starter shelter utility and storage.
- [ ] Add settings for sensitivity and basic graphics.

**Exit criteria:** A short survival session has meaningful decisions and no obvious UI/control blocker.

## Phase 3 — PvE Vertical Slice

- [ ] Add one creature with a small state machine.
- [ ] Add clear creature detection and attack telegraphs.
- [ ] Add one basic weapon and server-validated damage.
- [ ] Add drops and a reason to hunt/avoid the creature.
- [ ] Profile AI and pathfinding under multiple players.
- [ ] Test creature behavior around structures and terrain.

**Exit criteria:** Several players can encounter the creature without severe performance or exploit issues.

## Phase 4 — World & Progression

- [ ] Expand the first region with purposeful points of interest.
- [ ] Add a second resource tier and crafting station.
- [ ] Add blueprints or mastery progression.
- [ ] Add map/compass discovery.
- [ ] Add one higher-risk location.
- [ ] Test progression pacing with fresh accounts.

**Exit criteria:** Players have clear short- and medium-term goals beyond the initial shelter.

## Phase 5 — Multiplayer Social Systems

- [ ] Add party/invite flow.
- [ ] Add clan creation and member roles.
- [ ] Add shared build permissions.
- [ ] Add storage permissions and audit history.
- [ ] Add safe trade flow with two-sided confirmation.
- [ ] Add moderation/reporting hooks and abuse handling.

**Exit criteria:** Social actions cannot duplicate, steal, or silently transfer items through client manipulation.

## Phase 6 — PvP & Base Risk

- [ ] Add opt-in or clearly signposted PvP test rules.
- [ ] Test beginner protection and spawn safety.
- [ ] Prototype raid windows or limited offline vulnerability.
- [ ] Add raid alerts and event logs.
- [ ] Balance repair costs and defensive structures.
- [ ] Test griefing, exploits, and edge cases with multiple accounts.

**Exit criteria:** PvP creates tension without making normal progression impossible or requiring constant online presence.

## Phase 7 — Content & Optimization

- [ ] Add further biomes only when the first region is polished.
- [ ] Add additional creature archetypes and one group boss.
- [ ] Expand building pieces and decoration.
- [ ] Add sound, VFX, animation, and environmental storytelling.
- [ ] Profile server and client performance on low/mid/high-end devices.
- [ ] Reduce expensive physics, particles, pathfinding, and replication.
- [ ] Add telemetry for crashes, save failures, and performance.

**Exit criteria:** Stable performance targets are measured on actual devices, not guessed.

## Phase 8 — Closed Test & Release Preparation

- [ ] Create a test checklist and known-issues list.
- [ ] Run small private tests before increasing server capacity.
- [ ] Test reconnects, server shutdown, data-store failure, and full servers.
- [ ] Test exploit attempts against remotes and inventory.
- [ ] Verify mobile UI on different aspect ratios.
- [ ] Prepare onboarding, store page, icons, and update notes.
- [ ] Publish a limited beta and gather feedback.
- [ ] Fix high-severity issues before wider release.

## Suggested Testing Ladder

Use measured steps, not an arbitrary promise of huge servers:
1. Solo/local functional tests.
2. 2–4 players for basic replication.
3. 8–12 players for system interactions.
4. 20+ players only after profiling and fixing bottlenecks.
5. Increase further only when Roblox limits, server memory, and real-device tests support it.

These are test stages, not guaranteed server capacity.

## Definition of Done

A feature is not done merely because it works once in Studio. It should:
- Work on server and client as intended.
- Validate untrusted input on the server.
- Handle disconnects and failed operations.
- Have mobile and PC interaction paths where relevant.
- Avoid obvious memory/performance leaks.
- Be tested in multiplayer.
- Have concise setup/use notes.
- Be committed to Git with a meaningful message.

## Current Priority

**Only Phase 0 and Phase 1 matter right now.** The long-term vision stays ambitious; the first build stays small enough to finish.
