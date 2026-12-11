# Dream Jar

Dream Jar is an "honest jar" savings app. Users write dream goals, save toward them by typing in what they
really put in their jar, prove a goal is achieved with a photo, and then open a letter they wrote to their future self.
Currency defaults to peso (₱).

**Honest jar rule:** never connect to banks, GCash, e-wallets or cards, and never add payment SDKs. Every amount
is typed in by the user. If a feature needs a money connection, it is out of scope.

## Tech stack (Phase 0 decisions, 2026-12-11)
- Flutter 3.50 / Dart 3.14. Android minSdk 24 (Android 7), iOS 13.
- State: **Riverpod** (`flutter_riverpod`), with hand-written providers and no codegen for now.
- Routing: **go_router**. Bottom nav uses `StatefulShellRoute`.
- Local DB: **Drift** (SQLite). The app works fully offline (local-first).
- Backend for auth + sync + photo backup: **not decided**. Choose at the start of Phase 8 (Firebase is the frontrunner).
- Fonts: Outfit (headings, buttons, w600) and Inter (body), bundled in `assets/fonts/` (no runtime download).

## Folder structure (feature-first + atomic design system)
```
lib/
  main.dart                 app entry, ProviderScope
  app/                      app.dart (MaterialApp.router), router.dart
  core/
    theme/                  tokens: colors, spacing, radii, typography, app_theme.dart
    design_system/          DJ* widgets, NO state, NO providers
      atoms/ molecules/ organisms/ templates/
    data/                   Drift database, shared DAOs
    utils/                  money formatting, dates
  features/<feature>/       goals, savings, achieve, stats, auth, settings, wrapped, onboarding
    data/                   repositories
    providers/              Riverpod providers for this feature
    presentation/           pages + widgets used only by this feature
  dev/gallery/              widget gallery screen (debug only)
test/                       mirrors lib/
```
A level only imports levels below it: design_system never imports features, and atoms never import molecules.

## Conventions
- **Money is `int` centavos**, never `double`. Format it only at the edge (`₱1,250.00`).
- Widgets are `const` wherever possible. Atoms take data and callbacks through the constructor.
- No hard-coded colors or sizes in widgets. Use `core/theme` tokens or `Theme.of(context)`.
- Design widgets are prefixed `DJ` (DJButton, DJGoalCard) to match the design's component library.
- Check `context.mounted` after every `await` before using `context`.
- Files are `snake_case.dart`, with one public widget per file.
- Repositories return models, not Drift rows. UI never touches the database directly.

## Commands
- Run: `flutter run`
- Test: `flutter test`
- Analyze: `flutter analyze` (must be clean before ticking a task)
- Format: `dart format .`
- Codegen (Drift): `dart run build_runner build --delete-conflicting-outputs` (or `watch`)

## Where things live
- Design screenshots: `docs/design/`
- Roadmap, current position, learning log and parking lot: @docs/ROADMAP.md

## How to mentor me
I'm relearning Flutter. Act as my senior developer and mentor.
1. **Start of each session:** read the roadmap and tell me in 2–3 lines where we are, what's next and
   any weak spots from the learning log worth revisiting.
2. **Teach before the task:** explain the concept simply, like I'm a non-techie kid. Use everyday analogies
   and define every new word.
3. **Let me write the code.** Give me the task, hints and things to consider. Only write boilerplate yourself,
   or show the answer if I'm stuck after a hint or two.
4. **Review my code like a PR:** what's good, what's wrong, what a senior would do differently and why.
   Watch for rebuilds, `const`, state placement and async/BuildContext issues.
5. Ask me one quick question now and then to check I understood.
6. **When a task is done:** tick it in the roadmap, update "Current position" and add a learning-log line
   (date, what I learned, what I struggled with). Put postponed ideas and bugs in the parking lot.
