# ARC Study 1.0

ARC Study 1.0 is a personal study PWA with a four-region Campaign, guardian battles, dialogue and persuasion encounters, The Crucible, Wayfarer’s Market, Codex, inventory, avatar cosmetics, challenges, random discoveries, and two local Campaign save slots.

## Install / update
Deploy all files in this folder to the same hosting location as the previous ARC Study build. Keep the URL unchanged to preserve the Home Screen installation and browser storage. The service-worker cache is `arc-study-rpg-v9`.

## Save files
Campaign has two independent local save slots. Existing single-slot Campaign progress is migrated to Slot 1 on first launch. Study progress and installed content packs use their existing storage and are not affected by Campaign save wipes. Save files are local to this browser/device and are not cloud backups.

## Validation
This package should be checked in a modern mobile browser. Physical iPhone testing is still required for final release acceptance.


## Campaign Foundation build (v1.0.1)
This build introduces a persistent Campaign Event foundation and a hidden developer workbench. On a fresh Campaign save, the first visit presents Mira's invitation; the player can follow it to Prismreach and enter her guide dialogue, or defer it and return to it on a later Campaign visit. Event state and story flags are stored in the active Campaign save slot.

Developer workbench: tap the ARC mark at the top-left of the Atlas five times quickly. This toggles developer mode and opens the workbench. It includes event triggering/reset, story flag inspection/editing, resource editing, guide/location controls, inventory item grants/removal, and active-save persistence. This is a local development convenience, not a security boundary; remove or disable it before a public production release if the build is intended for unrestricted players.

The service-worker cache was incremented to `arc-study-rpg-v10` so deployed clients can receive the updated files.


## ARC Study 1.1 development pass

This build adds the first turn-based combat and weapon framework, Guardian minion field encounters, a single-tap Developer Mode toggle, and an animation/presentation pass. Existing save data is migrated forward with default weapon ownership.
