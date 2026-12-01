# ARC Study 1.3.0 — Development Pass 04E: Campaign Music Integration

This development build continues from the 04D Atlas Map Restoration build. It is a development candidate, not a release candidate.

## Phase 04E changes

### Original Campaign soundtrack
- Integrated Oliver's `Location_Ambient.wav` composition as the Campaign exploration soundtrack. It plays across Atlas travel, location exploration, guide conversations, requests, the Market, Codex, and other non-battle Campaign screens.
- Prepared the exploration composition as a seamless loop using a 4-second equal-power crossfade at the loop seam.
- Integrated `Battle_3-stages.wav` as the complete battle progression. The full authored progression plays from the beginning of each battle, allowing its three-stage tempo/frequency build to unfold naturally.
- When the battle progression reaches its end, the soundtrack transitions to a seamless loop of the final high-energy section, prepared with a 3-second equal-power crossfade. This avoids dropping back to the calmer opening stage during long encounters.
- Added fade transitions between exploration and battle, and fades out when leaving Campaign. Music does not restart when the player opens dialogue or rerenders a battle turn.
- Added independent Campaign music enable/disable and volume controls in Settings. Existing sound-effect controls remain separate.
- Added all three compressed MP3 assets to the service-worker precache for offline Campaign playback.

### Audio assets
- `audio/exploration-loop.mp3` — 93.43-second crossfaded loop.
- `audio/battle-progression.mp3` — original 149.54-second, three-stage battle composition.
- `audio/battle-stage3-loop.mp3` — 46.54-second final-stage loop for extended battles.
- Original user-provided WAV files are not modified; the app uses compressed playback copies to keep the install size practical.

## Atlas baseline retained
- The illustrated Atlas map remains in place, including terrain, rivers, paths, region landmarks, Wayfarer's Rest, and the player marker.
- The two-page Known Realms / Outer Realms navigation and four large translucent destination cards remain integrated over the map.
- Shop and Crucible service navigation remains available.

## Existing Phase 04 systems retained
- Stackable Focus Tonics, Ward Charms, and Power Draughts with battle quick-use actions and individual two-turn cooldowns.
- Rotating Market stock, XP/Ember pricing, five-item daily stock, and Field Supplies inventory.
- Weapon ownership, equipped-weapon stats and abilities, existing combat balance, rewards, and progression.
- Existing save schema and storage keys remain unchanged by this pass.

## Validation
- JavaScript syntax check passed for both inline scripts.
- HTML parsing and structural checks passed.
- All three MP3 files were generated and verified with media metadata inspection.
- Service-worker cache version incremented and all soundtrack assets added to offline precache.
- ZIP integrity and required-feature assertions passed.
- Live browser/device listening and visual testing could not be completed in this environment; user/Artemis verification is pending.

## Verification status
- Phase 04E music integration: implemented; real-device playback, mix balance, and loop transitions require user/Artemis verification.
