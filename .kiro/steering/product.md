---
inclusion: always
---

# Product Context

## What This App Is

Diet Tracker is a local-first Android app for tracking daily water intake and meals, with nutritional breakdowns, progress trends, and configurable reminders. It is designed to feel native to Android — Material 3, platform conventions, no cross-platform tells.

The app is free, contains no ads, requires no account, and stores user data on the device by default. Nutrition lookups go to public APIs (primarily USDA FoodData Central).

## Who It's For

Two primary user types, served by the same core experience:

**The Lifter** — someone with an active training routine who wants to hit specific macro targets (protein/carbs/fat) and calorie goals. Logs many meals per day, often the same foods repeatedly. Cares most about: speed of repeat-logging, accurate macro breakdowns, daily totals visible at a glance.

**The Health-Conscious User** — someone trying to lose weight, build healthier habits, or simply be more aware of what they eat and drink. Logs less obsessively. Cares most about: low-friction logging, clear progress over time, gentle reminders, not feeling judged by the app.

A successful design serves both without forcing either to wade through features meant for the other.

## What Problem It Solves

Most free diet apps are bloated with ads, push paid tiers, harvest user data, or feel like cross-platform web wrappers running on Android. This app provides the core tracking experience cleanly, on-device, with a real Android feel — and is built on a clean architecture that could later support cloud sync if the project evolves.

## Core Features (v1 Scope)

v1 must ship with:

- **Onboarding flow** — collect basic body metrics (height, weight, activity level, goal) and compute starting calorie + macro + water targets the user can override.
- **Water logging** — one-tap quick-add buttons (e.g., 8oz, 16oz, 32oz) plus a custom amount input. Daily total visible immediately.
- **Meal logging** — search foods via USDA FoodData Central, adjust serving size, save to a meal slot (breakfast / lunch / dinner / snacks). Recently-logged and frequently-logged foods surface first.
- **Daily summary** — today's water and nutrition totals (calories, protein, carbs, fat) with visible progress against goals.
- **Progress charts** — 7-day and 30-day views for water intake, calories, and macros.
- **Reminders** — user-configurable notifications for water and meal logging at chosen times of day. Honors do-not-disturb.
- **Goal management** — user can adjust targets at any time.

## Explicitly Out of Scope for v1

To protect the timeline, v1 does *not* include:

- Cloud sync, accounts, or authentication (architecture leaves room for v2 — see `tech.md`)
- Barcode scanning (deferred — adds camera, permissions, and ML Kit complexity)
- Custom user-created food entries (USDA covers the long tail)
- Recipe builder (saving combinations of foods as a single named meal)
- Health Connect / Google Fit / Wear OS / home-screen widgets
- Social features, sharing, leaderboards
- Data export / import
- Multiple language support

Items here are "not v1," not "never." Some may move into v1.1 once v1 ships.

## Design Principles

These trump feature ideas when they conflict:

1. **Logging speed is the product.** If logging a common food takes more than 15 seconds, the feature has failed. Every design decision is evaluated against this.
2. **Native Android feel.** Material 3, platform navigation patterns, system theming (Material You). No custom UI that fights the platform.
3. **Privacy by default.** User log data never leaves the device in v1. Nutrition API calls send only the food query string, never user identifiers.
4. **No dark patterns.** No streaks-as-guilt, no "you're falling behind," no shame mechanics. Reminders are helpful, not nagging.
5. **Offline-tolerant.** The app is usable without a network connection. Nutrition searches require network; everything else (logging previously-known foods, viewing history, charts) works offline.

## Definition of Done for v1

v1 ships when:

- A new user can complete onboarding and reach a usable home screen in under two minutes
- A returning user can log water in three taps or fewer
- A returning user can log a known food in under 30 seconds
- Today's totals against goals are visible without scrolling on the home screen
- A 7-day chart renders for water intake and at least one nutrition metric
- At least one reminder notification fires correctly on a user-configured schedule
- The app survives rotation, process death, and offline use without data loss
- All core flows have ViewModel-level unit tests and at least smoke-level UI tests