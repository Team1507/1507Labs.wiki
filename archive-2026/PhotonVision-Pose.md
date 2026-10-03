> 🗄️ **Archived (2026).** This page describes 2026 RoboRIO code, saved at tag [`labs-2026-final`](https://github.com/Team1507/1507Labs/tree/labs-2026-final). It uses 2026 APIs and does not match current 1507Labs or 1507Base code. See [[Archive (2026)|Archive-2026]] for what carried over to 2027.

**Navigation:**  
➡️ [[Overview — PhotonVision|PhotonVision-Overview]]  
➡️ [[Quick Start Guide|PhotonVision-Quick-Start]]  
➡️ [[Integration Guide|PhotonVision-Integration]]

# **Pose Estimation & Field Localization**
### *How PhotonVision Computes Robot Pose and Anchors Odometry to the Field*

---

# **What Pose Estimation Means**
Pose estimation is the process of determining the robot’s **position (X/Y)** and **orientation (heading)** on the field. PhotonVision uses AprilTags placed around the field to compute a **field‑relative pose**, which is then fused with odometry to maintain accurate localization throughout a match.

In simple terms:

> **Odometry tells the robot how it *thinks* it moved.  
> PhotonVision tells the robot where it *actually is*.**

Combining both gives you a localization system that is fast, stable, and drift‑free.

---

# **How PhotonVision Computes Pose**
PhotonVision performs several steps every time the camera sees AprilTags:

1. **Detect Tags**  
   The camera identifies AprilTags in the image and extracts their pixel positions.

2. **Solve Camera‑to‑Tag Geometry**  
   Using the known size and orientation of each tag, PhotonVision computes:
   - Distance to the tag  
   - Yaw and pitch  
   - 3D transform from camera → tag  

3. **Use the Field Layout**  
   Because the field’s AprilTag positions are known, PhotonVision can invert the transform to compute:
   - Tag → camera  
   - Camera → robot  
   - Robot → field  

4. **Produce a Field‑Relative Pose**  
   The final output is a `Pose2d` representing the robot’s position and heading on the field.

5. **Timestamp the Measurement**  
   Each pose includes a timestamp so the robot can compensate for camera latency.

This pose is then passed to your robot code for fusion with odometry.

---

# **Single‑Tag vs Multi‑Tag Solving**
PhotonVision supports two solving modes:

### **Single‑Tag SolvePnP**
- Uses one tag  
- Works at long distances  
- Less accurate  
- More sensitive to noise and angle  

### **Multi‑Tag SolvePnP (Recommended)**
- Uses all visible tags  
- Much more stable  
- Lower ambiguity  
- Better for autonomous and path following  

Your subsystem uses **LOWEST_AMBIGUITY**, which automatically selects the best multi‑tag solution available.

---

# **How Vision Fuses with Odometry**
Your robot uses WPILib’s `SwerveDrivePoseEstimator`, which blends:

- **Wheel odometry** (fast, smooth)  
- **Gyro heading** (stable)  
- **PhotonVision pose measurements** (absolute)  

The estimator uses a Kalman filter to weight each source based on its uncertainty. Vision measurements:

- Correct long‑term drift  
- Snap the robot back to the correct field position  
- Improve autonomous consistency  
- Allow accurate repositioning even if the robot starts slightly misaligned  

This fusion happens automatically in your `VisionSystem` base class.

---

# **Pose Validity & Freshness**
Not all vision frames are equal. Your system checks:

- **Pose validity** — PhotonVision must produce a usable estimate  
- **Pose freshness** — measurements older than 0.25s are ignored  
- **Ambiguity** — multi‑tag solves are preferred  
- **Tag count** — more tags = more reliable pose  

This prevents:
- Flicker  
- Bad solves  
- Stale data  
- Sudden jumps  

Only high‑quality poses are fused into the drivetrain.

---

# **How the Robot Uses Field‑Relative Pose**
Once the robot knows where it is on the field, it can:

- Start autonomous from any reasonable placement  
- Follow paths with higher accuracy  
- Drive to field coordinates  
- Auto‑align to scoring locations  
- Maintain consistent behavior across matches  

This is a major upgrade over “dead‑reckoning” odometry alone.

---

# **When Pose Estimation Is Most Useful**
PhotonVision‑based localization is especially valuable when:

- Starting autonomous routines  
- Driving long distances  
- Recovering from collisions or defense  
- Aligning to field elements  
- Running multi‑step autos  
- Debugging robot movement in AdvantageScope  

It is one of the most impactful upgrades you can add to a modern FRC robot.

---

# **Where to Go Next**
➡️ [[Integration Guide|PhotonVision-Integration]]  
Learn how the VisionSystem and PhotonVisionSubsystem work together in code.

➡️ [[Debugging & Tuning|PhotonVision-Debugging]]  
Troubleshoot tag visibility, latency, and pose accuracy.