# NordSet

NordSet is a native Android workout tracker for set-based training on a Google Pixel 9 Pro running Android 16.

The app is intentionally slim. It focuses on exercises, reusable Programs, set completion, automatic workout progression, rest timing, and local workout history. It does not track body weight, pulse, calories, health metrics, cloud sync, or wearable data in v1.

## Planning Workflow

Work is tracked in [`plans/`](plans/). Each stage has its own Markdown checklist, and [`plans/00-overall-plan.md`](plans/00-overall-plan.md) is the source of truth for stage status.

Stage approval is manual and explicit. An agent must stop at the end of a stage, summarize completed work, list validation performed, and ask for approval before committing, pushing, or starting the next stage. Auto mode is approval only for work inside the currently approved stage.

## Target Stack

- Kotlin `2.4.0`
- Jetpack Compose + Material 3
- Android Gradle Plugin `9.2.1`
- Gradle wrapper `9.4.1`
- JDK `17`
- Android 16+, `minSdk = 36`, `targetSdk = 36`
- Room, DataStore, Navigation Compose, Lifecycle, coroutines, Flow

## Current Status

Planning artifacts are being prepared. Android project scaffolding has not started yet.
