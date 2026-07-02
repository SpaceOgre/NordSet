# Stage 2: Domain Model And Storage

## Purpose
Define the core NordSet data model and local persistence layer for exercises, programs, blocks, workout sessions, and completed sets.

## Stage Approval Rule
Stage approval is manual and explicit. The agent must stop at the end of this stage, summarize completed work, list validation performed, and ask for approval before committing, pushing, or starting the next stage. Auto mode, autonomous mode, or any other execution mode is approval only for work inside the currently approved stage; it is never approval to complete the stage, commit, push, or continue into another stage.

This rule applies no matter what mode the agent is using.

## Scope
- Add Room entities, DAOs, database, repositories, and basic domain types.
- Store programs with ordered straight and circuit blocks.
- Store completed workout sessions and set results.
- Add DataStore settings for simple app defaults such as default rest duration.

Out of scope:
- Full UI for managing exercises or programs.
- Workout runner behavior.
- Import/export or cloud sync.

## Implementation Checklist
- [ ] Define domain enums for exercise category, block type, and workout session status.
- [ ] Define Room entity for exercises.
- [ ] Define Room entities for programs, blocks, block exercises/steps, and set targets.
- [ ] Define Room entities for workout sessions and completed sets.
- [ ] Model straight blocks as one exercise with ordered target sets.
- [ ] Model circuit blocks as ordered exercises repeated by round.
- [ ] Add DAOs for exercises, programs, sessions, and completed sets.
- [ ] Add repository interfaces and local Room implementations.
- [ ] Add database migrations baseline with schema export enabled if practical.
- [ ] Add DataStore settings for default rest duration.
- [ ] Add unit tests for mapping/domain rules.
- [ ] Add Room tests for basic create/read/update/delete flows.
- [ ] Update relevant plan checkboxes and `00-overall-plan.md`.

## Acceptance Criteria
- App builds after Room/DataStore integration.
- Tests prove programs can represent straight and circuit blocks.
- Tests prove completed set data can be saved and read back.
- No UI depends directly on Room entities; use domain models or repository DTOs.

## Test Scenarios
- Create a straight block program: Goblet Squat x 3.
- Create a circuit block program: Reverse Fly x 2 + Bicep Curl x 2.
- Save a completed workout session with actual reps/load.
- Query workout sessions by newest first.

## Notes And Decisions
- Keep all data local.
- Use generated integer IDs or UUIDs consistently; choose one at implementation and document it here.
- Set results store both target and actual values so history remains accurate if a program changes later.
- Stop after validation and request explicit stage approval before committing, pushing, or continuing.
