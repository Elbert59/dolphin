# Android PlayStation Modern Controller Skin

Status: implementation branch created; first milestone is input-path isolation and layout integration.

## Target

Add an optional PlayStation-style modern touch layout for emulated Wii Remote + Nunchuk. Keep the existing Wii, Nunchuk, Classic Controller, and GameCube overlays available. Do not change emulation-core behavior or native control IDs.

## Confirmed runtime configuration

The target device configuration was checked in Dolphin:
- Wii Remote 1: Emulated Wii Remote
- Extension: Nunchuk
- Attach MotionPlus: enabled

## Existing Android implementation

- `InputOverlay.kt` owns drawing, overlay construction, touch dispatch, and controller registration.
- `InputOverlayDrawableJoystick.kt` already tracks a pointer ID and writes normalized X/Y values to a pair of control IDs.
- `InputOverlayPointer.kt` converts touchscreen coordinates to Wii IR axes.
- Nunchuk controls are already registered by `addNunchukOverlayControls`; the Nunchuk stick uses `NUNCHUK_STICK_X/Y`.
- The selected overlay type is derived from the emulated Wii Remote attachment in `configuredControllerType`.

## Audit findings to address before visual rollout

1. D-pad movement currently derives its pointer index from the event action index (or index 0 for move events). It should resolve the D-pad's own tracked pointer ID during move events.
2. IR pointer handling is coupled to the per-event `pressed` flag in `InputOverlay.onTouch`. This needs explicit ownership rules so a button press does not steal or reset an already-active aim pointer.
3. The existing joystick drawable writes arbitrary configured control axes. The right-stick-to-IR behavior needs a dedicated, tested mapping path; it must not be wired to unrelated Nunchuk or Classic Controller axes.
4. The current opacity setting is global. The new skin should have a separate opacity preference/default rather than changing the existing Wii/GC overlay appearance.

## Planned PlayStation layout

- Left stick: Nunchuk stick X/Y.
- Right stick: Wii Remote IR X/Y (dedicated IR-stick input path).
- Touch aim: remains available as an alternative to right-stick aim.
- Face buttons, D-pad, shoulder buttons, Options, and Share: map only after checking Resident Evil 4 Wii's actual input profile and confirming the relevant Wii Remote actions.
- PlayStation symbols are presentation only; the emulated controller remains Wii Remote + Nunchuk.

## Compatibility and safety constraints

- Keep changes within Android overlay/UI code and Android resources.
- Preserve existing layouts and physical controller mappings.
- Preserve portrait and landscape layouts.
- Support simultaneous pointer IDs for independent controls.
- Do not change native core code or existing control ID definitions.
- Retain GPL-2.0-or-later headers and compatible asset licensing.
- Do not claim build/device validation until CI and on-device tests have actually run.

## Validation checklist

- [ ] Existing Wii Remote + Nunchuk overlay unchanged when new skin is not selected.
- [ ] Left stick sends Nunchuk X/Y.
- [ ] Right stick sends normalized IR X/Y.
- [ ] Touch aim and right-stick aim do not fight each other.
- [ ] Buttons, D-pad, and both sticks work with simultaneous fingers.
- [ ] Portrait and landscape layouts render and remain editable.
- [ ] Existing Wii/GC overlays and physical controllers remain functional.
- [ ] Android CI builds and produces a signed/aligned debug APK.
- [ ] On-device Resident Evil 4 Wii test confirms controls and stability.
