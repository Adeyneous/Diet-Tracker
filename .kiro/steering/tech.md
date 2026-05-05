---
inclusion: always
---

# Technical Stack

This file is the source of truth for technology choices. When the agent needs to add a dependency, pick a pattern, or resolve a "how should I do X" question, the answer should be consistent with this document. Deviations are allowed but should be discussed and added here.

## Stack at a Glance

| Concern | Choice |
|---|---|
| Language | Kotlin (latest stable) |
| Build | Gradle with Kotlin DSL + version catalog |
| UI toolkit | Jetpack Compose + Material 3 |
| Architecture | MVVM, single-Activity, repository pattern |
| Async | Kotlin Coroutines + Flow |
| State holder | `ViewModel` exposing `StateFlow` |
| Navigation | Navigation Compose (type-safe routes) |
| Local database | Room |
| Networking | Retrofit + OkHttp |
| JSON | kotlinx.serialization |
| Dependency injection | Hilt |
| Background work | WorkManager |
| Notifications | NotificationCompat + NotificationChannels |
| Charts | Vico (Compose-native) |
| Key-value storage | Preferences DataStore |
| Unit testing | JUnit 4 + MockK + Turbine |
| UI testing | Compose UI Test + Espresso |
| Static analysis | Detekt + ktlint (via Spotless) |
| Min SDK | 26 (Android 8.0) |
| Target / compile SDK | 36 (Android 16) |

## Architecture

**MVVM with a clean-ish layered approach.** Three layers, top-down dependency only:

- **UI layer** — Composables and `ViewModel`s. Composables are stateless where possible and observe `StateFlow` from the `ViewModel`.
- **Domain layer** — Use cases (plain Kotlin classes) and domain models. Optional for simple flows; required when logic is non-trivial or shared across screens.
- **Data layer** — Repositories, data sources (local Room, remote Retrofit), and DTOs. Repositories return domain models, never DTOs or Entities.

**Repository pattern is mandatory.** Every `ViewModel` talks to a repository interface, not directly to Room or Retrofit. This is the single most important architectural rule in this project — it's what keeps the door open for future cloud sync without rewriting the UI.

**Single-Activity architecture.** One `MainActivity` hosts a `NavHost`. Screens are Composables, not Fragments. No Fragments anywhere unless an Android API forces it (none of our chosen APIs do).

**Unidirectional data flow.** UI emits events to `ViewModel`. `ViewModel` updates state. `StateFlow` re-emits state. UI re-renders. No two-way bindings, no `LiveData` (legacy), no `ViewModel`s observing each other.

## UI

**Jetpack Compose only.** No XML layouts. No View-based screens. If a third-party library is View-only, prefer a Compose-native alternative; if none exists, wrap with `AndroidView` and document why in code comments.

**Material 3 only.** Use `androidx.compose.material3` components. Do not mix in Material 2 components. Use `MaterialTheme` from `material3` and define a single `AppTheme` Composable that handles light/dark/dynamic color (Material You) at the app root.

**Theming rules.** Always read colors, typography, and shapes from `MaterialTheme.colorScheme` / `.typography` / `.shapes`. Never hardcode `Color(0xFF...)` outside the theme definition.

**Composable structure.**
- One file per top-level screen Composable. File name matches the Composable name (`HomeScreen.kt`).
- A screen file contains: the public `XxxScreen(viewModel:)` entry point, a private stateless `XxxContent(state, onEvent)` Composable, and any preview functions. Stateful entry stays thin; all logic lives in the `ViewModel`.
- Every screen has at least one `@Preview` function with sensible sample state.

**Navigation.** Navigation Compose with type-safe routes (the `kotlinx.serialization`-based API). Each destination is a `@Serializable` data class or object. No string-based routes.

## State and Async

**Coroutines + Flow are the only async tools.** No `RxJava`, no callbacks for app code, no `AsyncTask`.

**`StateFlow` for UI state, `SharedFlow` for one-shot events.** Each `ViewModel` exposes one `StateFlow<UiState>`. `UiState` is a single data class (or sealed interface for very different states like Loading/Error/Content). One-time events (snackbars, navigation triggers) go through a `SharedFlow` or `Channel`, not the state.

**Coroutine scopes.** UI work runs on `viewModelScope`. Long-running app-level work runs on an injected `CoroutineScope` tied to the application lifecycle. Never use `GlobalScope`.

**Dispatcher injection.** Inject `CoroutineDispatcher` into repositories and use cases (don't hardcode `Dispatchers.IO`). This makes tests deterministic.

## Data Layer

**Room for all persistent local storage** of structured data (logs, foods, goals, history). Schema versions are committed to git via `room.schemaLocation`. Migrations are explicit — no `.fallbackToDestructiveMigration()` outside of dev builds.

**Three model types, kept separate:**
- `Entity` — Room table representation, lives in `data/local`. Annotated with `@Entity`.
- `Dto` — wire format for network responses, lives in `data/remote`. Annotated with `@Serializable`.
- `Domain model` — plain Kotlin data class used by UI, ViewModels, use cases. Lives in `domain/model`.

Mapping between them is explicit, in `Mapper.kt` files. Never expose an `Entity` or `Dto` to the UI layer.

**Repositories return `Flow<T>` for observable data** (e.g. "today's log entries") and suspend functions for one-shot operations (e.g. "save this entry"). UI observes flows via `collectAsStateWithLifecycle`.

## Networking

**Retrofit + OkHttp + kotlinx.serialization.** Retrofit because it's the most readable interface for typed REST clients and the most recognizable to reviewers. kotlinx.serialization (not Moshi or Gson) because it's first-party Kotlin, no annotation processor, supports Kotlin features properly.

**OkHttp interceptor stack:**
- `HttpLoggingInterceptor` (BODY level in debug, NONE in release)
- An auth interceptor that adds the USDA API key (read from `BuildConfig`, sourced from `local.properties` — never committed)
- A connectivity interceptor that fails fast with a typed exception when offline

**Error handling.** Network calls return `Result<T>` (or a sealed `ApiResult` if richer error types are needed). Repositories catch `IOException` and `HttpException` and translate them into the result type. `ViewModel`s never see raw exceptions from the network.

**Nutrition API: USDA FoodData Central.** Free, no rate-limit issues for personal use. API key stored in `local.properties`, surfaced through `BuildConfig.USDA_API_KEY`.

## Dependency Injection

**Hilt.** Chosen over Koin because annotation-based DI with compile-time validation is more visible to reviewers and aligns with how most production Android codebases are wired. The KSP-based generation also catches mistakes at build time rather than runtime.

**Module organization.** One Hilt module per concern (`DatabaseModule`, `NetworkModule`, `RepositoryModule`, `DispatcherModule`). Modules live next to the code they provide bindings for, not in a central `di/` package.

## Background Work

**WorkManager for all reminder notifications.** Survives process death, respects Doze and battery optimization, integrates with Hilt. Use `PeriodicWorkRequest` for recurring reminders, `OneTimeWorkRequest` for adjusted/one-off reminders.

**Do not use `AlarmManager`** unless we have an exact-time requirement that WorkManager can't meet (none currently).

## Notifications

**`NotificationCompat` only.** Define a `NotificationChannel` per logical reminder type (water, meal logging) — don't lump everything into one channel; users should be able to silence "meal reminders" without losing "water reminders."

**Channel creation in `Application.onCreate()`.** Idempotent — the system handles duplicates.

**Honor `POST_NOTIFICATIONS` runtime permission** (required since Android 13). Request gracefully on first need with clear rationale, not at app launch.

## Charts

**Vico.** Compose-native charting library, actively maintained, supports the chart types we need (line, column). MPAndroidChart is more popular but is View-based and requires `AndroidView` wrappers — fights the rest of the app.

## Preferences

**Preferences DataStore** for user settings (selected units, reminder times, theme preference). Wrapped behind a `UserPreferencesRepository` so the rest of the app sees a typed `Flow<UserPreferences>`.

**Do not use `SharedPreferences`.** Legacy, blocks the main thread on first read, no Flow integration.

## Testing

**Three test tiers, in this order of investment:**

1. **Unit tests** — JUnit 4 + MockK + Turbine. Cover all `ViewModel`s, use cases, and repository logic. Run on the JVM, no Android dependencies. This is where most testing effort goes.
2. **Repository / DAO tests** — Room in-memory database, real Room queries, mocked remote sources. Run on the JVM with Robolectric only when needed.
3. **Compose UI tests** — Smoke-level only for v1. One happy-path test per screen using `createComposeRule`. Don't aim for exhaustive UI coverage.

**Test naming.** `methodName_whenCondition_thenExpectedResult` style. Backtick-quoted names allowed for readability.

**Test doubles, not real implementations, in `ViewModel` tests.** Inject fake repositories, not Room.

## Code Quality

- **Detekt** for static analysis. Default ruleset + a small custom config in `config/detekt/detekt.yml`.
- **ktlint** via the Spotless Gradle plugin. Run as part of `./gradlew check`.
- **No warnings policy on CI** for our own code (third-party deprecations are allowed temporarily).

## Build Configuration

**Gradle Kotlin DSL** (`build.gradle.kts`), not Groovy.

**Version catalog** (`gradle/libs.versions.toml`) is the single source of truth for dependency versions. Do not write versions inline in `build.gradle.kts` files.

**SDK levels:**
- `minSdk = 26` (Android 8.0). Covers nearly all active devices, gives us `NotificationChannel` and modern background-execution constraints without compatibility shims.
- `compileSdk = 36`, `targetSdk = 36` (Android 16). Play Store requires new apps to target an API level within a year of the latest major Android release; starting at 36 avoids a forced bump mid-project.

**Java 17 toolchain.** Set via `kotlin { jvmToolchain(17) }`.

## What This Stack Deliberately Doesn't Include

Listed so the agent doesn't reach for them out of habit:

- No `LiveData` (legacy; `StateFlow` covers the same ground in Compose)
- No `Fragment`s (single-Activity Compose architecture)
- No `RxJava` (Coroutines + Flow)
- No `Dagger` (use Hilt, which wraps Dagger)
- No `Mockito` (use MockK; better Kotlin support)
- No `Moshi` / `Gson` (use kotlinx.serialization)
- No `SharedPreferences` (use DataStore)
- No `AsyncTask`, `Loader`s, `Handler` for app code
- No `findViewById`, no XML layouts, no data binding