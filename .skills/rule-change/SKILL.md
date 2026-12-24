---
name: rule-change
description: How to change booking availability, cancellation or a visible booking state in Sdacha Queue — from a REG-QUEUE-2 clause or owner decision to spec, design, contract, code and tests.
triggers:
  - the task changes a booking, cancellation or attendance rule
  - a threshold, refusal code or check order changes in backend/app/rules.py
  - a change to api/openapi.yaml that follows from a reglament clause
  - a new window control, refusal reason or visible status (for example pausing and reopening enrollment)
checks:
  - python3 tools/check_refs.py
  - npx -y @fission-ai/openspec@2.2.0 validate --all --strict
  - npx -y @redocly/cli@2.85.0 lint api/openapi.yaml
  - cd backend && uv run pytest -q
  - docker run --rm -v "$PWD:/w" -w /w tufin/oasdiff breaking base-openapi.yaml api/openapi.yaml --fail-on ERR
---

# Skill: change a booking rule

## Input

- A clause of the reglament edition in force (`docs/reglament/REG-QUEUE-2.md`, §N.M) or an owner
  decision D-NN from `docs/product/owner-decisions.md`.
- The change spec in `openspec/changes/<id>/`: proposal, spec delta, tasks.
- If the clause is not in the reglament — stop and ask the owner. Interpreting the rule yourself is
  not allowed.
- If the proposal has unanswered “Open questions for the owner”, or only a discovery proposal with
  `skip_specs: true` — stop. Do not turn an option into SHALL, a default, a test expectation or code.
  The owner records the answer (D-NN or amended reglament) first.

## Change

- `backend/app/rules.py` — pure rule functions, no database and no clock;
- `backend/app/service.py` and the store/schema — only when persistence, permissions, check order or
  an additional blocking factor changes; existing databases need an explicit migration;
- `backend/tests/test_boundaries.py` — threshold boundaries;
- `api/openapi.yaml` — response shape, refusal code, contract version;
- `design/DESIGN.md` and `design/state-map.md` — first, for every new visible status or reason;
- `frontend/src/view.ts`, its tests and the screen — one distinct variant per state row; the reopened
  state returns to the ordinary rows instead of being a hard-coded “always open”.

## Do not change

- `backend/app/generated/models.py` and `frontend/src/api/schema.d.ts` — generated from the
  contract: `sh backend/scripts/gen.sh` and `npm run gen` in `frontend/`.
- `docs/reglament/**` — the owner changes the reglament.
- Expectations of already written tests.

## Steps

1. Take the reglament edition in force by metadata (`status: active`, `effective_from`), not by the
   highest number: `REG-QUEUE-3` is a draft.
2. Write a given → when → then scenario into the OpenSpec change and cite the reglament clause or
   the D-NN.
   First model the observable facts explicitly. Keep orthogonal dimensions separate: a window can be
   cancelled or active **and** its enrollment can be open or paused; `bookable` is viewer- and
   time-dependent. Do not overload `Window.status`, `cancelReason`, `WINDOW_CANCELLED`, `TOO_LATE`
   or the existing “Booking closed (< 2 h)” variant for a new cause.
3. A new refusal code appeared — add it to the contract's `ErrorCode` with the clause it rests on.
   Order of edits: spec → design/state-map → contract → code. Every new contract `ErrorCode` needs
   an explicit state-map row; every new field/enum/reason needs a distinct component variant, text
   and test. If the API cannot distinguish two visible states, stop at contract/design review.
4. Fix the rule in `backend/app/rules.py`. One function decides, and both the POST and the
   availability flags call it (see `booking_block`), so the flag in GET and the POST response never
   disagree at the same moment.
   When one window setting changes availability, evaluate it inside the same server-time decision
   for GET and POST, and in the same write transaction as the booking. A control that mutates the
   window is not a substitute for that rule. Recompute on reopen: clear only the new factor; taken,
   mine, no-show, role, assignment and time rules still apply.
5. Put the threshold boundary in `backend/tests/test_boundaries.py`: three cases — a second before
   the threshold, exactly at it, a second after. Example: `LEAD_CASES = [(7201, 201), (7200, 201),
   (7199, 409)]`.
6. If the visible slot state changes, fix the state row in `frontend/src/view.ts` per
   `design/state-map.md`.
   Cover every new branch and reason in `frontend/src/view.test.ts`; a generic `if (!slot.bookable)`
   branch that emits one caption for different causes is not coverage. Add an end-to-end flow for
   close → student blocked with the reason → reopen → ordinary booking. Check that existing
   bookings and attendance are not mutated unless the approved norm explicitly says so.
   For a new window control, prove permissions, missing/blank reason, repeated calls, persistence
   across restart, and a race between the control and booking in backend tests.

## Never

- Edit a test expectation to get a green run.
- Change the reglament to fit the code.
- Interpret a disputable rule yourself: stop and ask the owner.
- Hand-edit generated files.
- Say «done» until every command in `checks` has passed.
