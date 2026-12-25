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
