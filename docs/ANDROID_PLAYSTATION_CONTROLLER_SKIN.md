# Android Controller Skin System

Status: implementation branch active; architecture and input-path audit in progress.

## Goal

Add a user-selectable Android touch-control appearance:
- Wii: retain the original Dolphin overlay and behavior.
- PlayStation: modern layout using triangle, circle, cross, and square labels.
- Xbox: modern layout using A, B, X, and Y labels.

The selected skin changes presentation and touch layout only. It must not silently change the emulated device type or native control IDs. A Wii game configured for Emulated Wii Remote + Nunchuk continues to receive Wii Remote + Nunchuk inputs regardless of whether the user chooses Wii, PlayStation, or Xbox artwork.

## Confirmed target-game setup

The user verified in Dolphin:
- Wii Remote 1: Emulated Wii Remote
- Extension: Nunchuk
- Attach MotionPlus: enabled

## Existing Android input architecture

- `InputOverlay.kt` owns overlay construction, drawing, touch dispatch, and emulated controller registration.
- Existing layout paths cover GameCube, Wii Remote, Wii Remote + Nunchuk, and Wii Classic.
- `InputOverlayDrawableButton.kt`, `InputOverlayDrawableDpad.kt`, and `InputOverlayDrawableJoystick.kt` provide reusable touch controls.
- `InputOverlayDrawableJoystick.kt` tracks a pointer ID and writes normalized X/Y values to configured control IDs.
- `InputOverlayPointer.kt` converts touchscreen input into Wii IR axes.
- The Nunchuk stick already maps to `NUNCHUK_STICK_X/Y`.
- Existing control opacity is a global Dolphin setting; new per-skin opacity must not change the legacy Wii/GC appearance.

## Input-path audit findings

1. The D-pad must consistently resolve its own active pointer ID during move events. Pointer indices can change when another finger is added or lifted.
2. IR pointer handling must not be gated by whether an unrelated button or joystick was pressed during the same event. Aim ownership needs explicit pointer tracking.
3. Right-stick-to-IR is not a native right-stick control for Wii Remote + Nunchuk. It requires a dedicated conversion path into Wii IR coordinates and must coexist predictably with touch aim.
4. Button, D-pad, and joystick dispatch must not let one pointer claim another control's touch.
5. Controller skin selection must be independent from the emulated extension. Wii, PlayStation, and Xbox are visual profiles, not different emulated hardware types.

## Proposed architecture

### 1. Skin preference
Introduce a persistent Android preference with three stable values: `wii`, `playstation`, and `xbox`. Default to `wii` so existing users retain the current interface. Keep the preference separate from the emulated controller/extension selection.

### 2. Shared semantic layout
Define semantic touch actions (face south/east/west/north, shoulders, triggers, menu, view/share, d-pad, left stick, right stick, and aim). Skin profiles provide labels/artwork and layout geometry; the active emulated controller profile resolves semantic actions to valid Wii/GC controls. Do not hard-code a PlayStation/Xbox label as a different native action.

### 3. Game-aware mapping
For Wii Remote + Nunchuk, map only actions verified against the game's actual Wii input profile. Initial known axes:
- Left stick -> Nunchuk X/Y.
- Aim touch -> Wii Remote IR X/Y.
- Optional right stick -> a dedicated IR conversion path, subject to testing.

Face/shoulder/menu mappings remain pending game-profile verification. MotionPlus and motion/shake actions must not be guessed.

### 4. Independent preferences
Keep skin choice, skin-specific opacity, scale, and layout positions independent from the existing global Wii/GC preferences. Preserve existing settings as the default Wii profile.

### 5. Multitouch ownership
Track active pointer IDs per control. Define clear ownership and release behavior for buttons, D-pad, left/right sticks, and touch aim. Test simultaneous interactions before enabling the new skins by default.

## Compatibility constraints

- Android UI/resources only; no native emulation-core changes without a separately justified and validated need.
- Preserve the original Wii, Nunchuk, Classic Controller, and GameCube layouts.
- Preserve physical controller mappings.
- Support portrait and landscape.
- Keep GPL-2.0-or-later headers and verify licenses for any added artwork.
- No build or device-test claim until the relevant CI/device test actually runs.

## Milestones

1. Complete input dispatch and preference/settings audit.
2. Implement the skin preference with Wii as the backwards-compatible default.
3. Build a shared semantic control model and keep existing Wii artwork/behavior intact.
4. Add PlayStation and Xbox modern presentation profiles.
5. Implement independent multitouch aim and optional right-stick-to-IR.
6. Add layout/opacity customization without changing legacy settings.
7. Run Android CI and test all three skins, both orientations, simultaneous touches, and the Resident Evil 4 Wii profile on-device.

## Validation checklist

- [ ] Wii remains the default and behaves exactly as before.
- [ ] PlayStation and Xbox change only the visual profile and approved semantic mapping.
- [ ] Resident Evil 4 Wii inputs are mapped from verified game behavior.
- [ ] Left stick sends Nunchuk X/Y.
- [ ] Touch aim and right-stick aim have deterministic ownership.
- [ ] Buttons, D-pad, and sticks work simultaneously.
- [ ] Portrait and landscape layouts render and remain editable.
- [ ] Existing Wii/GC overlays and physical controllers remain functional.
- [ ] Android CI succeeds.
- [ ] On-device tests confirm control behavior and stability.
