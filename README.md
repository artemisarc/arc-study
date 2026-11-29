# ARC Study 1.2.7 — Atlas & Combat Overhaul (Release)

ARC Study is a mobile-first study PWA with a four-region RPG Campaign, the Atlas world map, region guides, Guardian battles, The Crucible, Wayfarer's Market, Codex, inventory, avatar customization, challenges, random encounters, two local Campaign save slots, and a hidden Developer Workbench.

## What's new in 1.2.7 (Release)

- Fixed the pale "white border" frame around the Campaign on phones: the full-screen layer behind the Campaign shell (`#view` in campaign mode) still carried a light #edf0f5 background from an earlier override, visible wherever the shell's padding showed. It is now the same deep navy as the shell. The iOS status-bar tint (theme-color) also switches to the Campaign navy while Campaign is open and restores the study theme colour on exit.
- The Atlas map subtitle is light again (it rendered dark plum inside its chip on device).
- Release build: version labels no longer say DEV BUILD. Rolls up 1.2.1–1.2.6 (version metadata, event persistence, Guardian dialogue, guide voices, workbench testing, Echo rematches, dark sweep).
- Service-worker cache incremented to `arc-study-rpg-v21`.

## What's new in 1.2.6

- Readability rescue (owner-reported on-device): the 1.2.0 colour pass had painted most Campaign surfaces pale cream/peach while much text stayed white or near-black — section headings, the guide-request card, battle FOCUS/GUARD buttons, market and inventory headings were effectively invisible on a phone. A final "dark sweep" stylesheet block now forces every Campaign surface far darker (deep navy gradients, light text, gold kickers) across location, dialogue, battle, market, Crucible, Codex, inventory, event cards, victory, and the Developer Workbench. The Atlas world map is deliberately untouched (owner confirmed it looks fine).
- Service-worker cache incremented to `arc-study-rpg-v20`.

## What's new in 1.2.5

- Enemy difficulty scaling (checklist #28): rematching an already-defeated Guardian is now an Echo battle — 180 HP instead of 145, counterattack strength 15 instead of 12, an "· ECHO" title, and a distinct opening line. First-time Guardian fights are unchanged.
- Service-worker cache incremented to `arc-study-rpg-v19`.

## What's new in 1.2.4

- Character and dialogue testing tools (checklist #41): the Developer Workbench now has a "Dialogue & Guardian Testing" card — pick any region and jump straight into that guide's conversation (first-time or repeat variant, as appropriate) or start that region's Guardian battle immediately, for testing lines, voices, and battle dialogue without playing through the Atlas.
- Service-worker cache incremented to `arc-study-rpg-v18`.

## What's new in 1.2.3

- Character dialogue sounds (checklist #10): each guide now "speaks" with short synthesized syllable blips when their dialogue lines and replies appear — Mira at a measured mid pitch, Pip quick and bright, Sana warm, Orin low and slow. Blip count scales with line length. Uses the existing WebAudio sound engine, so the Settings sound toggle and volume slider apply; no audio files added.
- Service-worker cache incremented to `arc-study-rpg-v17`.

## What's new in 1.2.2

- Guardian personalities and battle dialogue (checklist #13, and #18 enemy dialogue/reactions): each of the four Guardians — the Equation Warden, the Catalyst, the Tidekeeper, and the Final Editor — now has unique lines for their opening taunt, their counter when the player answers incorrectly, a hurt reaction when their health first drops below half, and a defeat line on the finishing blow. In 1.2.0 every Guardian shared the same single taunt ("You cannot pass this gate."). Minion encounters keep their own taunts and use the new counter/defeat fields as optional fallbacks.
- Battle dialogue now updates live: the enemy's reaction line refreshes the moment a turn resolves. (In 1.2.0 the reaction text only changed on the next turn's render, and the finishing-blow line was never displayed at all.)
- Service-worker cache incremented to `arc-study-rpg-v16`.

## What's new in 1.2.1

- Corrected version metadata throughout the app: the header and About panel now read 1.2.1, matching the actual release (they still said 1.1 in 1.2.0).
- Fixed Campaign event persistence: deferring an event with "Not Right Now" is now stored in the save slot (status + dismissedAt timestamp), so a dismissed event no longer reappears after closing and reopening the app. Interrupted events (shown or in progress) still return; a deferred event can still be picked up by visiting its region or re-triggered from the Developer Workbench.
- Service-worker cache incremented to `arc-study-rpg-v15`. (Superseded by v16 in 1.2.2.)

## What's new in 1.2.0

### Campaign characters
- Added persistent trust levels for Mira, Pip, Sana, and Orin. Dialogue choices and successful persuasion can improve each relationship.
- Added four optional character requests, one per region. Each asks the player to defeat that region's Guardian minion faction.
- Completing a request grants bonus XP, an Ember, and additional trust. Requests remain saved between visits and save slots.
- Added a visible trust meter and request status to each region's guide panel.

### Combat
- Expanded player Focus capacity and now applies each equipped weapon's Focus modifier when a battle begins.
- Added a Focus stance: a lighter strike that restores Focus, giving players another option when managing resources.
- Refined Guard and weapon-ability selection so the three tactical choices are mutually exclusive.
- Corrected enemy counterattack damage to use the active enemy's actual attack value instead of a fixed value.
- Successful answers trigger a reduced enemy counter; incorrect answers trigger the full counter. Guard halves the next hit.
- Updated Guardian health and counterattack balance to make room for weapon abilities and strategic recovery.
- Updated challenge tracking: Flawless victories require no incorrect answers; Last Light requires exactly one incorrect answer.

### World and polish
- Faction encounters are filtered by region progression, so Guardian minions from later regions do not appear before those roads are unlocked.
- Improved the Atlas landmark guidance to explain how new roads become available.
- Added responsive layouts for the new guide-request cards and combat controls.
- Preserved the colorful world art and cool, readable interface surfaces from 1.1.1; this is not a dark-theme redesign.
- Updated the offline service-worker cache to `arc-study-rpg-v14`.

## Install / update

Deploy all files in this folder to the same hosting location as the previous ARC Study build. Keep the URL unchanged to preserve the Home Screen installation and browser storage. The service worker will fetch the updated build using its new cache key.

## Save compatibility

Campaign saves are normalized forward to schema version 6. Existing 1.1.1 save slots should continue to load; new relationship and guide-request fields are added with safe defaults.

## Validation

- HTML parsed successfully.
- Both JavaScript blocks passed `node --check`.
- CSS parsed with no stylesheet parse errors.
- ZIP integrity checked after packaging.
- A full browser/iPhone playtest was not completed in this environment. Please test the Campaign on the target iPhone before treating this development build as production-ready. Haptic feedback remains dependent on browser and iOS support.
