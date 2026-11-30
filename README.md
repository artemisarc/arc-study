# ARC Study 1.2.8 — Campaign Polish (Release)

ARC Study is a mobile-first study PWA with a four-region RPG Campaign, the Atlas world map, region guides, Guardian battles, The Crucible, Wayfarer's Market, Codex, inventory, avatar customization, challenges, random encounters, and two local Campaign save slots.

## What's new in 1.2.8

- Removed the hidden Developer Workbench and its entry points from the player-facing Campaign.
- Removed the ARC mark and "Season One" label from the Campaign hub header; the Atlas identity remains.
- Added Artemis to the Credits as an implementation and playtesting collaborator.
- Reworked guide dialogue so curiosity, determination, and suspicion lead to distinct character-specific responses. The suspicion approach retains the one-time persuasion reward challenge.
- Refreshed small Campaign interface details and removed an outdated Home-page release notice.
- Updated release labels and Patch Notes to 1.2.8.
- Incremented the service-worker cache to `arc-study-rpg-v22`.

## Cumulative 1.2.x line

This release includes the cumulative 1.2.1–1.2.7 changes: corrected release metadata and event persistence; unique Guardian dialogue and live battle reactions; synthesized guide voices; Developer Workbench dialogue/battle testing (now removed in 1.2.8); Echo Guardian rematches; Campaign readability improvements; and the phone-frame/status-bar fix.

## Install / update

Deploy all files in this folder to the same hosting location as the previous ARC Study build. Keep the URL unchanged to preserve the Home Screen installation and browser storage. The service worker will fetch the updated build using its new cache key.

## Save compatibility

Campaign saves continue using the existing schema and are not intentionally migrated or reset by this patch. The new guide approach preference is stored as an optional `guideApproaches` field; older saves receive it only after a dialogue choice is made.

## Validation

Static HTML/JavaScript/CSS and ZIP integrity checks are performed for this build. Artemis must complete the phone-sized playtest before 1.2.8 is marked Verified.
