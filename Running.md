Microcosmos runs in two terminals, one for the sound engine and one for the hub.

## Start

Terminal 1, sound engine:

    sc/run.sh

Terminal 2, hub with live sensors:

    .venv/bin/python -m microcosmos_hub run

Control page: http://localhost:8765/

Start the engine first where possible. The hub reloads the current scene when SuperCollider's heartbeat comes back, so restarting the engine mid-session is safe, but starting it first saves a scene reload.

## Without hardware

Generate a synthetic session, then replay it into the hub:

    .venv/bin/python -m microcosmos_hub synth recordings/synthetic --duration 120
    .venv/bin/python -m microcosmos_hub run --replay recordings/synthetic --no-record

## Calibration

Calibrate from the control page, or start the hub with `--calibrate`. The phases, in order:

1. 30 s rest: stand still.
2. 10 s gentle, deliberate swaying.
3. 5 s maximal clench per arm.
4. 10 s of the two-arm trigger clench, performed three times.

Rest sets the floor; every other phase sets the ceiling. The swaying phase is what gives the quantity-of-motion and camera features a real scale.

The newest file in `calibration/` is loaded automatically.

## Control page

The page binds to 0.0.0.0, so it is reachable from anywhere on the LAN. That is fine at home but worth knowing in a venue.

The control page takes key presses while it has focus:

| Action | Keys |
|---|---|
| Next scene | right arrow, page down, `n` |
| Previous scene | left arrow, page up, `p` |
| Pause | space |

A USB pedal that sends page down and page up therefore works as a scene pedal. Click the page once so it has keyboard focus.

Also on the page:

| Control | What it does |
|---|---|
| Scene list | Click a scene to go to it |
| Volume, `[` and `]` | Master volume from 0 to 3; the hub resends it every 2 s |
| Presence gate, `g` | Sound fades in when the performer enters the camera's frame and out when they leave, in every scene whose set list entry asks for it |
| Flip arm height | Turns the arm height upside down, for a calibration made with the arms the other way |
| Armbands | Start and stop the bridge for each band; see below |

A calibration whose arm endpoints are almost equal falls back to 0.1 and 0.45, and a maximum of camera motion or muscle activity that caught no movement is dropped when the calibration is loaded, so that stillness is not stuck at 0.

## Hemisphere output

Set `device` and `"output": "hemisphere"` in `config/sc.json`, using the device name that `spikes/sc_6ch.scd` prints, and fill `config/speaker-hemisphere.json` with the real driver order and angles. See [[Hardware Spikes]] for the six-output check.

## The audio server

The sound engine is a JACK client. On a machine where PipeWire is the audio server, no JACK server has to be started: `sc/sc-env.sh` puts PipeWire's JACK library first, so `sc/run.sh` connects to PipeWire directly. Check which ports exist with `pw-jack jack_lsp`.

If the engine prints "Cannot connect to server socket" and then starts `jackdmp`, it has loaded the JACK library of jackd2 and is trying to start its own server, which fights PipeWire for the sound card. Stop it, run `pkill -x jackd`, and start again with `sc/run.sh`; a program started outside that script needs `pw-jack` in front.

The block size is PipeWire's quantum, 1024 samples by default, which is 21 ms at 48 kHz. For a performance, set it lower before starting the engine, for example `pw-metadata -n settings 0 clock.force-quantum 256`, and back to `0` afterwards.

## Connecting the armbands

Put the two Bluetooth addresses in `config/bands.local`, which is not in the repository:

    LEFT=<address of the left band>
    RIGHT=<address of the right band>

Then either run `bin/bands.sh` in a terminal (both bands; `bin/bands.sh left` or `right` for one; Ctrl-C stops them), or press the buttons under Armbands on the control page, which start and stop the same script for each side. The left band streams to UDP port 8841 and the right to 8842. A button turns from "bridge on" to highlighted when data arrive; allow about 10 seconds. Each bridge logs to `logs/band-<side>.log`. Only one bridge can hold a band, so stop any bridge started by hand before using the buttons.
