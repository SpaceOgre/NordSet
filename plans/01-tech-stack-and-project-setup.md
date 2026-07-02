# Stage 1: Tech Stack And Project Setup

## Purpose
Create the Android project foundation for NordSet using current stable Android tooling and a predictable build layout.

## Stage Approval Rule
Stage approval is manual and explicit. The agent must stop at the end of this stage, summarize completed work, list validation performed, and ask for approval before committing, pushing, or starting the next stage. Auto mode, autonomous mode, or any other execution mode is approval only for work inside the currently approved stage; it is never approval to complete the stage, commit, push, or continue into another stage.

This rule applies no matter what mode the agent is using.

## Scope
- Scaffold a native Android app named NordSet.
- Configure Kotlin, Compose, Material 3, Room, DataStore, Navigation, and Lifecycle dependencies.
- Add a version catalog with pinned stable versions.
- Configure Android 16+ only for v1.
- Add a minimal Compose app shell that builds and launches.

Out of scope:
- Real domain model beyond placeholder wiring.
- Exercise library, program editor, workout runner, and history features.

## Implementation Checklist
- [ ] Verify local prerequisites: Android Studio, JDK 17, Android SDK platform 36, optional platform 37, Build Tools 36.0.0, Platform Tools.
- [ ] Initialize a Git repository if one does not already exist and the user approves repository creation.
- [ ] Create Android project with package `com.nordset.app` and app name `NordSet`.
- [ ] Configure Gradle wrapper `9.4.1`.
- [ ] Configure Android Gradle Plugin `9.2.1`.
- [ ] Configure Kotlin `2.4.0`.
- [ ] Configure Compose compiler plugin `org.jetbrains.kotlin.plugin.compose` using the Kotlin version.
- [ ] Configure Compose BOM `2026.06.01`.
- [ ] Configure `compileSdk = 37` if installed, otherwise `36`.
- [ ] Configure `targetSdk = 36` and `minSdk = 36`.
- [ ] Add Room `2.8.4`, DataStore Preferences `1.2.1`, Navigation Compose `2.9.8`, Lifecycle Runtime Compose `2.11.0`.
- [ ] Add basic app theme and root navigation placeholder.
- [ ] Add minimal smoke test or default generated test.
- [ ] Run build validation.
- [ ] Update `00-overall-plan.md` with stage status after validation.

## Acceptance Criteria
- `./gradlew test` succeeds.
- `./gradlew assembleDebug` succeeds.
- The app installs and opens on Pixel 9 Pro or emulator/API 36 if the phone is unavailable.
- No alpha, beta, or RC dependencies are used.
- Version catalog documents all pinned versions.

## Validation Commands
```powershell
.\gradlew.bat test
.\gradlew.bat assembleDebug
.\gradlew.bat installDebug
```

## Notes And Decisions
- Use stable dependencies only unless a required API is unavailable in stable.
- Do not install Kotlin or Gradle globally; use Gradle wrapper and Gradle-managed plugins.
- JDK 17 is the required build JDK for AGP 9.2.
- Stop after validation and request explicit stage approval before committing, pushing, or continuing to storage work.
