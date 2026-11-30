# ARC Study 1.3.0 — Development Pass 02: Atlas Redesign

This development build is based on the Artemis-verified ARC Study 1.2.8 release and includes the verified Pass 01 combat foundations. It is a development candidate, not a release candidate.

## Pass 02 changes

- Reworked the Atlas landing screen into a responsive, touch-first world map that fits mobile screens without forcing horizontal map scrolling.
- Rebuilt region landmarks as readable, tappable location cards with distinct open, sealed, and restored states.
- Improved map hierarchy, terrain layers, route presentation, map legend, compass, player marker, and Wayfarer's Rest hub presentation.
- Refined the Atlas progress display and current-waypoint panel.
- Preserved navigation to the Wayfarer's Market, Crucible, inventory, Codex, save slots, and all four existing regions.
- Added stronger environmental silhouettes to the four existing location banners: crystalline Prismreach, living Verdant Engine, coastal Solstice Harbor, and architectural Scriptoria.
- Improved mobile sizing, focus states, touch feedback, and reduced-motion behavior.
- Incremented the service-worker cache to `arc-study-rpg-v24`.

## Compatibility and validation

- No save schema changes. Existing save slots and progression data remain on the existing storage keys.
- Campaign progression, unlock rules, region IDs, rewards, battle logic, and navigation targets are unchanged.
- JavaScript syntax, HTML parsing, and CSS parsing checked after the redesign.
- Browser-level visual and interaction verification remains to be completed; Artemis verification is pending.

## Verification status

- Pass 01 — Combat Foundations: implemented and Artemis-verified (per user report).
- Pass 02 — Atlas Redesign: implemented; Artemis verification pending.
- ARC Study 1.2.8 remains the latest verified release baseline until the 1.3.0 development work is independently verified and released.
