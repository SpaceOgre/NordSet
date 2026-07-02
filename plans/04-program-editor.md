# Stage 4: Program Editor

## Purpose
Allow reusable planned workouts, called Programs, to be created and edited with straight and circuit blocks.

## Stage Approval Rule
Stage approval is manual and explicit. The agent must stop at the end of this stage, summarize completed work, list validation performed, and ask for approval before committing, pushing, or starting the next stage. Auto mode, autonomous mode, or any other execution mode is approval only for work inside the currently approved stage; it is never approval to complete the stage, commit, push, or continue into another stage.

This rule applies no matter what mode the agent is using.

## Scope
- Add Programs list.
- Add Program create/edit flow.
- Support ordered straight blocks.
- Support ordered circuit blocks with multiple exercises and rounds.
- Configure target reps, target load, set count, and rest duration defaults.

Out of scope:
- Automatic progressive overload recommendations.
- Calendar scheduling.
- Sharing programs.

## Implementation Checklist
- [ ] Build Programs list screen.
- [ ] Build Program detail/editor screen.
- [ ] Add create/edit/delete Program actions.
- [ ] Add straight block creation: select exercise, set count, target reps, target load, rest duration.
- [ ] Add circuit block creation: select multiple exercises, set rounds, target reps/load per exercise, rest duration after round.
- [ ] Preserve ordered blocks and ordered circuit exercises.
- [ ] Add reorder support if simple in current UI; otherwise document as deferred.
- [ ] Add validation for missing program name, missing exercises, and invalid set/rep counts.
- [ ] Add sample program creation path for manual testing.
- [ ] Add unit tests for program validation.
- [ ] Add UI tests for creating straight and circuit blocks.
- [ ] Update relevant plan checkboxes and `00-overall-plan.md`.

## Acceptance Criteria
- User can create a Program with a name.
- User can add Goblet Squat x 3 as a straight block.
- User can add Reverse Fly + Bicep Curl x 2 as a circuit block.
- Saved Programs reload correctly.
- Invalid Programs cannot be saved.

## Notes And Decisions
- Use "Program" everywhere in user-facing UI, not "Template".
- Keep editor efficient but secondary to workout execution.
- Rest duration is configurable but should have sensible defaults.
- Stop after validation and request explicit stage approval before committing, pushing, or continuing.
