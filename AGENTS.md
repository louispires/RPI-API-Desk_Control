# RPI-API-Desk_Control — Agent Guide

Flask HTTP API + web UI that drives a standing desk from a Raspberry Pi. Relays trigger the desk motor; a VL53L0X time-of-flight sensor over I2C measures height.

See [README.md](README.md) for the HTTP endpoint reference — do not duplicate it here, update it there when routes change.

## Layout

| Path | Role |
| --- | --- |
| [fl-app.py](fl-app.py) | The entire application: `DeskController` (hardware + state) and all Flask routes. |
| [templates/index.html](templates/index.html) | Whole frontend in one file — markup, Tailwind via CDN, vanilla JS. No build step, no bundler, no npm. |
| [VL53L0X.py](VL53L0X.py) | Vendored third-party driver (MIT, John Bryan Moore). Treat as read-only; upstream is `pimoroni/VL53L0X-python`. |
| [laser.py](laser.py), [sonarr.py](sonarr.py) | Standalone hardware bench-test scripts (ToF and HC-SR04). Not imported by the app; both loop forever by design. |

## Running it

- Runs **only on the Raspberry Pi**. `import RPi.GPIO` and `VL53L0X.py`'s `CDLL('vl53l0x_python*.so')` both fail on a dev machine, so `fl-app.py` cannot be imported, linted-by-execution, or unit-tested locally. Do not add "just run it to check" steps.
- Launch: `sudo python3 fl-app.py` — root is required for GPIO access and for binding port 80.
- There is no `requirements.txt`, no test suite, and no CI. Dependencies are `flask`, `RPi.GPIO`, and `smbus`/`smbus2` plus the compiled `vl53l0x_python` extension, installed system-wide on the Pi.
- I2C must be enabled on the Pi (`raspi-config`); the sensor sits at `0x29` on bus 1.

## Hardware conventions

- Pin numbering is `GPIO.BOARD` (physical pin numbers), not BCM. Pins live in the `GPIOs` dict at the top of [fl-app.py](fl-app.py): UP=18, DOWN=16, TRIG=15, ECHO=13.
- Relays are active-HIGH and are initialised LOW. **Every code path that sets a relay HIGH must drive it LOW in a `finally` block** — a leaked HIGH keeps the motor running with nothing watching it.
- `read_height()` averages 10 ToF samples, converts mm→cm, and drops readings above 200 cm as noise. It blocks for roughly `10 * global_timing` microseconds, so never call it from inside a tight control loop.
- `atexit` cleanup calls `_shutdown_tof()` and `GPIO.cleanup()`. Keep new hardware resources registered there.

## Application conventions

- All state is in-memory in `DeskController.state` (`cur`, `up`, `down`, `busy`). Nothing is persisted — presets reset to the hardcoded defaults on every restart. If you add persistence, do it in `set_position`/`read_position`.
- Motion endpoints return immediately and do the work on a `threading.Thread`. Only one motion may run at a time; `state["busy"]` guards this under `self.lock`, and `exit_flag` is the cooperative cancel signal that `stop()` sets.
- Route handlers are thin: uppercase the path parameter, validate it against `("UP", "DOWN")`, delegate to the controller, return a plain string. Keep that shape.
- `/<direction>` is a catch-all POST rule. Any new top-level route must use a static path (Flask prefers static rules) or it will be swallowed by the direction handler.
- `/read/height` is the only JSON endpoint; everything else returns plain text. The UI polls it — see `fetchCurrentHeight()` in [templates/index.html](templates/index.html).

## Known rough edges

Mention these before "fixing" them; they are load-bearing in the current behaviour.

- `adjust_height()` overwrites the `up`/`down` **preset** with `cur ± delta` and then moves to it, so a relative nudge permanently changes the preset.
- `trigger_relay()` clears `state["busy"]` without holding `self.lock`, while `trigger_micro()` takes the lock. Inconsistent, and a race.
- There is no authentication, rate limiting, or CSRF protection. The service is assumed to be LAN-only behind a trusted network — do not expose it to the internet, and say so if asked to add remote access.
