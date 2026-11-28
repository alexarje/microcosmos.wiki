A checklist for the first session with the bands on, in order.

1. **Start the sound engine first** (`sc/run.sh`), then the hub (`.venv/bin/python -m microcosmos_hub run`). The hub reloads the current scene when SuperCollider's heartbeat comes back, so restarting the engine mid-session is safe, but starting it first saves a scene reload.
2. **Open the control page** and check the sensor chips are green. The page binds to 0.0.0.0, so it is reachable from anywhere on the LAN. Fine at home, worth knowing in a venue.
3. **Units check, before calibrating anything.** With the bands on, load the sandbox scene and watch the EMG meters. They should sit well below 1.0 at rest and move when you clench. Meters pinned at 1.0 or dead at 0.0 mean the scale is wrong, not the body.
4. **Run the calibration once**, from an empty `calibration/` directory. Follow the phases on the page: stand still, sway gently, clench each arm, then the two-arm trigger clench three times. Details in [[Running]].
5. **Check the trigger meter needs both arms.** Clench one arm hard and it should not move; clench both and it fills in two seconds.
6. **For the hemisphere**, set `device` and `"output": "hemisphere"` in `config/sc.json`, using the device name that `spikes/sc_6ch.scd` prints, and fill `config/speaker-hemisphere.json` with the real driver order and angles.
