# NordSet Overall Plan

## Purpose
Track the complete NordSet implementation from planning through first installable Android build.

NordSet is a native Android app for a Google Pixel 9 Pro running Android 16. It focuses on set-based strength, TRX, band, and bodyweight training with fast in-workout execution.

## Stage Approval Rule
Stage approval is manual and explicit. The agent must stop at the end of this stage, summarize completed work, list validation performed, and ask for approval before committing, pushing, or starting the next stage. Auto mode, autonomous mode, or any other execution mode is approval only for work inside the currently approved stage; it is never approval to complete the stage, commit, push, or continue into another stage.

This rule applies no matter what mode the agent is using.

## Scope
- Build an Android-only personal workout tracker named NordSet.
- Target Pixel 9 Pro running Android 16+ for v1.
- Use local-only data storage.
- Focus on exercises, programs, set execution, rest timer, and workout history.
- Exclude accounts, cloud sync, health metrics, pulse, body weight, calories, wearables, charts, and older Android compatibility for v1.

## Source Of Truth Checklist
- [x] Create `plans/` folder with stage documents.
- [x] Add slim `README.md` and Android-focused `.gitignore`.
- [ ] Stage 1: Tech stack and project setup approved.
- [ ] Stage 2: Domain model and storage approved.
- [ ] Stage 3: Exercise library approved.
- [ ] Stage 4: Program editor approved.
- [ ] Stage 5: Workout runner approved.
- [ ] Stage 6: History approved.
- [ ] Stage 7: Testing and release approved.

## Stage Status
| Stage | Document | Status |
| --- | --- | --- |
| Planning artifact | `00-overall-plan.md` and stage docs | Work complete, awaiting explicit approval |
| 1 | `01-tech-stack-and-project-setup.md` | Not started |
| 2 | `02-domain-model-and-storage.md` | Not started |
| 3 | `03-exercise-library.md` | Not started |
| 4 | `04-program-editor.md` | Not started |
| 5 | `05-workout-runner.md` | Not started |
| 6 | `06-history.md` | Not started |
| 7 | `07-testing-and-release.md` | Not started |

## Product Model
- Exercise: reusable library item such as Goblet Squat, TRX Row, Push-up, or Bicep Curl.
- Program: reusable planned workout.
- Block: ordered section inside a Program.
- Straight Block: one exercise where all sets are completed before moving on.
- Circuit Block: multiple exercises rotated round-by-round.

Supported example:
- Straight block: `Goblet Squat x 3` means complete all 3 sets before the next exercise.
- Straight block: `Bulgarian Split Squat x 2` behaves the same way.
- Circuit block: `Reverse Fly x 2 + Bicep Curl x 2` means do one set of each, rest after the round, then repeat.

## Current Tech Stack
As of 2026-07-02, use stable releases only unless a newer stable release is verified during setup.

| Area | Choice |
| --- | --- |
| Language | Kotlin `2.4.0` |
| UI | Jetpack Compose + Material 3 |
| Compose BOM | `2026.06.01` |
| Compose compiler | `org.jetbrains.kotlin.plugin.compose`, same version as Kotlin |
| Android Gradle Plugin | `9.2.1` |
| Gradle wrapper | `9.4.1`, matching AGP 9.2 official compatibility |
| JDK | `17` |
| SDK Build Tools | `36.0.0` |
| compileSdk | `37` if installed, otherwise `36` |
| targetSdk | `36` / Android 16 |
| minSdk | `36` / Android 16 |
| Local database | Room `2.8.4` |
| Settings | DataStore Preferences `1.2.1` |
| Navigation | Navigation Compose `2.9.8` |
| Lifecycle | Lifecycle Runtime Compose `2.11.0` |
| Architecture | MVVM, repositories, Kotlin coroutines, Flow, Room DAOs |

## Global Acceptance Criteria
- The app builds from a clean checkout with documented prerequisites.
- Unit tests cover workout progression and rest timing.
- Room tests cover persisted exercises, programs, sessions, and completed sets.
- Compose UI tests cover starting a program, completing straight/circuit blocks, editing reps/load, and saving history.
- A debug build can be installed and manually tested on the Pixel 9 Pro.

## Notes And Decisions
- Use "Programs" instead of "Templates".
- In-workout UX prioritizes a large one-tap Done action.
- Actual reps/load default to target reps/load unless edited.
- Rest starts after each straight-block set and after each circuit round.
- Do not commit, push, or start the next stage without explicit user approval.
