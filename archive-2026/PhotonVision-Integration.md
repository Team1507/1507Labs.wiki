> 🗄️ **Archived (2026).** This page describes 2026 RoboRIO code, saved at tag [`labs-2026-final`](https://github.com/Team1507/1507Labs/tree/labs-2026-final). It uses 2026 APIs and does not match current 1507Labs or 1507Base code. See [[Archive (2026)|Archive-2026]] for what carried over to 2027.

**Navigation:**  
➡️ [[Overview — PhotonVision|PhotonVision-Overview]]  
➡️ [[Quick Start Guide|PhotonVision-Quick-Start]]  
➡️ [[Pose Estimation & Field Localization|PhotonVision-Pose]]  
➡️ [[Debugging & Tuning|PhotonVision-Debugging]]

# **PhotonVision — Integration Guide**
### *Connecting PhotonVision to the VisionSystem and Drivetrain Pose Estimator*

---

# **Purpose of This Guide**
This guide explains how to integrate PhotonVision into your robot code using the **VisionSystem** architecture. It covers:

- How the `VisionSystem` base class works  
- How `PhotonVisionSubsystem` plugs into it  
- How pose data flows from PhotonVision → VisionSystem → drivetrain  
- How continuous vision fusion is performed  
- Optional manual reset behavior  

This guide assumes you have already reviewed the Overview and Quick Start pages.

---

# **1. Architecture Overview**
Your vision stack is built around three layers:

### **1. VisionSystem (Base Class)**  
Handles:
- Pose caching  
- Validity & freshness checks  
- Telemetry publishing  
- Feeding vision into the drivetrain estimator  

### **2. PhotonVisionSubsystem (Implementation)**  
Responsible for:
- Reading AprilTag detections  
- Running `PhotonPoseEstimator`  
- Calling `acceptPose()` or `invalidatePose()`  

### **3. Drivetrain Pose Estimator**  
Consumes:
- Wheel odometry  
- Gyro heading  
- Vision measurements  

This separation keeps the system clean, testable, and easy to extend.

---

# **2. Adding the Subsystem to RobotContainer**
Instantiate the subsystem in `RobotContainer`:

```java
photonVisionSubsystem = new PhotonVisionSubsystem(
    drivetrain,
    telemetry,
    "YourCameraName"
);
```

Make sure `"YourCameraName"` matches the name configured in PhotonVision.

No additional commands or schedulers are required — the subsystem updates automatically.

---

# **3. How VisionSystem Handles Pose Data**
The `VisionSystem` base class provides:

### **acceptPose(pose, timestamp)**  
Called by the subsystem when PhotonVision produces a valid estimate.

### **invalidatePose()**  
Called when no pose is available.

### **getLatestPose()**  
Returns a **valid & fresh** pose for fusion.

### **getLastKnownVisionPose()**  
Returns the **most recent pose ever accepted**, even if vision flickered.

### **addVisionMeasurementToDrivetrain()**  
Injects vision into the drivetrain estimator.

### **resetDrivetrainToVisionPose()**  
Hard‑resets the robot pose to the last known vision pose.

---

# **4. Continuous Vision Fusion**
The key integration step is that **vision fusion happens automatically**.

Inside `VisionSystem.periodic()`:

```java
@Override
public final void periodic() {
    update();                         // Subsystem computes pose
    addVisionMeasurementToDrivetrain(); // Inject into estimator
    publishTelemetry();               // Log pose for visualization
}
```

This ensures:
- Vision is fused every loop  
- Only valid, fresh poses are used  
- No manual polling is required  
- No race conditions occur  

Your drivetrain pose estimator receives vision measurements with proper timestamps for latency compensation.

---

# **5. PhotonVisionSubsystem.update()**
This method is called every loop and is responsible for:

1. Getting the latest PhotonVision result  
2. Publishing diagnostics  
3. Running the pose estimator  
4. Calling `acceptPose()` or `invalidatePose()`  

Example:

```java
var estimated = poseEstimator.update(result);

if (estimated.isEmpty()) {
    invalidatePose();
    return;
}

acceptPose(
    estimated.get().estimatedPose.toPose2d(),
    estimated.get().timestampSeconds
);
```

This is the only place where PhotonVision interacts with your code.

---

# **6. Drivetrain Integration**
Your drivetrain must use a pose estimator such as:

- `SwerveDrivePoseEstimator`
- `DifferentialDrivePoseEstimator`

Vision measurements are injected via:

```java
drivetrain.addVisionMeasurement(
    pose,
    timestamp,
    PHOTONVISION_STD_DEVS
);
```

The standard deviations determine how much the estimator trusts vision.

---

# **7. Optional: Manual Hard Reset**
If you want a driver button to snap the robot to the last known vision pose:

```java
joystick.y().onTrue(
    Commands.runOnce(photonVisionSubsystem::resetDrivetrainToVisionPose)
);
```

This is useful for testing or emergency recovery, but not required for normal operation.

---

# **8. Field Testing Checklist**
To confirm integration is correct:

- Robot pose updates when tags are visible  
- Pose remains stable when tags disappear  
- Drivetrain pose matches PhotonVision pose in AdvantageScope  
- Autonomous paths start accurately even with imperfect placement  
- No sudden jumps or flicker in pose  

If any issues appear, see the Debugging page.

---

# **Where to Go Next**
➡️ [[Debugging & Tuning|PhotonVision-Debugging]]  
Learn how to diagnose tag visibility, latency, and pose accuracy issues.