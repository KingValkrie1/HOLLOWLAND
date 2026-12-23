# Client Scripts

Client code handles player input and presentation. It requests actions; the server confirms outcomes.

## Responsibilities

- Touch and keyboard/mouse input.
- Camera and sensitivity preferences.
- HUD, inventory, crafting, and build-mode interfaces.
- Local animation, sound, and visual effects.
- Placement preview before server validation.
- Clear feedback for success, rejection, cooldown, and invalid targets.

## Mobile requirements

- Large touch targets and comfortable thumb reach.
- Avoid requiring simultaneous multi-finger precision.
- Scale layouts across phone aspect ratios and safe areas.
- Keep UI readable at typical phone sizes.
- Provide a path for keyboard/mouse without duplicating the whole game.

Never award items, set final damage, or decide ownership locally. Display server-confirmed state.
