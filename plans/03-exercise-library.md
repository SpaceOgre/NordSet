# Stage 3: Exercise Library

## Purpose
Create the seeded and custom exercise library used when building programs.

## Stage Approval Rule
Stage approval is manual and explicit. The agent must stop at the end of this stage, summarize completed work, list validation performed, and ask for approval before committing, pushing, or starting the next stage. Auto mode, autonomous mode, or any other execution mode is approval only for work inside the currently approved stage; it is never approval to complete the stage, commit, push, or continue into another stage.

This rule applies no matter what mode the agent is using.

## Scope
- Seed common strength, TRX, band, and bodyweight exercises.
- Add list/search/filter UI.
- Add custom exercise creation and editing.
- Prevent accidental duplicate seed insertion.

Out of scope:
- Exercise images or videos.
- Advanced muscle group analytics.
- Program editor beyond selecting exercises if needed for a vertical slice.

## Implementation Checklist
- [ ] Define seed exercise list with categories: strength, TRX, band, bodyweight.
- [ ] Include TRX exercises such as TRX Row, TRX Chest Press, TRX Reverse Fly, TRX Squat, TRX Hamstring Curl, and TRX Fallout.
- [ ] Include bodyweight exercises such as Push-up, Pull-up, Split Squat, Plank, and Lunge.
- [ ] Include weighted exercises such as Goblet Squat, Bulgarian Split Squat, Bicep Curl, Reverse Fly, Dumbbell Row, and Deadlift.
- [ ] Seed exercises on first launch or database creation without duplicating records.
- [ ] Build exercise library screen with search and category filters.
- [ ] Build add/edit custom exercise screen.
- [ ] Mark seeded exercises as system-provided while allowing user-created exercises.
- [ ] Add tests for seed insertion idempotency.
- [ ] Add UI tests for searching and adding a custom exercise.
- [ ] Update relevant plan checkboxes and `00-overall-plan.md`.

## Acceptance Criteria
- A fresh install shows seeded TRX, strength, band, and bodyweight exercises.
- User can add and edit a custom exercise.
- Search finds exercises by name.
- Category filters work.
- Reopening the app does not duplicate seeded exercises.

## Notes And Decisions
- Exercise records should be generic enough to use in straight blocks and circuit blocks.
- Track reps and load/weight in set targets; do not add pulse, calories, body weight, or health metrics.
- Keep the library practical rather than exhaustive for v1.
- Stop after validation and request explicit stage approval before committing, pushing, or continuing.
