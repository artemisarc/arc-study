# ARC Study 1.3.4 EXPERIMENTS — Project Wonderland

**Branch status:** Isolated experimental playground. Not an official release and not intended to replace the stable 1.3.0 line.
**Branch parent:** ARC Study 1.3.3 EXPERIMENTS — Glass Arcade & Sound Overdrive.
**Build intent:** Radical Campaign reinvention: a playful fantasy-world Atlas, a companion collection feature, and a deliberately different visual identity.

## Experimental Pass 4 — Project Wonderland

### Atlas reinvention
- Replaced the previous Atlas presentation with a floating-island / portal-world layout, animated starfield, orbit motif, glassy realm cards, and a compact horizontal utility bar.
- Kept all eight existing Campaign regions, unlock rules, restored states, and destination actions.
- Added a two-page Known Realms / Outer Realms switch.
- Retained existing objective text, Campaign entry points, Market, Crucible-related progression access, inventory, Codex, and save-slot access.

### The Menagerie — experimental pets
- Added six collectible companions: Miso, Sprout, Orbit, Puddle, Cinder, and Beep.
- Added adoption, companion selection, a companion detail/collection screen, and a simple play/bond interaction.
- Adoption costs Embers; the starter companion is free.
- Companion ownership and bond data use a separate local key (`arc-wonder-pets-v1`) and do not alter the established Campaign save schema.
- This is a playful collection prototype, not a balanced progression system.

### Music removed
- Removed the three original Campaign music MP3 assets from this experimental package.
- Removed music playback and music asset precaching from the service worker.
- Kept synthesized interface sound effects (Web Audio) intact.
- Existing music-control API calls are safely stubbed so other UI code does not break.

### Compatibility and safety
- Continues from the supplied 1.3.3 EXPERIMENTS build.
- Existing study content, Typing Speed activity, Campaign region definitions, encounters, progression rules, and save schema are retained.
- Experimental companion data is isolated from Campaign save slots.
- Service-worker cache incremented to `arc-study-rpg-v39`.
- The stable 1.3.0 release is not modified. Do not merge this branch without review.

### Validation status
- Static JavaScript syntax, HTML parsing, CSS balance, JSON manifests, and ZIP integrity are checked during packaging.
- No live browser/device playthrough or Artemis verification is claimed.

---

# ARC Study 1.3.3 EXPERIMENTS — Campaign: Glass Arcade & Sound Overdrive

**Branch status:** Experimental side branch; intentionally radical, unstable, and not an official release.
**Branch parent:** ARC Study 1.3.2 EXPERIMENTS — Glass Overdrive & Motion Excess.
**Build intent:** Push the Liquid Glass treatment further, add synthesized sound effects to tiny interactions, and radically rework Campaign into a compact, horizontal, game-like interface.

## Experimental Pass 3 — Glass Arcade & Sound Effect Overdrive

### Liquid Glass overdrive
- Replaced the previous Campaign visual skin with a dark, luminous arcade-fantasy treatment: layered translucent surfaces, stronger blur/saturation, reflective highlights, neon accents, depth shadows, and animated glass lighting.
- Extended the treatment across Atlas, regions, dialogue, boss encounters, inventory, shop, Codex, Crucible, rewards, challenges, save screens, and event overlays.
- Added animated glass sweeps, scanlines, glow pulses, floating surfaces, staggered entrances, and more energetic hover/press feedback.

### Sound effect overdrive
- Added new synthesized UI sounds: glass taps, hover ticks, selection, opening/closing, equipment, page changes, loot, quest cues, toggles, scrolling, and typing ticks.
- Campaign pointer interactions, controls, text inputs, and scroll activity now trigger extra micro-interaction sounds. Existing sound settings still control the effects.
- Existing original Campaign music and guide voices remain in place.

### Campaign UI overhaul
- Reworked the Atlas into a landscape dashboard with the map as the primary surface and services/navigation in a side rail on larger screens.
- Reduced the Atlas map height and compressed top-level status/heading areas to reduce vertical scrolling.
- Rebalanced Campaign location, inventory, shop, boss, dialogue, reward, and challenge surfaces toward a game HUD/card layout.
- Replaced legacy warm parchment/light Campaign surfaces with a consistent dark glass palette. This explicitly targets the white-background bleed/flash bug.
- Existing Campaign markup, buttons, action IDs, region data, progression, rewards, and save structures are retained; this pass changes presentation and adds UI audio behavior.

### Compatibility and caveats
- Continues from 1.3.2 EXPERIMENTS and retains the Typing Speed activity and separate `arc-typing-records-v1` records.
- Existing Campaign progression/save keys and original Campaign music assets are retained.
- Service-worker cache incremented to `arc-study-rpg-v38`.
- Experimental UI changes may expose layout edge cases; test on both narrow mobile screens and larger displays.
- New micro-SFX can be intentionally busy. The existing sound toggle/intensity control remains the master control.

### Validation status
- Static JavaScript syntax, HTML parsing, CSS balance, JSON manifest parsing, and ZIP integrity checks are performed for this build.
- No live browser/device playthrough or Artemis verification has been performed.

---

# ARC Study 1.3.2 EXPERIMENTS — Liquid Glass Overdrive & Motion Excess

**Branch status:** Experimental side branch; intentionally exploratory, not an official release.
**Branch parent:** ARC Study 1.3.1 Experimental — Typing Speed & Liquid Glass.
**Build intent:** Push the visual language much further: substantially more Liquid Glass, a Campaign-wide glass treatment, and deliberately excessive motion throughout the interface.

## Experimental Pass 2 — Glass Overdrive & Motion Excess

### Liquid Glass expansion

- Expanded translucent glass styling across the broader application, including panels, subject rows, cards, stats, navigation, menus, flashcards, typing UI, inventory, equipment, and challenge surfaces.
- Campaign receives the most substantial treatment: glass HUD/status, questline, map frame, region cards, shop, lore, NPCs, boss encounters, rewards, inventory, and dialogue surfaces.
- Added layered blur, saturation, reflective highlights, luminous borders, depth shadows, and animated ambient gradients.
- Campaign's existing illustrated world/map art remains in place beneath the glass treatment.
- Text-heavy surfaces retain foreground contrast as a deliberate readability safeguard.

### Motion excess

- Added animated entrances, staggered content reveals, floating surfaces, pulsing highlights, moving reflective streaks, animated map atmosphere, floating map pins, and more expressive button/input interactions.
- Campaign gets additional ambient aura, map shimmer, HUD pulsing, region/shop float, and boss animation layers.
- Motion is intentionally abundant for this experiment; `prefers-reduced-motion` remains respected.
- On smaller screens, blur intensity is reduced slightly to limit rendering cost.

### Compatibility and validation

- Continues from the 1.3.1 Experimental build, retaining its Typing Speed activity and separate `arc-typing-records-v1` records.
- No Campaign reward logic, progression, or save schema changes are intended.
- Service-worker cache incremented to `arc-study-rpg-v37`.
- This is a CSS/branding experiment; live rendering, animation performance, text contrast, touch behavior, and full Campaign regression still require Artemis/user testing.

---

# ARC Study 1.3.1 Experimental — Typing Speed & Liquid Glass

**Branch parent:** ARC Study 1.3.0 FINAL BUILD (05C No Credits lineage as supplied by the user).  
**Branch status:** Experimental side branch; not an official release.  
**Baseline archive:** `ARC Study 1.3.0 FINAL BUILD.zip`

## Experimental Pass 1 — Typing Speed & Liquid Glass

### Typing Speed activity

- Added a dedicated timed typing challenge inside the existing Typing Speed subject; no ninth subject was created.
- Durations: 15, 30, 60, and 120 seconds.
- Difficulty choices: Beginner, Intermediate, and Advanced passages.
- Live WPM, accuracy, and remaining-time indicators.
- Character-level correct/error highlighting, editable input, and completion when the passage is finished or the timer expires.
- Results include WPM, accuracy, errors, and correct characters.
- Personal bests and test count are stored separately under `arc-typing-records-v1`; existing study and Campaign save schemas are not changed.
- The activity is intentionally not wired to Campaign XP in this experimental pass, avoiding unintended changes to Campaign progression and reward balance.

### Liquid Glass visual system

- Added a unified translucent glass layer across panels, subject rows, navigation, stats, menus, flashcards, options, and form controls.
- Added adaptive glass surfaces for light, dark, and charcoal themes, with blur/saturation, subtle highlights, depth, and restrained interaction transitions.
- Added reduced-motion handling and a fallback for browsers without backdrop-filter support.
- Kept text-heavy lesson content on readable surfaces rather than making every text area translucent.

### Compatibility

- Existing eight subjects, lessons, flashcards, quizzes, Campaign regions, Campaign saves, audio assets, onboarding state, content-pack logic, and local progress keys are retained.
- New typing records use a separate local-storage key.
- Service-worker cache incremented to `arc-study-rpg-v36`.
- Experimental branch only; no automatic migration or change to the existing Campaign save schema.

### Validation status

- Static HTML parsing, JavaScript syntax validation, content/manifest parsing, and ZIP integrity checks are intended as build checks.
- No live browser/device playthrough or Artemis verification has been performed in this environment.
- Mobile keyboard behavior, timer accuracy under backgrounding, visual contrast across devices, offline update behavior, and full Campaign regression require user/Artemis testing.

---

# ARC Study 1.3.0 — Development Pass 05A: Major Content Expansion

This development build continues from 04E Campaign Music Integration. It is a development candidate, not a release candidate.

## Phase 05A content

Added 45 new lessons across the existing four subject areas, without removing or reordering previous lessons:

- Mathematics: 27 new lessons covering integer operations, algebraic substitution and equations, expansion and factoring, exponent laws, exponential equations, radicals, unit rates, profit and interest, arithmetic and geometric sequences, direct variation, linear models and slope, quadratics, angle relationships, triangle similarity, trigonometry, volume, coordinate transformations, best-fit lines, box plots, percent change, and probability.
- Science: 6 lessons covering Earth's resources, interactions among Earth's subsystems, biodiversity conservation, climate evidence, the greenhouse effect, and climate impacts/responses.
- Health: 6 lessons covering assertive communication, public health, evaluating health claims, navigating healthcare, environmental health, and stress/coping/support.
- English: 6 lessons covering source credibility and bias, expository outlines, synthesis and citations, revision/editing, multimedia presentations, and argument/evidence.

Each new lesson includes four flashcards and three multiple-choice questions with answer explanations: 180 new flashcards and 135 new quiz questions. The content is written in original ARC Study language, informed by the user's Combined Notes (Notes 1–17) and supplied Grade 9 Math Review Pack.

## Totals after 05A

- 118 lessons across Mathematics, Science, Health, and English.
- 310 flashcards.
- 200 quiz questions.

## Compatibility and implementation

- Existing subject IDs, content arrays, progress keys, save structures, installed content packs, and Campaign data remain intact.
- New lessons/cards/questions are appended to existing subject libraries, so prior subject selection and progress remain compatible.
- No account, cloud sync, subscription, or educator functionality is introduced in this pass.
- Service-worker cache incremented to `arc-study-rpg-v33` for offline update delivery.
- Campaign audio assets and 04D restored Atlas source are retained unchanged.

## Validation

- JavaScript syntax validation, HTML parse, content-schema checks, duplicate-title checks, quiz-answer index checks, and ZIP integrity validation passed.
- This environment did not perform a live browser/device playthrough; user/Artemis verification remains pending.

## Verification status

Phase 05A content expansion: implemented; visual rendering, mobile navigation, lesson reading, flashcard interaction, quiz scoring, progress persistence, and offline cache update require user/Artemis verification.


## Development Pass 05B — Guided Onboarding & Product Welcome

Introduces a first-run welcome and guided walkthrough covering Home, Study, Flashcards, Quiz, More, the Content Library, Progress, and Settings. The tour has persistent completion/step state, pause/skip/continue controls, and replay entry points from Home, More, and Settings. New synthesized onboarding cues follow the existing sound-effects toggle and intensity. The walkthrough is independent of Campaign save/event state; delayed Campaign notifications now confirm that Campaign is still active before appearing. Existing study progress, content packs, Campaign saves, and music settings are preserved. Static validation only; visual/device and Artemis verification remain pending.
