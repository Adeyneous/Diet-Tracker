---
inclusion: always
---

# Project Structure

This file defines where code goes and what to call it. The goal is that any file in the project can be located in seconds by anyone who knows the rules, and that the agent never has to guess where a new piece of code belongs.

The root package for this project is `com.adeyneous.diettracker`.

## Top-Level Organization

The project is **single-module for v1**, organized **by feature first, then by layer within each feature**. Cross-cutting code lives in a `core/` package. This layout keeps related code co-located (so feature work touches few directories) and makes a future multi-module split trivial — each `feature/*` package can become its own Gradle module without moving files.

com.adeyneous.diettracker/
├── App.kt                       Application class (Hilt entry point)
├── MainActivity.kt              Single Activity hosting the NavHost
├── navigation/                  App-level navigation graph and routes
├── core/                        Shared, cross-cutting code
│   ├── database/                Room database, type converters, base DAOs
│   ├── network/                 Retrofit, OkHttp, interceptors, error types
│   ├── domain/                  Shared domain models and base contracts
│   ├── designsystem/            Theme, colors, typography, shared Composables
│   ├── datastore/               Preferences DataStore wiring
│   ├── notification/            NotificationChannel setup, NotificationCompat helpers
│   └── util/                    Extensions, date helpers, formatters
└── feature/                     One subpackage per user-facing feature
├── onboarding/
├── home/
├── water/
├── meal/
├── progress/
└── settings/

## Per-Feature Structure

Every `feature/<name>/` package follows the same internal layout. Smaller features can omit subpackages they don't need (e.g. a screen with no remote data has no `data/remote/`), but the *names* never vary.

feature/water/
├── data/
│   ├── local/                   Room Entities, DAOs, type converters specific to this feature
│   ├── remote/                  DTOs, Retrofit service interfaces (if applicable)
│   ├── repository/              Repository implementations
│   ├── mapper/                  Entity ↔ Domain and Dto ↔ Domain mappers
│   └── di/                      Hilt module(s) binding this feature's data layer
├── domain/
│   ├── model/                   Domain models (plain Kotlin data classes)
│   ├── repository/              Repository interfaces
│   └── usecase/                 Use cases (one class per use case)
└── ui/
├── log/                     One subpackage per screen in the feature
│   ├── WaterLogScreen.kt
│   ├── WaterLogViewModel.kt
│   └── WaterLogUiState.kt
└── history/
├── WaterHistoryScreen.kt
├── WaterHistoryViewModel.kt
└── WaterHistoryUiState.kt

**Rule of thumb for what goes in `core/` vs a feature:** if it's used by two or more features, it goes in `core/`. If only one feature touches it, it stays in that feature. Move things to `core/` only when the second consumer appears, not preemptively.

## Naming Conventions

### Classes and interfaces

| Kind | Pattern | Example |
|---|---|---|
| Composable screen | `XxxScreen` | `HomeScreen` |
| Stateless content Composable | `XxxContent` | `HomeContent` |
| ViewModel | `XxxViewModel` | `HomeViewModel` |
| UI state holder | `XxxUiState` | `HomeUiState` |
| UI event sealed type | `XxxUiEvent` | `HomeUiEvent` |
| Repository interface | `XxxRepository` | `WaterRepository` |
| Repository implementation | `XxxRepositoryImpl` | `WaterRepositoryImpl` |
| Use case | `VerbNounUseCase` | `LogWaterIntakeUseCase` |
| Room DAO | `XxxDao` | `WaterDao` |
| Room entity | `XxxEntity` | `WaterIntakeEntity` |
| Network DTO | `XxxDto` | `FoodSearchResultDto` |
| Domain model | Plain noun, no suffix | `WaterIntake`, `Food`, `Meal` |
| Hilt module | `XxxModule` | `DatabaseModule` |
| WorkManager Worker | `XxxWorker` | `WaterReminderWorker` |
| Mapper file | `XxxMappers.kt` (top-level functions) | `WaterMappers.kt` |

**Suffixes deliberately not used in this project:** `Manager`, `Helper`, `Util`, `Handler`. These names hide intent. If you find yourself reaching for `WaterManager`, the right answer is almost always a more specific name (`WaterReminderScheduler`, `WaterIntakeCalculator`).

### Files

- One public class per file. Private helpers can share the file.
- File name matches the public class. `HomeScreen.kt` contains the `HomeScreen` Composable.
- Top-level extension files are named for what they extend, plural: `DateExtensions.kt`, `StringExtensions.kt`. One file per type extended.
- Mapper files are named `<Feature>Mappers.kt` and contain top-level extension functions (`WaterIntakeEntity.toDomain()`, `WaterIntake.toEntity()`).

### Packages

- All lowercase, no underscores, no camelCase.
- Feature names are singular (`water`, not `waters`; `meal`, not `meals`).
- Screen subpackages are named for the screen's purpose, not the screen itself (`log`, `history`, `detail` — not `waterlog`, `waterhistory`).

### Composables and UI

- Composable function names are PascalCase and match the file name for top-level screen Composables.
- Preview functions are suffixed `Preview` and annotated with `@Preview`. Multiple previews per screen are allowed (light, dark, empty state, error state).
- Composables that take state and emit events use the signature `XxxContent(state: XxxUiState, onEvent: (XxxUiEvent) -> Unit)`. Don't pass `ViewModel`s into stateless Composables.

## Hilt Module Placement

Hilt modules live next to the code they provide bindings for, not in a central `di/` package. Each `feature/<name>/data/di/` and each `core/<area>/` contains its own module(s).

| Module | Lives in | Provides |
|---|---|---|
| `DatabaseModule` | `core/database/` | `AppDatabase`, base type converters |
| `NetworkModule` | `core/network/` | `OkHttpClient`, base `Retrofit`, JSON config |
| `DispatcherModule` | `core/util/` (or `core/coroutine/`) | Named `CoroutineDispatcher` bindings |
| `WaterModule` | `feature/water/data/di/` | `WaterDao`, `WaterRepository` binding, `WaterApi` |
| `MealModule` | `feature/meal/data/di/` | `MealDao`, `MealRepository`, USDA `FoodApi` |

## Testing Structure

Test source sets mirror the production package structure exactly. A test for `feature/water/domain/usecase/LogWaterIntakeUseCase.kt` lives at `test/.../feature/water/domain/usecase/LogWaterIntakeUseCaseTest.kt`.

src/
├── main/kotlin/com/adeyneous/diettracker/...
├── test/kotlin/com/adeyneous/diettracker/...           JVM unit tests (most tests live here)
└── androidTest/kotlin/com/adeyneous/diettracker/...    Instrumented tests (Compose UI, Room DAO)

**Test file naming:** `<ClassUnderTest>Test.kt`. One test class per production class, generally.

**Test fixture and fake placement:** fakes for repositories live in `test/.../<feature>/fakes/` and are reused across tests in that feature. Cross-feature fakes go in `test/.../core/fakes/`.

## Resources

Resource organization in `app/src/main/res/`:

- **Drawables.** SVG vector assets only (`drawable/ic_*.xml`). Raster only when unavoidable, and then with density variants. Use Material Symbols via Compose where possible — fewer drawable files is better.
- **Strings.** All user-visible strings in `values/strings.xml`. No hardcoded strings in Composables. Use `stringResource(R.string.x)`. Group strings in the file by feature with comment headers.
- **Colors.** Defined once in the theme (`core/designsystem/`). The `colors.xml` resource file is reserved for system-required colors only (launcher background, splash, etc.).
- **Themes.** A single `values/themes.xml` for the system-level Activity theme (splash screen, status bar). All Compose theming lives in code, not XML.

## Navigation

App-level navigation routes are defined as `@Serializable` data classes / objects in `navigation/Routes.kt`. The `NavHost` is composed in a single `AppNavGraph.kt` Composable that delegates to per-feature graph builders.

navigation/
├── Routes.kt              Type-safe route definitions (@Serializable)
└── AppNavGraph.kt         Top-level NavHost composition

Each feature contributes a graph builder extension function (`NavGraphBuilder.waterGraph(...)`) located in `feature/water/ui/WaterNavGraph.kt`. `AppNavGraph` calls each feature's builder. This keeps feature-internal routes inside the feature and lets the feature own its navigation.

## What This Layout Forbids

- A top-level `ui/`, `data/`, or `domain/` package containing everything. Use the feature-first layout.
- A top-level `di/` package collecting all Hilt modules. Modules live with their bindings.
- A top-level `utils/` or `helpers/` package as a dumping ground. Use specific `core/` subpackages (`core/util/` is allowed but should stay small and well-organized — extensions grouped by what they extend).
- `Manager`, `Helper`, `Handler`, `Util` suffixes on classes.
- Mixing Entities, DTOs, and domain models in the same package.
- Putting `ViewModel`s anywhere other than next to the screen they back.

## Forward Path: Multi-Module Split

When v1 ships and the codebase justifies it, the migration path is mechanical:

1. `core/database/`, `core/network/`, `core/designsystem/`, etc. each become their own `:core:database`, `:core:network`, `:core:designsystem` modules.
2. Each `feature/<name>/` becomes a `:feature:<name>` module.
3. The `:app` module retains only `App.kt`, `MainActivity.kt`, and `navigation/`, depending on all feature and core modules.
4. Inter-module dependencies follow the layer rule: features depend on `core/*`, never on each other.

Designing the v1 package layout this way means the eventual split is a Gradle exercise, not a code reorganization.