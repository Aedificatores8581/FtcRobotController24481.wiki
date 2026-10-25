# How our robot code is organized

Our code is split into small pieces. Each piece does one job, so you always know where to look and what to change.

## The big picture

```
OpMode (what the driver runs)
   |
   v
Robot  (owns all the subsystems)
   |
   +-- Drivetrain   (wheels)
   +-- Odometry     (where are we on the field?)
   +-- Launcher     (flywheel + feeder)
   +-- Intake       (picks up game pieces)
   +-- Vision       (Limelight camera)
```

- An **OpMode** is a program the driver starts on the Driver Station (TeleOp or Autonomous).
- The **Robot** class builds every subsystem and keeps them running.
- A **subsystem** controls one part of the robot.

## Where things live

All code is in `TeamCode/src/main/java/org/firstinspires/ftc/teamcode/`.

| Folder / file | What it is |
|---|---|
| `Robot.java` | Creates all subsystems. Calls their `init()`, `update()` and `stop()`. |
| `RobotConstants.java` | Hardware names, motor directions, fixed numbers. |
| `LauncherConfig.java` | Launcher numbers you can tune live from FTC Dashboard. |
| `subsystems/` | One file per robot part (Drivetrain, Launcher, and so on). |
| `control/` | Math helpers like PID. They never touch hardware. |
| `util/` | Small tools anyone can use (`MathUtil`, and so on). |
| `opmodes/teleop/` | The driver-controlled program (`MainTeleOp`). |
| `opmodes/auto/` | The autonomous program (`AutoMain`). |
| `opmodes/tests/` | Small programs for testing one thing (`MotorTest`). |

## Every subsystem has the same three methods

| Method | When it runs | What goes in it |
|---|---|---|
| `init()` | Once, when the driver presses INIT | Find motors and servos with the `hardwareMap`. Set directions. |
| `update()` | Over and over while the OpMode runs | Read sensors. Set motor power. Show telemetry. |
| `stop()` | Once, when the OpMode ends | Turn everything off. |

You never call these yourself. `Robot` calls them for you.

## What is the loop?

While a TeleOp is running, FTC calls `loop()` many times a second. Every time, we do two things:

1. Read the gamepad and tell the subsystems what to do (`robot.drive.drive(...)`).
2. Call `robot.update()` so every subsystem acts on it.

Because this repeats so fast, the robot reacts smoothly.

**Never use `sleep()` or a waiting loop inside `update()`.** The next tick can't start until this one ends, so the whole robot would freeze.

## Where do I put my code?

Inside your subsystem's class, in one of four places:

1. **Fields** at the top: things the subsystem remembers (motors, servos, numbers).
2. **`init()`**: set up hardware.
3. **`update()`**: do the work that must happen every loop.
4. **Your own methods** at the bottom: what other code calls, like `spinUp(rpm)` or `getTx()`.

Example, the Drivetrain:

- `drive(forward, strafe, turn)` only **saves** what the driver asked for.
- `update()` turns that into **motor power**.

## Rules

1. **OpModes don't talk to hardware.** They call `robot.something.method()`.
2. **Subsystems don't talk to each other.** The OpMode connects them (for example: aim, then shoot).
3. **No magic numbers.** Put numbers in `RobotConstants` or a `Config` file.
4. **Never block.** No `sleep()` and no `while` loops that wait in `update()`.
5. **Keep it simple.** If you can't explain it to a teammate in one minute, simplify it.

## Constants vs. Config

- `RobotConstants` holds numbers that **don't change** while the robot runs (names, directions).
- `LauncherConfig` holds numbers you **tune live** from a browser. See [FTC Dashboard Setup](FTC-Dashboard-Setup).

Edits made in Dashboard are lost when the robot restarts. When a number feels right, **write it into the file**.

## Telemetry and logging

See [Debugging, Logging, Telemetry Setup](Debugging,-Logging,-Telemetry-Setup). In short, use `telemetry.addData("Name", value)` in `update()`. `Robot` calls `telemetry.update()` once per loop, so subsystems never call it.

## If something doesn't start

When the robot is initialized, a subsystem whose hardware can't be found is skipped, and the Driver Station shows a **WARNING** line.

Check that the device name in the Driver Hub configuration matches the name in `RobotConstants` exactly.

## How to add a new subsystem

1. Create a file in `subsystems/` with `public class MyThing implements Subsystem`.
2. Add `init()`, `update()` and `stop()`.
3. Add the hardware name to `RobotConstants`.
4. In `Robot.java`, add a field, create it in the constructor, and add it to the `subsystems` array.
5. Call its methods from an OpMode.

## Glossary

- **Field**: a variable that belongs to a class.
- **Method**: a function that belongs to a class.
- **Subsystem**: one part of the robot with its own class.
- **OpMode**: a program the driver can start.
- **Telemetry**: numbers shown on the Driver Station screen.
- **PIDF**: settings that make a motor hold a target speed.
