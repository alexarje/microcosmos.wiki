What is built, and what is not yet done. Last updated 2026-09-16.

## Done

The hub and the SuperCollider engine are complete, with eight scenes, a control page, calibration, session logging and replay, and tests on both sides (see [[Development]]). The core implementation followed the [Implementation Plan](https://github.com/alexarje/microcosmos/blob/main/plans/implementation-plan.md).

## Not yet done

- Camera pose landmarks.
- The projected visuals.
- The Mind Monitor OSC fallback for the Muse.
- The [[Hardware Spikes]].
- Calibration of real EMG/IMU scales: the thresholds shipped here were all set on synthetic data, not a real body.

Also missing, from the feature list and layer list in the [[Design]] page:

- `/arm/<side>/imu/quat`: the quaternion is read from the band but not published; only tilt, heading and QoM are.
- `/hub/scene/name`, `/hub/scene/index` and `/hub/scene/elapsed`: only `/hub/scene/progress` reaches the feature bus. The rest is on the control page's WebSocket state.
- `/body/still_time` is published in raw seconds, not also normalised over 0 to 300 s as the design asks.
- The `MassSpring` layer of design section 7. `PendulumChain` covers the physical-system paradigm for now.
- The IMU spike threshold is set on synthetic data and needs a pass on real accelerometer units before it can be trusted.
