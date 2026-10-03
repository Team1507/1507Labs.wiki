> 🗄️ **Archived (2026).** This page describes 2026 RoboRIO code, saved at tag [`labs-2026-final`](https://github.com/Team1507/1507Labs/tree/labs-2026-final). It uses 2026 APIs and does not match current 1507Labs or 1507Base code. See [[Archive (2026)|Archive-2026]] for what carried over to 2027.

**Navigation:**  
➡️ [[Overview — PhotonVision|PhotonVision-Overview]]  
➡️ [[Integration Guide|PhotonVision-Integration]]  
➡️ [[Debugging & Tuning|PhotonVision-Debugging]]

# **PhotonVision — Quick Start Guide**
### *Getting AprilTag‑Based Localization Running on Your Robot*

---

# **What This Guide Covers**
This Quick Start Guide walks you through the essential steps required to get PhotonVision providing **field‑relative robot poses** to your drivetrain. It focuses on:

- Setting up the camera and PhotonVision UI  
- Configuring AprilTag pipelines  
- Integrating the `PhotonVisionSubsystem`  
- Feeding vision measurements into the drivetrain pose estimator  
- Verifying that localization is working on the field  

This guide assumes you are using the **VisionSystem base class** and the **PhotonVisionSubsystem** implementation we developed.

---

# **1. Hardware & Software Setup**
Before writing any robot code, make sure the following are ready:

### **Hardware**
- A supported USB or global‑shutter camera  
- A coprocessor running PhotonVision (Pi, Orange Pi, Limelight 3, etc.)  
- A stable mount with a known camera‑to‑robot transform  
- Adequate lighting and unobstructed view of AprilTags  

### **Software**
- PhotonVision installed and accessible on the network  
- WPILib project with:
  - `VisionSystem` base class  
  - `PhotonVisionSubsystem`  
  - A drivetrain using `SwerveDrivePoseEstimator` or similar  

---

# **2. Configure PhotonVision**
Open the PhotonVision web dashboard and configure:

### **Camera Settings**
- Set exposure low enough to avoid tag washout  
- Enable driver mode toggle if needed  
- Verify the camera stream is stable  

### **AprilTag Pipeline**
- Create a new pipeline of type **AprilTag**  
- Select the correct **2025 field layout**  
- Enter the **camera‑to‑robot transform** (position + rotation)  
- Enable multi‑tag solving  
- Save and test detection  

You should see:
- Tag outlines  
- Tag IDs  
- 3D pose estimates  
- Latency values  

---

# **3. Add the PhotonVisionSubsystem**
In your robot code, instantiate the subsystem:

```java
photonVisionSubsystem = new PhotonVisionSubsystem(
    drivetrain,
    telemetry,
    "YourCameraName"
);
```

Make sure `"YourCameraName"` matches the name configured in PhotonVision.

Add it to `RobotContainer` so it is constructed at startup.

---

# **4. How Pose Updates Work**
You do **not** call PhotonVision directly.

Instead:

1. `VisionSystem.periodic()` runs every loop  
2. It calls `PhotonVisionSubsystem.update()`  
3. If PhotonVision produces a pose, `acceptPose()` stores it  
4. `addVisionMeasurementToDrivetrain()` injects it into the estimator  
5. The drivetrain pose is corrected automatically  

This means:
- No manual polling  
- No threading  
- No race conditions  
- Vision fusion happens continuously  

---

# **5. Verifying Vision Is Working**
Deploy code and open SmartDashboard or AdvantageScope.

You should see:

### **PhotonVision Diagnostics**
- `PhotonVision/HasTarget`  
- `PhotonVision/TagCount`  
- `PhotonVision/BestAmbiguity`  
- `PhotonVision/PoseEstimated`  

### **Robot Pose**
- Field‑relative X/Y  
- Heading  
- Pose trace in AdvantageScope  

Move the robot or show it different tags — the pose should update smoothly.

---

# **6. Using Vision in Autonomous**
Once vision is fused into the drivetrain estimator:

- The robot starts auto knowing its exact field position  
- Small placement errors no longer break autonomous paths  
- Long autos remain accurate because drift is corrected  
- Path following (QuestNav, RRT, PathPlanner) becomes more reliable  

No special code is needed — the estimator handles everything.

---

# **7. Optional: Manual Hard Reset**
If you want a driver button to **snap** the robot to the last known vision pose:

```java
joystick.y().onTrue(
    Commands.runOnce(photonVisionSubsystem::resetDrivetrainToVisionPose)
);
```

This is useful for testing or emergency recovery.

---

# **8. What’s Next**
➡️ [[Integration Guide|PhotonVision-Integration]]  
Learn how the VisionSystem architecture works and how to extend it.

➡️ [[Debugging & Tuning|PhotonVision-Debugging]]  
Troubleshoot tag detection, latency, and pose accuracy.