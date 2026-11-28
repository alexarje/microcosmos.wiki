Install the sound engine and the Python hub, then fetch the SiFi bridge binary.

## Sound engine

    sudo apt install supercollider sc3-plugins

No root? See [[SuperCollider without root]] for a local, unpacked build that `sc/sc-env.sh` picks up automatically.

## Python hub

    python3 -m venv --system-site-packages .venv
    .venv/bin/pip install -e . "https://github.com/DominiqueMakowski/OpenMuse/zipball/main"

Python is always `.venv/bin/python` in the rest of this wiki.

## SiFi bridge

The SiFi bridge binary lives in `tools/sifibridge`. Download it from https://github.com/SiFiLabs/sifi-bridge-pub/releases and place it there. Use version 2.0.3 or later: 2.0.2 corrected the EMG gains, so a calibration made with an older bridge does not hold. Check with `tools/sifibridge --version`.

## Next

[[Running]] covers starting the engine and the hub, calibrating, and the control page. [[First Session]] is the checklist for the first time with the bands on.
