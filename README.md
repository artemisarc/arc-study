# ARC Study 1.3.0 — Development Pass 04C: Atlas Navigation Redesign

This development build continues from the Phase 04B readability-fix build. It is a development candidate, not a release candidate.

## Phase 04C changes

### Two-page Atlas
- Replaced the crowded eight-region illustrated map with two focused destination pages.
- Known Realms contains the four original/core regions: Prismreach, Verdant Engine, Solstice Harbor, and Scriptoria.
- Outer Realms contains the four expansion regions: Number Rush, Typing Speed, Cosmic Atlas, and Bodyworks.
- Each page displays exactly four larger destination cards in a responsive 2×2 grid.
- Cards use translucent, dark-tinted surfaces with restrained region-color accents and readable text.
- The first page shows only the down navigation arrow; the second page shows only the up arrow. A two-step page indicator reinforces the current position.
- The selected page is retained while navigating into a region and returning to the Atlas during the same Campaign session.
- Region unlock logic, cleared status, destination actions, objective panel, Market, and Crucible access are preserved.

## Existing Phase 04 systems retained



### Combat items and consumables
- Added stackable Focus Tonics, Ward Charms, and Power Draughts.
- Focus Tonic restores up to 30 Focus during a battle.
- Ward Charm prepares a guard that halves the next incoming counterattack.
- Power Draught increases the next correct strike's damage by 35%.
- Consumables appear in the battle quick-use area, are consumed on use, and use the shared turn cooldown registry with individual two-turn cooldowns.
- Prevented wasteful use when an effect is already capped or active.
- First-time Guardian victories now award a rotating supply item alongside existing XP, Ember, and region-sigil rewards.
- Added the Well Prepared Journal challenge: use all three consumable types to earn 25 XP and 2 Embers.

### Market and inventory
- Added consumables to Wayfarer's Market rotating stock, with XP or Ember pricing.
- Expanded the daily stock to five items.
- Added a catalog-version migration so existing saves refresh their shop stock once and can see the new consumables immediately.
- Added a Field Supplies inventory section with item descriptions and stack counts.
- Preserved weapon and cosmetic purchase/equip behavior.

### Weapons and armory
- Improved weapon stat hierarchy in the Armory: attack, Focus modifier, ability, Focus cost, and cooldown are easier to scan.
- Refined weapon card interaction feedback and Market item layout.
- Preserved existing weapon abilities, balance values, weapon ownership, and equipped-weapon save fields.

## Save compatibility
- Existing save schema version 6 and storage keys are preserved.
- Added optional `consumables`, `consumableUses`, and `shopCatalogVersion` fields with safe defaults for older saves.
- Existing inventory, weapons, region progression, rewards, and save slots remain compatible.

## Validation
- JavaScript syntax check passed.
- HTML parsing passed.
- CSS structure and required feature assertions passed.
- ZIP integrity passed.
- Browser/device visual playtest could not be completed in this environment; Artemis verification is pending.

## Verification status
- Phases 01 and 02: user- and Artemis-verified.
- Phase 03A–03D: verified by the user and Artemis (per user report).
- Phase 04 ecosystem systems: implementation carried forward from the prior build; user/Artemis verification remains pending.
- Phase 04C Atlas redesign: implemented; visual device playtest and user/Artemis verification remain pending.
