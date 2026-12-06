The repository holds a Python hub and a SuperCollider engine, each with its own tests.

## Structure

- `hub/` Python sensor hub: sensors, features, calibration, set list, control page, session logs.
- `sc/` SuperCollider: `microcosmos.scd` boot, `lib/` classes, `scenes/` one file per scene.
- `config/` hub config, SC config, speaker geometry.
- `setlists/` set lists.
- `recordings/` session logs (ignored by git).
- `spikes/` hardware checks to run with the devices on, described in [[Hardware Spikes]].
- `tools/` the SiFi bridge binary and, optionally, a root-less SuperCollider build (see [[SuperCollider without root]]).

The hub never knows what a scene sounds like, and SuperCollider never knows what a sensor is. The only contract between them is the feature bus and the scene commands, both defined in the [[Design]] page.

## Tests

    .venv/bin/python -m pytest -q      # hub
    sc/test/run.sh                     # SuperCollider, language side, no audio server
    sc/test/boot_fallback.scd          # manual check of the real device/output-count fallback on a booted server
    sc/test/smoke.sh                   # full run with a real audio server and the hub replaying a synthetic session

## Feature bus

The hub sends `/features/names` and `/features/values` at 50 Hz to port 57120, events as their own addresses, and `/scene/*` commands. Addresses are listed in [[Design]], section 5. SuperCollider answers with `/sc/heartbeat` and `/state/*` on 57130.

## Adding a scene

Create `sc/scenes/<name>.scd` returning `Scene(\name, { |scene| ... })`, add it to a set list in `setlists/`, and restart nothing: the loader reads the file each time the scene is loaded.
