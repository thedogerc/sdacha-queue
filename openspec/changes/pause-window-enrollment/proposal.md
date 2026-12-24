# pause-window-enrollment — temporarily stop new bookings in one window

> **Discovery only; blocked by owner questions.** This is not an implementation task yet. There is no
> active reglament clause or owner decision for this scenario, so no spec delta, contract change,
> design of the new control or production code is authorised by this proposal.

## Why

The product request is: a teacher picks one concrete window and temporarily closes booking in it,
giving a reason; the window itself is not cancelled. A student still sees the window and its reason,
cannot book its slots, and the state “enrollment closed” is visually distinct from a cancelled
window, a taken slot and other booking refusals. After the teacher reopens enrollment, the usual
booking rules apply again. Bulk closure, notifications, approvals and rescheduling are out of scope.

The repository cannot implement this from the current sources of truth:

- REG-QUEUE-2 §2.4 says booking opens immediately after a window is published; §2.5 defines only
  cancellation of a window and of all its active bookings. Neither temporary closure nor reopening
  exists in the reglament. PRD §6 also places “delayed opening of booking” out of MVP.
- D-10 explains the visibility of a cancelled window; D-17 excludes reminders; no D-NN authorises a
  teacher to pause or reopen enrollment.
- `Window.status` has only `open` and `cancelled`; `Slot.bookable` / `blockReason` are viewer- and
  time-dependent flags, and `window cancelled` is a terminal state that cancels bookings.
- The existing generic `closed` slot variant already means “less than 2 hours before the start”
  (§3.4) in the screen legend. Reusing it for a teacher's pause would make two different causes and
  two different user expectations indistinguishable.

## What is fixed by the request (not open for interpretation)

- one specific window, selected by a teacher; this is not a bulk operation;
- enrollment is closed temporarily and with a reason; the window is **not** cancelled;
- the student still sees the window, sees that enrollment is closed and sees the reason;
- this is a separate visual state from a cancelled window, a taken slot and other booking refusals;
- reopening restores the ordinary rules for available slots; it does not override other rules;
- no bulk closure, notifications, approvals or rescheduling.

## Open questions for the owner — blocking

The answers are product decisions. The default is **undecided**, not the most plausible option.

- **Q1. Existing bookings.** When enrollment closes, do active bookings stay active and keep their
  slots, `mine` / `taken`, cancellation and attendance rights? Do their no-show rules stay unchanged?
  Does closing affect only a student's self-booking or also a teacher's booking with `studentId`?
  “The window is not cancelled” alone must not be read as an automatic mass cancellation.
- **Q2. Authority.** Who may close and who may reopen enrollment: only a teacher, any teacher (compare
  D-11), or the window's host as well? Can an assistant host do either action?
- **Q3. Transitions.** Is reopening always an explicit action, or can it happen automatically? Can a
  window that already started or ended be closed or reopened? May a cancelled window be reopened,
  and may a paused window be cancelled? Are repeated close/open calls idempotent or errors?
- **Q4. Reason.** Is it mandatory and non-blank; what are the minimum/maximum length and whitespace
  rules; is it shown verbatim to students, assistants and teachers; what happens to it on reopen?
  Is only the current reason kept, or is a history of who/when changed it required? The existing
  `cancelWindow` request reason is an example of a field that is required by the contract but not
  served back (see the pending `keep-window-cancel-reason` proposal); do not repeat that defect.
- **Q5. Precedence and visibility.** When closure coincides with a taken/mine slot, an already
  cancelled window, a student's no-show limit, a forbidden role or the two-hour boundary, which
  state and `blockReason` wins? Is closure shown on the window header, on each free slot, or both?
  Should a taken/mine slot remain taken/mine instead of being relabelled? Must closed windows remain
  in the host's and teacher's day schedule?
- **Q6. Time and concurrency.** Is closure evaluated at the same server moment and inside the same
  write decision as `createBooking`? What is the expected result when close/reopen races with
  `createBooking`, `cancelWindow` or another close/reopen? Do existing bookings and the ordinary
  two-hour / D-21 rules still decide the boundaries?

## Candidate direction for technical review (not a product decision)

If the owner confirms that existing bookings survive and that the window stays a normal, visible
window, enrollment availability appears to be orthogonal to window cancellation. A separate
observable window field (with its reason) is safer than adding a third `Window.status` value:
the current code branches on `status == 'cancelled'` / `status == 'open'` in booking availability,
the day schedule and the window header. This is a hypothesis to evaluate after Q1–Q6 are answered,
not a decision made by this proposal.

## Impact

- Norm: a new or amended clause in an edition of REG-QUEUE-2 owned by the lecturer and/or a D-NN
  in `docs/product/owner-decisions.md`.
- Specification: `windows` (state, reason, visibility, authority, transitions, persistence) and
  `booking` (new blocking factor, its precedence, teacher booking, GET/POST agreement, reopening).
- Contract: explicit observable enrollment state and reason; new refusal code(s) with a norm basis;
  `Slot.bookable` / `blockReason` semantics and all affected descriptions; operation(s) for
  closing and reopening; generated backend models and frontend types.
- Design: `design/DESIGN.md`, `design/state-map.md`, screens and tokens: a distinct state and
  reason, not a new use of the existing `closed` / `cancelled` variants.
- Backend: persistence (including migration of an existing database), permissions, check order,
  one shared rule for GET flags and POST, transaction/race tests, existing-booking preservation.
- Frontend: window-level status/reason, distinct slot rendering, teacher controls, error banners,
  view tests per new state and e2e for close → blocked → reopen → ordinary booking.
- Verification: backend tests for each permission, reason validation, precedence, persistence and
  reopen; frontend tests for every new variant; negative checks that another block reason is not
  mislabelled; evidence that no notification, approval, reschedule or bulk side effect was added.

## Out of scope

Bulk closure of several windows; notifications; an approval workflow; moving or rescheduling
bookings; a waiting list; changing the ordinary two-hour, no-show, assignment or attendance rules.
