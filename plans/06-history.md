# Stage 6: History

## Purpose
Show completed workout history with enough detail to review what was done.

## Stage Approval Rule
Stage approval is manual and explicit. The agent must stop at the end of this stage, summarize completed work, list validation performed, and ask for approval before committing, pushing, or starting the next stage. Auto mode, autonomous mode, or any other execution mode is approval only for work inside the currently approved stage; it is never approval to complete the stage, commit, push, or continue into another stage.

This rule applies no matter what mode the agent is using.

## Scope
- Add workout history list.
- Add workout history detail.
- Show completed date/time, Program name, exercises, sets, actual reps, actual load, and targets where useful.
- Keep history read-only for v1 unless a small delete action is needed for test cleanup.

Out of scope:
- Charts, progression analytics, personal records, calendar view, or export.

## Implementation Checklist
- [ ] Build History list screen sorted newest first.
- [ ] Build History detail screen grouped by Program block order.
- [ ] Display straight block completed sets clearly.
- [ ] Display circuit block completed rounds clearly.
- [ ] Show target and actual reps/load where they differ.
- [ ] Add empty state for no completed workouts.
- [ ] Add delete action only if needed and approved inside this stage.
- [ ] Add repository query tests for history ordering and details.
- [ ] Add UI tests for viewing a completed workout.
- [ ] Update relevant plan checkboxes and `00-overall-plan.md`.

## Acceptance Criteria
- Completed workouts appear in history after finishing a workout.
- History detail preserves what was actually performed even if the Program later changes.
- Circuit and straight block results are understandable.
- No health metrics or unrelated tracking appears.

## Notes And Decisions
- History is for review, not analytics, in v1.
- Prefer dense but readable lists over decorative cards.
- Stop after validation and request explicit stage approval before committing, pushing, or continuing.
