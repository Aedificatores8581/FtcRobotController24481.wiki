# Debugging your robot code: debugger, logging, and telemetry

Your robot did something weird. How do you find out why? You have three tools:

| Tool | What it does | Best for |
|---|---|---|
| **Telemetry** | Shows text on the Driver Station screen | Seeing live values while driving |
| **Logging** | Writes messages you read on your computer | Seeing what happened and when |
| **Debugger** | Pauses your code on a line you pick | Figuring out why one spot is wrong |

Start with telemetry. It's the quickest. Use the debugger when you're really stuck.

---

## 1. Telemetry: text on the Driver Station

Telemetry sends numbers and words from the robot to the Driver Station phone.

```java
telemetry.addData("Forward", forward);
telemetry.addData("Heading", "%.1f degrees", heading);
telemetry.update();
```

- `addData("Label", value)` adds one line. The first part is the label and the second is the value.
- `"%.1f"` means "show one number after the decimal point", so 3.14159 shows as 3.1.
- **`telemetry.update()` is required.** Nothing shows up without it.

Put it inside your `while (opModeIsActive())` loop and the numbers update live.

**Look at the real code:** open `TeleOpBasic.java` and find where it shows `Forward`, `Strafe` and `Turn`.

**Telemetry tips**
- You can only read it while the OpMode is running, and it's gone after you press STOP.
- Use `telemetry.addLine("Press A to reset")` for a line of text with no value.

---

## 2. Logging: messages saved on your computer

Telemetry disappears. Logging writes messages you can read afterward on your computer, with a time stamp.

We use `RobotLog`, which is built into the robot software:

```java
private static final String TAG = "MyOpMode";   // put this near the top of your class

RobotLog.ii(TAG, "Starting the routine");
RobotLog.ii(TAG, "driveForward(%.1f) power=%.2f", inches, power);
RobotLog.ee(TAG, "Something went wrong!");
```

- `TAG` is a label for your messages. Use a different one for each OpMode so you can find them later.
- The two letters are the **level**: how important the message is.

| Call | Level | Use it for |
|---|---|---|
| `RobotLog.dd` | Debug | Small details while you're fixing a bug |
| `RobotLog.ii` | Info | Normal events ("START pressed") |
| `RobotLog.ww` | Warning | Something looks wrong but still works |
| `RobotLog.ee` | Error | Something broke |

- `%.1f` and `%d` work like in telemetry, and fill in your numbers: `%.1f` for decimals, `%d` for whole numbers.

> **Don't log inside a fast loop.** Your `while` loop runs hundreds of times a second. Logging every pass buries the useful messages. Log once when something *happens*: a move starts, a move ends, a button is pressed.

**Look at the real code:** open `SimpleAuto.java`. It logs when each move starts and ends, including how far the robot actually traveled.

### How to read your logs

**In Android Studio:** open the **Logcat** window at the bottom. Type your tag (for example `SimpleAuto`) in the filter box.

**In a terminal, to save them to a file:**
```
adb logcat -s SimpleAuto > ~/robot_log.txt
```
The file `robot_log.txt` appears in your home folder.

You need your computer connected to the robot first (see the next section).

---

## 3. Connecting your computer to the robot

You need this for the debugger and for reading logs.

**Option A: USB cable.** Plug a USB-C cable from your computer into the Control Hub. In a terminal, run `adb devices`. The Control Hub should be on the list.

**Option B: Wi-Fi.**
1. Join the Control Hub's Wi-Fi network on your computer.
2. Run: `adb connect 192.168.43.1:5555`

Wi-Fi is nicer because the robot isn't tied to a cable.

---

## 4. The debugger: pause your code and look inside

A **breakpoint** is a spot where you tell the program, "Stop here so I can look around."

### Set it up
1. Connect to the robot (section 3).
2. Open the file you want to look at, like `SimpleAuto.java`.
3. Click in the gray strip just left of a line number. A **red dot** appears. That's your breakpoint.
4. In Android Studio's toolbar, pick the **TeamCode** configuration and your Control Hub.
5. Click the **bug icon** (Debug), *not* the green triangle (Run).
6. On the Driver Station, pick your OpMode and run it.

When the code reaches your red dot, it **pauses**. The line turns blue and the **Debug** panel shows every variable and its current value.

### Controls

| Button | What it does |
|---|---|
| **Resume** (green arrow) | Keep running until the next breakpoint |
| **Step Over** | Run this one line, then pause again |
| **Step Into** | Jump inside the method on this line |
| **Stop** (red square) | End debugging |

### Try this
In `SimpleAuto.java`, put a breakpoint on the line `double traveled = Math.hypot(dx, dy);` inside `waitForDistance`. Run the OpMode. When it pauses, look at `dx`, `dy` and `traveled` in the Debug panel. Press **Resume** a few times and watch them grow.

### Debugger safety rules
- **Keep the robot on blocks (wheels off the ground) when you debug.** When code pauses, the motors keep their last power and the robot can keep rolling.
- Pausing can make the Driver Station show a timeout or disconnect. That's normal. Just press **Resume** or **Stop**.
- Pausing changes how timing-sensitive code behaves, like odometry loops or turning. For those, use logging.

---

## Which tool should I use?

- "I want to see the sensor value while I drive": **Telemetry**
- "I want to know what happened during that whole autonomous run": **Logging**
- "This one line gives the wrong answer and I don't know why": **Debugger**
- "My robot does something different every time": **Logging**. A debugger pause can hide the problem.

## Quick checklist when something is wrong
1. Does the OpMode show up on the Driver Station? Check for typos in the `@TeleOp` or `@Autonomous` line.
2. Is every hardware name spelled exactly like it is in the robot configuration? Check `RobotConstants.java`.
3. Add telemetry for the value you don't trust.
4. Add a log line when the thing *should* have happened.
5. Still stuck? Put a breakpoint there and look.
