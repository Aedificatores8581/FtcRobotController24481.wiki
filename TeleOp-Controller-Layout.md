# TeleOp controller layout

Gamepad 1 controls everything in `MainTeleOp`. There's no gamepad 2 yet - if we split
controls later (e.g. a dedicated operator for launcher/intake), update this page.

## Driving

| Control | Does |
|---|---|
| Left stick | Drive forward/back and strafe left/right |
| Right stick | Turn |

## Launcher

| Control | Does |
|---|---|
| *(always on)* | Flywheel spins continuously at the tested RPM (`LauncherConfig.DEFAULT_RPM`) so it's always ready to feed |
| Right trigger (hold) | Feed a ball into the spinning flywheel |
| Left bumper (hold) | Run the flywheel **backward** to clear a stuck ball. Release it and the flywheel goes straight back to normal spin-up |

## Intake

| Control | Does |
|---|---|
| Right bumper (press) | Toggle the intake motor on/off |

## Vision / aiming

| Control | Does |
|---|---|
| Dpad left / right (hold) | Nudge the Limelight aim servo (pans/tilts the camera, separate from the drivetrain) |

## Telemetry

"Hive tipped" shows on the Driver Station / Dashboard - true when a Blue Audience
AprilTag is in view of the Limelight (see [Code Structure](Code-Structure) for how
`Vision` and the AprilTag ID ranges work).

## Not wired up yet

* Turn-the-robot-to-the-target aiming (`AimController`) - button mapping not decided
* Gamepad 2 - everything is still on gamepad 1

## Where this lives in code

`opmodes/teleop/MainTeleOp.java`. The header comment on that class is kept in sync
with this page - if you change a button mapping, update both.
