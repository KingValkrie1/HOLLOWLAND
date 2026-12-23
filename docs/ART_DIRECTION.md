# HOLLOWLAND — Art Direction

**Status:** Initial visual direction  
**Goal:** Atmospheric, readable survival visuals with a stylized-realistic finish that can scale down for mobile.

## 1. Visual Pillars

1. **Unsettling wilderness:** nature feels beautiful, old, and slightly wrong.
2. **Readable danger:** players can distinguish creatures, resources, loot, and interactable objects at a glance.
3. **Believable construction:** bases look assembled from scavenged and crafted materials.
4. **Controlled detail:** visual richness comes from composition, lighting, silhouettes, and selective detail, not millions of parts.
5. **Consistent identity:** avoid mixing unrelated asset styles.

## 2. Overall Look

Aim for stylized realism rather than photorealism or intentionally blocky low-detail visuals. Use strong silhouettes, restrained material variation, hand-authored color palettes, and environmental storytelling. Keep forms simple enough to read on a small screen.

## 3. Color & Lighting

- Forest: deep greens, muted browns, filtered warm daylight.
- Abandoned structures: weathered concrete, oxidized metal, faded paint.
- Dangerous zones: restrained color shifts and distinctive atmospheric cues.
- Night: preserve navigational readability; darkness should create tension, not make the screen unusable.

Use lighting contrast to guide attention. Do not rely on color alone to communicate interaction or danger. Test exposure and contrast on phone displays at low brightness.

## 4. Environment

Create a small polished forest slice first:
- A clear spawn/onboarding area.
- A landmark visible from multiple paths.
- A resource clearing.
- A small abandoned camp.
- A route toward a dangerous boundary.

Use terrain shapes, foliage clusters, rocks, and sightlines to guide movement. Avoid filling every open space with decorative clutter. Give each point of interest a recognizable silhouette.

## 5. Characters & Creatures

- Player silhouettes should remain readable against foliage and structures.
- Equipment should communicate function and tier without excessive ornament.
- Monsters need distinctive silhouettes, movement, sound cues, and attack telegraphs.
- Avoid excessive gore or screen-filling effects; clarity matters more than spectacle.

Creature identity should be communicated through behavior as well as appearance: a Stalker watches and follows, a Brute is heavy and destructive, and a Screecher signals danger.

## 6. Buildings & Props

Use a consistent construction language: wood, scrap metal, stone, rope, cloth, and repaired industrial components. Building pieces should snap cleanly and look coherent when combined. Props should have a gameplay purpose or contribute meaningfully to the scene.

## 7. UI Style

- High contrast, compact panels, large touch targets.
- Icons paired with labels for unfamiliar mechanics.
- Consistent spacing, typography, and button states.
- Avoid tiny text, thin outlines, and overly transparent panels over busy scenes.
- Mobile layouts must account for thumb reach and safe areas.

## 8. Animation, Audio & Effects

- Use short, readable gathering and combat animations.
- Give creatures audio identity and warning cues.
- Use subtle wind, foliage, distant ambience, and structural creaks to create tension.
- Effects should communicate impact and state without obscuring the target or causing mobile frame drops.

## 9. Mobile Performance Rules

- Prefer efficient meshes and textures with sensible resolution.
- Limit transparent overlapping foliage and particle emitters.
- Avoid excessive dynamic lights and shadow-casting objects.
- Use level-of-detail and distance-based visibility where appropriate.
- Keep physics simple; anchor static environment pieces.
- Test on low- and mid-range Android devices from the first art pass.
- Offer graphics settings where Roblox/platform controls permit, and ensure the lowest setting remains visually readable.

## 10. Asset Acceptance Checklist

Before an asset enters the game, check:
- Does it fit the HOLLOWLAND style?
- Is its silhouette readable at gameplay distance?
- Does it have a clear gameplay or storytelling purpose?
- Is its cost acceptable on mobile?
- Does it use appropriate collision and interaction geometry?
- Is its source/license acceptable for use?
