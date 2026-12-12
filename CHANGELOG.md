# Changelog

## 0.20.0

- A mopping pass records when the robot ran out of water. The first time the robot reports its own water tank empty while a Vacuum & mop or Mop pass is on the floor, the pass keeps a `water_shortage_at` time in the run history. The pass can still complete: the native record proves floor coverage, not that water reached the floor. Vacuum passes are never marked, and retrying a pass clears its mark.
- The robot's water tank is journaled under faults as `water` / "Robot water tank empty", with the room and the time it was resolved. This is separate from the dock's clean-water tank.
- The queue sensor exposes `robot_water_shortage` (true, false, or null when the robot does not report it) so the card can warn during any job, including one started outside the queue.
- Nothing is stopped or blocked by this signal, and no robot command is sent.

## 0.19.0

- Cleaning routes follow the LocalRock app. Vacuum and Vacuum & mop now offer every route the robot exposes (Standard, Deep, Deep+, Fast), as Mop already did. Vacuum then mop is limited to Standard and Fast unless the robot reports CleanEfficiency, and its route applies to both passes.
- A vacuum stage carries its route and the queue confirms it before starting. A vacuum room saved without a route runs on Standard, exactly as before.
- Max+ remains Vacuum-only.

## 0.18.0

- Add the `skip_dock_cleanup` control command. The owner can release owed bin emptying or mop washing, bound to the displayed `run_id` and `cleanup_revision`. It sends no robot or dock command, does not stop a native dock cycle and never marks care as done: the checkpoint becomes `skipped` with its actions left unconfirmed, the floor outcome (cancelled or completed) is kept, and new cleaning is allowed again. It waits only while a previous command still awaits confirmation.
- `get_capabilities` reports `dock_cleanup_skip: true` so the card shows the action only with a companion that supports it.

## 0.17.0

- Expose native dock activity and action-specific availability, including manual stop during automatic dock care.
- Preserve run history and conditional empty-bin / wash-mop obligations after actual floor work, cancellation, docking and Home Assistant restarts.
- Adopt verified native care; dispatch only missing care after settled docking. Require observed start and completion, never merely service acceptance.
- Keep incomplete or interrupted care visible and provide an explicit run/revision-guarded Resume dock care action.
- Preserve room plans through manual device settings, and prevent stale device reservations from trapping later queue ticks.
- Add offline lifecycle, permission, persistence, fault, concurrency and restart regressions to CI and release validation.
