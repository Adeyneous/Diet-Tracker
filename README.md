# Diet Tracker

A local-first Android app for tracking daily water intake and meals, with nutritional breakdowns, progress trends, and configurable reminders. Built with Kotlin and Jetpack Compose, designed to feel native to Android.

> **Status:** In active development — v1 not yet released.

---

## Why This App

Most free diet-tracking apps are bloated with ads, push paid tiers, harvest user data, or feel like cross-platform web wrappers running on Android. This project takes the opposite approach: a focused, ad-free, account-free tracker that stores data on-device by default and feels like it belongs on the platform.

It's also built deliberately as a portfolio piece — the architecture, code organization, and library choices are made to demonstrate modern Android engineering practices, not just to ship features.

## Who It's For

- **The Lifter** — someone hitting macro and calorie targets around training. Needs fast repeat-logging and at-a-glance daily totals.
- **The Health-Conscious User** — someone building healthier eating habits or working toward a weight goal. Needs low-friction logging and clear progress over time.

## Features (v1)

- Onboarding flow that computes starting calorie, macro, and water targets from body metrics and activity level
- One-tap water logging with quick-add presets and custom amounts
- Meal logging via USDA FoodData Central food search, with adjustable serving sizes
- Daily summary showing today's totals against goals
- 7-day and 30-day progress charts for water, calories, and macros
- User-configurable reminder notifications, with separate channels for water and meal reminders
- Goal management — adjustable targets at any time
- Fully usable offline (network required only for new food searches)

### Explicitly out of scope for v1

Cloud sync, accounts, barcode scanning, recipe builder, Health Connect / Google Fit / Wear OS integration, widgets, social features, data export.

## Tech Stack

| Concern | Choice |
|---|---|
| Language | Kotlin |
| UI | Jetpack Compose + Material 3 |
| Architecture | MVVM, single-Activity, repository pattern |
| Async | Kotlin Coroutines + Flow |
| Navigation | Navigation Compose (type-safe routes) |
| Local storage | Room |
| Networking | Retrofit + OkHttp + kotlinx.serialization |
| Dependency injection | Hilt |
| Background work | WorkManager |
| Charts | Vico |
| Preferences | Preferences DataStore |
| Testing | JUnit, MockK, Turbine, Compose UI Test |
| Static analysis | Detekt + ktlint (Spotless) |

**Min SDK:** 26 (Android 8.0) · **Target SDK:** 36 (Android 16)

A more detailed rationale for each choice — including what was *deliberately* left out (LiveData, Fragments, RxJava, Mockito, Gson, SharedPreferences) — lives in [`.kiro/steering/tech.md`](.kiro/steering/tech.md).

## Architecture

Three layers, top-down dependency only:

┌──────────────────────────────────────────┐
│  UI Layer                                │
│  Composables + ViewModels + StateFlow    │
└──────────────────────────────────────────┘
│
▼
┌──────────────────────────────────────────┐
│  Domain Layer                            │
│  Use Cases + Domain Models               │
└──────────────────────────────────────────┘
│
▼
┌──────────────────────────────────────────┐
│  Data Layer                              │
│  Repositories → Local (Room) + Remote    │
└──────────────────────────────────────────┘

The repository pattern is enforced as a hard rule: `ViewModel`s never touch Room or Retrofit directly. This keeps the door open for adding a remote data source (cloud sync) in a future version without rewriting the UI layer.

State flow is unidirectional: UI emits events to the `ViewModel`, the `ViewModel` updates a single `StateFlow<UiState>`, the UI re-renders. One-shot events (snackbars, navigation triggers) flow through a separate `SharedFlow`, never through state.

## Project Structure

The codebase is **single-module for v1**, organized **feature-first**:

com.adeyneous.diettracker/
├── App.kt
├── MainActivity.kt
├── navigation/                  Type-safe routes + top-level NavHost
├── core/                        Shared cross-cutting code
│   ├── database/                Room database, type converters
│   ├── network/                 Retrofit, OkHttp, interceptors
│   ├── designsystem/            Theme, shared Composables
│   ├── datastore/
│   ├── notification/
│   └── util/
└── feature/                     One subpackage per user-facing feature
├── onboarding/
├── home/
├── water/
├── meal/
├── progress/
└── settings/

Each feature follows the same internal `data/` · `domain/` · `ui/` layout, so any file in the project can be located in seconds. Full conventions in [`.kiro/steering/structure.md`](.kiro/steering/structure.md).

This layout is designed for a clean future migration to a multi-module Gradle setup — each `feature/*` package can become its own module without moving files.

## Building and Running

### Prerequisites

- Android Studio (latest stable)
- JDK 17
- A USDA FoodData Central API key — free, sign up at <https://fdc.nal.usda.gov/api-key-signup.html>

### Setup

```bash
git clone <repo-url>
cd Diet-Tracker
```

Add your USDA API key to `local.properties` (this file is gitignored):

```properties
USDA_API_KEY=your_api_key_here
```

Then build and run from Android Studio, or:

```bash
./gradlew installDebug
```

### Useful tasks

```bash
./gradlew check          # All static analysis + unit tests
./gradlew test           # JVM unit tests only
./gradlew connectedCheck # Instrumented tests (requires device or emulator)
./gradlew detekt         # Static analysis
./gradlew spotlessApply  # Auto-fix formatting
```

## Testing

Three test tiers:

1. **Unit tests** (JVM) — `ViewModel`s, use cases, repository logic. JUnit + MockK + Turbine. This is where the bulk of testing investment goes.
2. **Repository / DAO tests** — Real Room queries against an in-memory database with mocked remote sources.
3. **Compose UI tests** — Smoke-level happy paths only for v1.

Test source layout mirrors the production layout exactly.

## Roadmap

**v1 (current):** scope above. Local-first, USDA nutrition data, reminders, charts.

**v1.1 candidates:**
- Multi-module Gradle split
- Custom user-defined foods
- Recipe builder (saved meal combinations)
- Barcode scanning (Open Food Facts + ML Kit)

**v2 (speculative):** cloud sync via a backend the v1 architecture is designed to accept without UI rewrites.

## Design Principles

These trump feature ideas when they conflict:

1. **Logging speed is the product.** If logging a common food takes more than 15 seconds, the feature has failed.
2. **Native Android feel.** Material 3, platform conventions, system theming. No custom UI that fights the platform.
3. **Privacy by default.** User log data never leaves the device in v1. Nutrition queries send only the food string, never user identifiers.
4. **No dark patterns.** No streaks-as-guilt, no shame mechanics. Reminders are helpful, not nagging.
5. **Offline-tolerant.** Everything except food search works without a network.

## Acknowledgements

- Nutrition data: [USDA FoodData Central](https://fdc.nal.usda.gov/)
- Charts: [Vico](https://github.com/patrykandpatrick/vico)

## License

[MIT](LICENSE)