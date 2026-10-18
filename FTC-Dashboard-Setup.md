# FTC Dashboard setup

FTC Dashboard shows your robot's telemetry and graphs in a web browser. It also lets you change variables live, without re-deploying code.

## 1. Check Gradle (one time per project)

In `build.dependencies.gradle`, confirm both of these exist, then click **Sync Project with Gradle Files** in Android Studio:

```groovy
repositories {
    maven { url = 'https://maven.brott.dev/' }
}

dependencies {
    implementation 'com.acmerobotics.dashboard:dashboard:0.6.0'
}
```

## 2. Send telemetry to the Dashboard

Add these imports to your OpMode:

```java
import com.acmerobotics.dashboard.FtcDashboard;
import com.acmerobotics.dashboard.telemetry.MultipleTelemetry;
```

Then add this line at the top of `runOpMode()`:

```java
telemetry = new MultipleTelemetry(telemetry, FtcDashboard.getInstance().getTelemetry());
```

Now every `telemetry.addData(...)` and `telemetry.update()` shows on both the Driver Station and the Dashboard.

## 3. Deploy and connect

1. Click **Run** in Android Studio to deploy your code to the Control Hub.
2. Join the Control Hub's Wi-Fi network from your computer. The default password is `password` unless your team changed it.
3. On the Driver Station, select your OpMode and press **INIT**.
4. In a browser, open **http://192.168.43.1:8080/dash/**

> **Tip:** Keep the trailing `/` in the URL.

## 4. What you can do

| Panel | What it does |
|---|---|
| **Telemetry** | Shows live values from your code. |
| **Graph** | Plots numeric telemetry values over time. Pick which values to plot in the UI. |
| **Config** | Changes variables live while the robot runs (see below). |
| **Field view** | Shows the field. Your robot appears only if you draw it in code with a `TelemetryPacket`. |

### Tuning variables live (Config panel)

Put `@Config` above the class, and declare the variables as `public static` and **not** `final`:

```java
@Config
@TeleOp(name = "My OpMode")
public class MyOpMode extends OpMode {
    public static double speed = 0.5;   // appears in the Config panel
    ...
}
```

Changes made in the Dashboard last until the app restarts. Copy the final values back into your code to keep them.
