# Stage 5: Workout Runner

## Purpose
Build the core NordSet workout execution experience with automatic progression, large Done action, editable actual reps/load, and rest timer.

## Stage Approval Rule
Stage approval is manual and explicit. The agent must stop at the end of this stage, summarize completed work, list validation performed, and ask for approval before committing, pushing, or starting the next stage. Auto mode, autonomous mode, or any other execution mode is approval only for work inside the currently approved stage; it is never approval to complete the stage, commit, push, or continue into another stage.

This rule applies no matter what mode the agent is using.

## Scope
- Start a workout from a Program.
- Show the current exercise/set prominently.
- Complete the current set with one large Done button.
- Automatically advance to the correct next set/exercise.
- Support straight block and circuit block progression.
- Start rest timer at the correct moments.
- Allow secondary editing of actual reps/load before Done.
- Save completed workout session and set results.

Out of scope:
- Live coaching.
- Wearable integration.
- Audio cues unless trivial and explicitly approved later.

## Implementation Checklist
- [ ] Define workout progression engine independent of Compose UI.
- [ ] Implement straight block progression: complete all sets before next block.
- [ ] Implement circuit block progression: rotate exercises by round.
- [ ] Implement rest behavior for straight blocks after each set.
- [ ] Implement rest behavior for circuit blocks after final exercise in each round.
- [ ] Build workout start flow from Program detail.
- [ ] Build workout screen with current exercise, block info, set/round count, target reps/load, large Done button.
- [ ] Add secondary edit controls for actual reps/load.
- [ ] Add previous/next or skip controls if needed for recovery from mistakes.
- [ ] Add pause/end workout actions.
- [ ] Persist completed set results immediately or safely enough to avoid data loss.
- [ ] Save workout session on completion.
- [ ] Add unit tests for progression and rest timing.
- [ ] Add UI tests for completing straight and circuit blocks.
- [ ] Update relevant plan checkboxes and `00-overall-plan.md`.

## Acceptance Criteria
- Normal workout flow requires no scrolling to find the next exercise.
- Done completes current set using target reps/load unless edited.
- Straight block progression matches Goblet Squat x 3 behavior.
- Circuit block progression matches Reverse Fly + Bicep Curl x 2 behavior.
- Rest timer starts after each straight set and after each circuit round.
- Completed session appears in persisted data for history.

## Notes And Decisions
- The Done button is the primary UI element during a workout.
- Editing reps/load must be available but visually secondary.
- The progression engine should be testable without Android UI.
- Stop after validation and request explicit stage approval before committing, pushing, or continuing.
