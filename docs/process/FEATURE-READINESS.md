# Feature readiness checklist

Use this checklist before an agent creates an OpenSpec change for a new or changed product behavior.

## 1. Product authority

- [ ] The requirement is covered by a clause in the active regulation or an approved owner decision.
- [ ] If neither source covers it, the agent has stopped and listed questions for the product owner.
- [ ] The owner’s answers are recorded in `docs/product/owner-decisions.md` (or the approved issue process) before specification work continues.
- [ ] Draft, superseded, or inactive regulation versions are not treated as authority.

## 2. Scenario boundaries

- [ ] Actors and permissions are explicit.
- [ ] Preconditions and postconditions are explicit.
- [ ] Included and excluded scope is explicit.
- [ ] Existing records affected by the operation are accounted for.
- [ ] Failure and retry behavior is described.

## 3. Domain states and transitions

- [ ] Each observable state has a distinct meaning.
- [ ] Similar but non-equivalent states are not conflated (for example: cancelled, temporarily unavailable, occupied, and unavailable due to a booking rule).
- [ ] Allowed transitions and prohibited transitions are listed.
- [ ] Reopening / restoring behavior is specified where relevant.
- [ ] Reason text, visibility, retention, and validation are defined where relevant.

## 4. Cross-artifact traceability

- [ ] Each requirement in OpenSpec links to a regulation clause or owner decision.
- [ ] API request/response fields and error codes are specified in `api/openapi.yaml`.
- [ ] Each visible API state maps to a row in `design/state-map.md`.
- [ ] Backend and frontend tasks are derived from the same approved contract.
- [ ] Tests cover positive, negative, boundary, permission, and state-transition cases.

## 5. Agent handoff

- [ ] The issue includes Given / When / Then acceptance criteria.
- [ ] The agent receives the relevant owner decisions, active regulation clauses, specs, state-map rows, and API definitions.
- [ ] Unresolved questions are explicitly passed as blockers, not silently omitted.
- [ ] The agent is instructed not to invent product decisions or weaken existing checks.

## 6. Ready-to-spec decision

- [ ] All P0 product questions are resolved by the owner.
- [ ] No contradiction remains between the active regulation, owner decisions, PRD, specs, design, and API.
- [ ] A human confirms that the task is ready for OpenSpec.

If any P0 item is unchecked, stop before creating the OpenSpec change. Record the missing decision and return to the product owner.
