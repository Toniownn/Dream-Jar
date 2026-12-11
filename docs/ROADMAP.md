# Dream Jar Roadmap

**Current position:** Phase 0: Setup & decisions. Next task: **0.4 Rename the display name to "Dream Jar"**.

How to use this file: tasks are about 30–90 minutes each. Tick `[x]` when the task is done *and* `flutter analyze` is clean.
A phase is finished when its "Done when" check passes.

---

## Phase 0: Setup & decisions
**Goal:** a clean, runnable project with the right packages and folders, so every later phase starts from solid ground.
**You'll learn:** project anatomy (`pubspec.yaml`, `android/`, `ios/`, `lib/`), packages, lints, git basics, hot reload vs hot restart.

- [x] 0.1 Decide stack: Riverpod + go_router, Drift, backend later, Android 7 / iOS 13
- [x] 0.2 Put the project under git: `git init`, look at `.gitignore`, first commit
- [x] 0.3 Tour the project: what each top-level folder does; run the counter app, try hot reload vs hot restart
- [ ] 0.4 Rename the display name to "Dream Jar" (Android label, iOS display name, web title)
- [ ] 0.5 Set the minimum OS versions: Android `minSdk = 24`, iOS 13 (Podfile + Xcode deployment target)
- [ ] 0.6 Add packages: `flutter_riverpod`, `go_router`, `drift`, `drift_flutter`, `intl`; dev: `build_runner`, `drift_dev`
- [ ] 0.7 Create the folder structure from CLAUDE.md, and replace the counter app with a blank "Dream Jar" screen inside `ProviderScope`
- [ ] 0.8 Save the design screenshots into `docs/design/` (one folder per journey stage)

**Done when:** the app launches showing "Dream Jar", `flutter analyze` and `flutter test` pass, and everything is committed.

---

## Phase 1: Theme from tokens
**Goal:** every color, size and font from the design lives in one place, and the app switches between dark and light.
**You'll learn:** `ThemeData`, `ColorScheme`, `TextTheme`, `ThemeExtension` (for custom tokens like mint and surface2), bundling fonts, `const`.

- [ ] 1.1 `app_spacing.dart` + `app_radii.dart` (cards 18, buttons 14, inputs 12) + sizes (button 48, input 44, chip 36, nav 72)
- [ ] 1.2 `app_colors.dart`: the dark and light palettes from the tokens
- [ ] 1.3 Bundle Outfit + Inter fonts in `assets/fonts/`, then build `app_typography.dart`
- [ ] 1.4 `DJColors` `ThemeExtension` for the extra tokens (surface1/2, line, muted, mint, onAmber)
- [ ] 1.5 `app_theme.dart`: `darkTheme` + `lightTheme`, with dark as the default
- [ ] 1.6 A tiny test screen showing swatches and text styles in both modes

**Done when:** flipping `themeMode` changes the whole test screen correctly, and no widget has a hard-coded color.

---

## Phase 2: Widget library + gallery screen
**Goal:** build the DJ* components once, so screens become "snap the bricks together".
**You'll learn:** Stateless vs Stateful widgets, constructor parameters, enums for variants, composition, widget tests, `Key`s.
*(Match the widget names to the design library in `docs/design/` and rename them here if they differ.)*

- [ ] 2.1 Gallery screen in `dev/gallery/`: a list of sections, one per widget
- [ ] 2.2 Atom: `DJButton` (primary / secondary / ghost, disabled state, 48 tall) + widget test
- [ ] 2.3 Atoms: `DJTextField` (44 tall), `DJChip` (pill 36), `DJProgressBar`
- [ ] 2.4 Atoms: `DJIconButton`, `DJBadge`, `DJAvatar`
- [ ] 2.5 Molecule: `DJAmountInput` (peso, stores centavos) + test
- [ ] 2.6 Molecules: `DJQuoteCard`, `DJStatTile`, `DJDepositRow`, `DJBanner` ("Not backed up")
- [ ] 2.7 Organism: `DJGoalCard` (photo, title, progress, amount)
- [ ] 2.8 Organism: `DJBottomNav` (72 tall, raised round amber + button)
- [ ] 2.9 Organism: `DJLetterCard` (sealed / opened)
- [ ] 2.10 Templates: `DJTabScaffold`, `DJFormScaffold`, plus empty/loading/error states

**Done when:** the gallery shows every widget in both themes, and each atom has at least one widget test.

---

## Phase 3: App shell (routing, bottom nav)
**Goal:** move around the app's skeleton with fake screens.
**You'll learn:** go_router, `StatefulShellRoute`, path params (`/goal/:id`), modal routes, back-button behavior.

- [ ] 3.1 `router.dart` with placeholder pages: Home, Goals, Stats, Settings
- [ ] 3.2 Bottom nav via `StatefulShellRoute` (each tab keeps its scroll position)
- [ ] 3.3 The + button opens the "+ menu" bottom sheet
- [ ] 3.4 Routes for goal details (`/goal/:id`) and add goal / add savings (full-screen)
- [ ] 3.5 Hidden route to the gallery in debug mode

**Done when:** every tab and the + menu work, and Android back behaves as expected.

---

## Phase 4: Data layer (models, repositories, local DB, tests)
**Goal:** goals, deposits, letters and photos are saved on the phone and survive restarts.
**You'll learn:** Dart classes, immutability, `copyWith`, Drift tables and queries, streams, the repository pattern, unit tests, Riverpod providers.

- [ ] 4.1 Models: `Goal`, `Deposit`, `Letter`, `CheckIn`, using centavos for money
- [ ] 4.2 Drift tables + database class, run build_runner
- [ ] 4.3 `GoalRepository`: create / watch all / watch one / update / delete + tests (in-memory DB)
- [ ] 4.4 `DepositRepository`: add / edit / delete / withdraw, total per goal + tests
- [ ] 4.5 `LetterRepository` + photo file storage (app documents folder)
- [ ] 4.6 Riverpod providers exposing the repositories and streams
- [ ] 4.7 Money formatting util (`₱1,250.00`) + tests

**Done when:** repository tests pass, and data added in a debug button survives an app restart.

---

## Phase 5: Core loop (add goal → Home → add savings → goal details)
**Goal:** the main everyday loop works end to end with real data.
**You'll learn:** forms + validation, `TextEditingController` + dispose, `ConsumerWidget`, `AsyncValue` (loading/error/data), the `context.mounted` pitfall.

- [ ] 5.1 Add one-time goal screen (with or without price)
- [ ] 5.2 Optional "letter to future you" step (sealed after saving)
- [ ] 5.3 Home: goal cards, empty Home state, quote of the day
- [ ] 5.4 Add savings screen
- [ ] 5.5 Goal details: progress, steps, sealed letter, deposit history
- [ ] 5.6 Deposit history: swipe to edit / delete
- [ ] 5.7 Withdraw
- [ ] 5.8 Progress-journey goals: camera with ghost overlay + journey timeline

**Done when:** you can create a goal, add and withdraw savings, and watch Home and details update live.

---

## Phase 6: Achieve (proof photo, letter, Wall of Fame)
**Goal:** the emotional payoff of finishing a goal.
**You'll learn:** `image_picker` / camera, permissions, animations (implicit + `AnimationController`), `Hero` transitions.

- [ ] 6.1 "Achieve it now" flow with a required proof photo
- [ ] 6.2 Letter opening animation
- [ ] 6.3 Wall of Fame grid
- [ ] 6.4 Before/after compare slider
- [ ] 6.5 Give up / delete goal (with confirmation)

**Done when:** an achieved goal shows its proof, letter and Wall of Fame entry, and giving up never loses data by surprise.

---

## Phase 7: Track (goals tab, stats, calendar)
**Goal:** users see how far they've come.
**You'll learn:** SQL aggregation in Drift, custom painting / charts, date handling, `GridView`.

- [ ] 7.1 Goals tab: active / achieved filter chips
- [ ] 7.2 Stats overview tiles
- [ ] 7.3 Savings calendar (tap a day to see its deposits)
- [ ] 7.4 Year view
- [ ] 7.5 Favorite quotes

**Done when:** the calendar and stats totals match the deposit history exactly.

---

## Phase 8: Accounts (onboarding, auth, sync, guest mode)
**Goal:** people can back up and restore their jar.
**You'll learn:** choosing a backend, auth flows, offline-first sync, conflict handling, `PageView`, error/offline states.

- [ ] 8.1 Decide the backend (Firebase vs Supabase) and record it in CLAUDE.md
- [ ] 8.2 Splash + 3 onboarding slides
- [ ] 8.3 Guest mode + "Not backed up" banner
- [ ] 8.4 Log in (Google + email), create account, forgot password
- [ ] 8.5 Loading / error / offline states
- [ ] 8.6 Link a guest account → first sync / restore
- [ ] 8.7 Two-way sync of goals, deposits, letters and photos

**Done when:** a guest can link an account, reinstall the app and get everything back.

---

## Phase 9: Settings, notifications, app lock, log out / delete
**Goal:** the app respects the user's preferences and data.
**You'll learn:** local notifications + deep links, persisting settings, biometrics, app lifecycle.

- [ ] 9.1 Settings: currency, dark mode, profile
- [ ] 9.2 Daily reminder notification that opens Add savings
- [ ] 9.3 App lock (PIN / biometrics)
- [ ] 9.4 Permissions screen
- [ ] 9.5 Log out (upload unsynced changes first)
- [ ] 9.6 Delete account → back to splash

**Done when:** a reminder opens the right screen, and log out never loses unsynced data.

---

## Phase 10: Extras (challenges, buy check, suggestions, Wrapped)
**Goal:** the delightful features.
**You'll learn:** story-style `PageView`, sharing images, simple rules engines.

- [ ] 10.1 Challenges + "Did you put it in your real jar?" confirmation
- [ ] 10.2 "Should I buy this?" check
- [ ] 10.3 Smart saving suggestion
- [ ] 10.4 December Home banner + 8 "Wrapped" story screens
- [ ] 10.5 Start next year's list

**Done when:** a full year of fake data produces a correct Wrapped.

---

## Learning log
| Date | What I learned | What I struggled with |
|---|---|---|
| 2026-12-11 | Widgets are LEGO bricks; atomic design sorts them into atoms → molecules → organisms → templates → pages; why a shared "ruler" (tokens) matters | Nothing yet. Remember to explain things simply |
| 2026-12-11 | Git = save points: init, add, commit; split work into separate commits | Didn't answer the `.gitignore` question yet. Revisit |
| 2026-12-11 | Project anatomy (lib, test, pubspec, platform folders); hot reload keeps state, hot restart resets it | Skipped the "why" of changing an initializer under hot reload, and the `.gitignore` question again. Revisit both |

## Parking lot
- App/package id is still `com.example.flutter_proj`. Choose the real id before the first store build.
- Multi-currency: is peso the default only, or can users change it per goal? Decide in Phase 9.
