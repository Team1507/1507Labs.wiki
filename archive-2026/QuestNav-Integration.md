> 🗄️ **Archived (2026).** This page describes 2026 RoboRIO code, saved at tag [`labs-2026-final`](https://github.com/Team1507/1507Labs/tree/labs-2026-final). It uses 2026 APIs and does not match current 1507Labs or 1507Base code. See [[Archive (2026)|Archive-2026]] for what carried over to 2027.

# **🧭 QuestNav — Integrating with RobotContainer**

**Navigation:**  
➡️ [[What Is QuestNav|QuestNav-Overview]]  
➡️ [[Architecture|QuestNav-Architecture]]  
➡️ [[Example Autonomous Routines|QuestNav-Examples]]  

# **Integrating QuestNav with RobotContainer**
### *Connecting the QuestNav navigation layer to your drivetrain and command system*

---

# **Overview**
Integrating QuestNav into your robot project is straightforward thanks to its modular architecture.  
QuestNav plugs into your robot in three main places:

- **RobotContainer** — where the subsystem is instantiated and commands are bound  
- **VisionSystem** — where QuestNav poses are fused into the drivetrain estimator  
- **Autonomous Commands** — where navigation nodes are used to move the robot  

This page walks through each step so your robot can begin using QuestNav for field‑aware navigation.

---

# **1. Instantiate QuestNavSubsystem**
QuestNav is exposed to the robot through the `QuestNavSubsystem`, which extends your shared `VisionSystem` base class.

In `RobotContainer.java`:

```java
public final QuestNavSubsystem questNavSubsystem =
    new QuestNavSubsystem(drivetrain, logger);
```

This gives QuestNav:

- Access to the drivetrain  
- Access to your telemetry logger  
- Automatic periodic updates  
- Automatic pose fusion  
- A consistent API shared with PhotonVision  

Once instantiated, QuestNav begins reading pose frames from the Quest device immediately.

---

# **2. VisionSystem Handles Pose Fusion Automatically**
Because `QuestNavSubsystem` extends `VisionSystem`, it inherits the entire pose lifecycle:

- `update()` — read Quest frames  
- `acceptPose()` — store a valid pose  
- `invalidatePose()` — mark pose invalid  
- `addVisionMeasurementToDrivetrain()` — fuse into estimator  
- `publishTelemetry()` — send to AdvantageScope  

You do **not** need to manually fuse QuestNav poses.  
The base class handles it automatically:

```java
@Override
public final void periodic() {
    update();
    addVisionMeasurementToDrivetrain();
    publishTelemetry();
}
```

This ensures QuestNav behaves exactly like PhotonVision or any other vision source.

---

# **3. Bind QuestNav Actions to Controller Buttons**
QuestNav exposes several useful actions that can be bound to controller buttons.

### **Reset drivetrain pose to QuestNav**
```java
joystick.y().onTrue(
    Commands.runOnce(questNavSubsystem::resetDrivetrainToVisionPose)
);
```

### **Force‑fuse the latest QuestNav pose**
```java
joystick.x().onTrue(
    Commands.runOnce(questNavSubsystem::addVisionMeasurementToDrivetrain)
);
```

### **Check connection state**
```java
SmartDashboard.putBoolean("QuestNav Connected", questNavSubsystem.isConnected());
```

These bindings make QuestNav easy to test and debug during development.

---

# **4. Using QuestNav in Autonomous Commands**
QuestNav is designed to work seamlessly with your existing autonomous motion commands:

- `CmdMoveToPose`  
- `CmdMoveTrajectory`  
- `CmdMoveRRT`  

Each of these commands accepts a `Pose2d` target.  
QuestNav provides those targets through named navigation nodes.

Example:

```java
Pose2d target = questNav.getNode("REEF_FRONT_LEFT");
return new CmdMoveToPose(drivetrain, target);
```

Or using RRT:

```java
joystick.a().onTrue(
    new CmdMoveRRT(drivetrain, questNav.getNode("SOURCE_LEFT"))
);
```

This makes autonomous routines readable and easy to modify.

---

# **5. Integrating QuestNav with Other Vision Systems**
Because QuestNav uses the shared `VisionSystem` base class, it fuses cleanly alongside:

- PhotonVision  
- Limelight  
- AprilTag cameras  
- Custom vision pipelines  

Your drivetrain estimator receives multiple vision sources, each with its own standard deviation tuning.

Example fusion line inside `QuestNavSubsystem`:

```java
drivetrain.addVisionMeasurement(
    latestPose,
    questFrame.dataTimestamp(),
    QUESTNAV_STD_DEVS
);
```

This allows:

- Multi‑sensor fusion  
- Redundant tracking  
- More stable odometry  
- Better autonomous accuracy  

QuestNav becomes one of several vision contributors to your robot’s pose.

---

# **6. Telemetry and Debugging**
QuestNav publishes telemetry automatically through the `Telemetry` class:

- Latest QuestNav pose  
- Tracking state  
- Battery percentage  
- App timestamp  
- Pose freshness  

These appear in AdvantageScope under a dedicated topic:

```
/Vision/QuestNavSubsystem
```

This makes it easy to:

- Verify tracking  
- Compare QuestNav vs PhotonVision  
- Debug pose jumps  
- Validate field alignment  

---

# **7. Putting It All Together**
Once integrated, QuestNav provides:

- A reliable pose source  
- A clean navigation API  
- Automatic drivetrain fusion  
- Easy controller bindings  
- Readable autonomous routines  

Your robot becomes field‑aware, node‑driven, and ready for advanced autonomous behaviors.

---

# **Where to Go Next**
➡️ [[Example Autonomous Routines|QuestNav-Examples]]  
See how QuestNav nodes are used to build real autonomous paths.