# Stage 7: Testing And Release

## Purpose
Stabilize the first usable NordSet build and validate it on the target Pixel 9 Pro.

## Stage Approval Rule
Stage approval is manual and explicit. The agent must stop at the end of this stage, summarize completed work, list validation performed, and ask for approval before committing, pushing, or starting the next stage. Auto mode, autonomous mode, or any other execution mode is approval only for work inside the currently approved stage; it is never approval to complete the stage, commit, push, or continue into another stage.

This rule applies no matter what mode the agent is using.

## Scope
- Run full automated validation.
- Perform manual workout-flow testing on Pixel 9 Pro.
- Fix defects found in the v1 scope.
- Prepare a debug or internal release artifact.
- Document how to build, install, and test.

Out of scope:
- Google Play publication unless separately approved.
- Cloud backup/export unless separately approved.
- New feature work beyond defects found in existing v1 scope.

## Implementation Checklist
- [ ] Run unit tests.
- [ ] Run Room/database tests.
- [ ] Run Compose UI tests.
- [ ] Run lint.
- [ ] Build debug APK.
- [ ] Install on Pixel 9 Pro.
- [ ] Manually test creating a Program with straight and circuit blocks.
- [ ] Manually test completing a full workout.
- [ ] Manually test editing reps/load during workout.
- [ ] Manually test history review.
- [ ] Fix in-scope defects found during validation.
- [ ] Add `README.md` build/run/test instructions if not already present.
- [ ] Update all relevant plan checkboxes and `00-overall-plan.md`.

## Acceptance Criteria
- Automated tests pass.
- Lint has no blocking issues.
- Debug build installs and launches on Pixel 9 Pro.
- Manual smoke test confirms the core workout flow.
- Build/run/test instructions are documented.

## Validation Commands
```powershell
.\gradlew.bat test
.\gradlew.bat connectedDebugAndroidTest
.\gradlew.bat lintDebug
.\gradlew.bat assembleDebug
.\gradlew.bat installDebug
```

## Notes And Decisions
- Connected tests require the Pixel to be visible in `adb devices`.
- If connected UI tests are unreliable, document the failure and perform manual validation before asking for approval.
- Stop after validation and request explicit stage approval before committing, pushing, or continuing.
