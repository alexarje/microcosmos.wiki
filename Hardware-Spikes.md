Run these with the hardware switched on. Each answers one question and should take under fifteen minutes. The scripts live in `spikes/` in the repository.

## 1. Two SiFiBands into the hub

Path A, UDP JSON (deterministic, documented schema). One bridge per band, each on its own port:

    tools/sifibridge --udp-out 127.0.0.1:8841 --no-stdout-data -p
    > list ble
    > connect <MAC of left band>
    > configure sensors --ecg off --emg on --eda off --imu on --ppg off
    > start

These are the commands of sifibridge 2.0.0: `connect` creates the session, so there is no `create`, and the sensors are named in `configure sensors`. `help` and `help <command>` print the rest. The hub reads packets of type `emg_armband` (eight EMG channels) and `imu`, which a SiFiBand sends; a BioPoint sends single-channel EMG and will not drive the arm features.

Then in another terminal:

    .venv/bin/python spikes/sifi_udp_probe.py 8841 20

Repeat with port 8842 for the right band. Expected: `emg_armband` near 2000 samples/s and `imu` near 50 samples/s. The hub's default config uses these ports.

Path B, LSL: start the bridge with `--lsl` instead and run

    .venv/bin/python spikes/lsl_probe.py 20 --match SiFi

Note the printed stream names and put the distinguishing text into `config/config.yaml` as `arm_L: {type: sifi_lsl, match: <text>}`.

## 2. Muse S Athena on Linux

    .venv/bin/OpenMuse find
    .venv/bin/OpenMuse stream --address <MAC>
    .venv/bin/python spikes/lsl_probe.py 20 --match Muse

Expected: `Muse-EEG` at 256 Hz, `Muse-ACCGYRO` at 52 Hz, `Muse-OPTICS` at 64 Hz.

If Bluetooth pairing fails on Linux, run OpenMuse on another machine on the same network; LSL streams cross the network and the hub is unchanged. Alternative: the Mind Monitor app streaming OSC (a small adapter in the hub would be needed; not written yet).

## 3. Six outputs through PipeWire

Set `config/sc.json`: `"output": "hemisphere"`, `"numOutputs": 6`, and `"device"` to the interface name shown by the script.

    source sc/sc-env.sh && mc_write_sclang_conf sc/sclang_conf.yaml && sclang -l sc/sclang_conf.yaml spikes/sc_6ch.scd

If scsynth cannot open the device, start it through PipeWire's JACK layer: `pw-jack sclang ...`, or set `"device": null` and pick the interface as the PipeWire default. Fill `config/speaker-hemisphere.json` with the real driver order and angles.

## 4. SweetZpot FLOW breathing belt (optional)

The belt is a Bluetooth LE device: service `0xFFB0`, notifications on `0xFFB3`, each a run of little-endian 16-bit strain values (protocol from the RITMO Web Bluetooth bridge of 2019, `SweetzpotAS/WebBluetoothToOSCBridge`). With the belt on and switched on, breathing slowly:

    .venv/bin/python spikes/flow_probe.py

It prints the packet size, the real sample rate, PASS if the strongest rhythm is at a breathing rate, and the line for `config/config.yaml`:

    belt: {type: flow_ble, address: <MAC>, rate: <measured>}

Add `invert: true` if `/belt/breath` falls on the inhale. Features: `/belt/breath`, `/belt/breath/phase`, `/belt/breath/rate`, and the event `/belt/breath/in`.
