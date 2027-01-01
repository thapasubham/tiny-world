# evoworld

A small deterministic ecosystem written in Blood. A run is fully decided by its
seed and mutation rate.

```
blood test                  # all tests
blood run                   # open the window, seed 1
blood run -- 7              # open the window, seed 7
```

## Layout

All files share the `evoworld` namespace. Folders only group them.

| Path | Contents |
|---|---|
| `core/` | The simulation and its tests. No input or output. |
| `history/` | Checkpoints and rewind |
| `report/` | Event and inspector text |
| `gui/` | Desktop window: `control.blood` (buttons), `window.blood` (drawing) |
| `main.blood` | Entry point |

`core/` must not depend on the other folders. All randomness comes from the
generator stored in `World`.

## Changing rules

`core/world_tests.blood` pins the fingerprint of seed 42 at tick 500. A rule
change moves it; a pure refactor must not.

## Status

Tested: the core, rewind, comparison, and button, camera and pointer behaviour. Not
tested: report text and window drawing (checked by eye).

## Before committing

Nothing is committed yet. For a clean baseline:

1. `blood check`, `blood lint`, then `blood test` and `blood test --release`.
2. `git status` should show no `build/` output and no temporary `zz_*` files.
3. Commit `package.lock` with the source.
4. A change to a pinned fingerprint means the simulation changed. Update it
   only on purpose, and say why in the commit message.
