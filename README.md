# VESC QML Motor Control Panel
Custom QML GUI and logic for precise current-based acceleration and braking using
Flipsky 75/200 Pro V2 (VESC-based ESC) and MP80100 outrunner motor.

## ✅ Features
- Forward-only current control
- Acceleration over 0.1–13 mechanical revolutions (constant current mode)
- Braking over 0.1–3 mechanical revolutions (constant current)
- ±3° final-stop accuracy using hall-based mechanical turns
- 7 pole-pair motor model (14 magnets)
- 10 ms control loop (high responsiveness)
- Live telemetry:
  - ERPM, current, voltage, MOSFET temperature, fault state
  - Mechanical turns
  - Touch counter (full rotations)
- Safety envelope (LVC, HVC, temp trip, fault trip)
- Soft current ramp (prevents spikes)

## ✅ Hardware
- Motor: MP80100 Outrunner (50–180 KV, 7 pole-pairs)
- ESC: Flipsky 75/200 Pro V2 (VESC-based)
- Sensors: Hall (120°)
- Battery: 12S Li-Ion (20 Ah)

## ✅ File Structure
# Fehler-qml
