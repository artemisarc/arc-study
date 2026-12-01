# ARC Study 1.3.0 — Development Pass 04: RPG Ecosystem Expansion

This development build is based on the user- and Artemis-verified Phase 03D RPG refinement build. It is a development candidate, not a release candidate.

## Pass 04 changes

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
- Phase 04: implemented in this pass; Artemis verification pending.
