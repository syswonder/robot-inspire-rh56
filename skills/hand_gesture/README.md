# skills/hand_gesture — generic six-axis hand "dance" skill (reused)

Behavior-preserving vendored copy of [`syswonder/skill-hand-gesture-rbnx`](https://github.com/syswonder/skill-hand-gesture-rbnx)
(MulanPSL-2.0), minimally adapted to current Robonix package conventions:

- `package_manifest.yaml` declares `transport: mcp` for the skill contract;
- the legacy namespace-local `driver.v1.toml` was removed — the shared lifecycle
  Driver (`robonix/lifecycle/driver`) is auto-provided and omitted from the manifest;
- `scripts/build.sh` / `scripts/start.sh` are self-contained (uv venv +
  `rbnx codegen --mcp`), no machine-specific conda env;
- raw gRPC channels are closed on `on_deactivate` / `on_shutdown`; `on_shutdown`
  returns `Ok()`;
- docs are generic six-axis (consumer in this deployment: `inspire_hand`, Inspire
  RH56).

The dance motion itself (start pose, amplitude 0.1, 0.1 s step, `_LO/_HI` bounds,
open-on-finish) is identical to upstream.

## Capabilities

| Contract | Transport | What it does |
|---|---|---|
| `robonix/skill/hand_gesture/gesture_dance` | MCP | dance for `duration_s` seconds (default 3, capped at 30), then leave open |

See [`CAPABILITY.md`](./CAPABILITY.md) for call semantics.

## Runtime dependencies

Pure robonix **consumer**: `on_activate` discovers the primitive through atlas
and drives it over gRPC. It never touches the serial port / hardware bus.

| Primitive | Contracts used |
|---|---|
| `inspire_hand` (`robonix/primitive/hand`) | `hand/info`, `hand/move_joint` |

While the primitive is offline, `on_activate` returns `Deferred` to be retried.
Axis order is read from `hand/info` at activation (thumb_bend, thumb_rotate,
index, middle, ring, pinky).

## Configuration

None. Pass `config: {}` in the deployment manifest.

## Build and run

```bash
cd skills/hand_gesture
bash scripts/build.sh
rbnx validate .
```

Skill-kind packages stay `INACTIVE` after `rbnx boot`; the executor fires
`CMD_ACTIVATE` on the first MCP call. That is the expected state, not a startup
failure.

## Safety

- Normalized [0,1] targets are interpreted by the hand primitive under its
  per-body limits; this deployment sets `init_force_g=200` (200 g force ceiling;
  100 g was measured to stall the pinky on large bends), so incidental
  finger/thumb contact is force-limited.
- The dance is an unloaded gesture; check nothing is in the hand's way first.
- Finish / mid-loop error / `on_deactivate` all command the hand fully open.
- Operator confirmation is required before reuse or real-hand execution.

## Layout

```
package_manifest.yaml   config.spec   CAPABILITY.md   README.md   README_CN.md   LICENSE
scripts/{build.sh, start.sh}
capabilities/{gesture_dance.v1.toml, lib/hand_gesture/srv/GestureDance.srv}
hand_gesture_skill/{__init__.py, main.py, primitive_clients.py}
```

## License

MulanPSL-2.0 (upstream license preserved; see `LICENSE`).
