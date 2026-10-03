> 🗄️ **Archived (2026).** This page describes 2026 RoboRIO code, saved at tag [`labs-2026-final`](https://github.com/Team1507/1507Labs/tree/labs-2026-final). It uses 2026 APIs and does not match current 1507Labs or 1507Base code. See [[Archive (2026)|Archive-2026]] for what carried over to 2027.

**Navigation:**  
➡️ [[Quick Start Guide|PhotonVision-Quick-Start]]  
➡️ [[Integration Guide|PhotonVision-Integration]]  
➡️ [[Debugging & Tuning|PhotonVision-Debugging]]

# **PhotonVision — Overview**
### *Field‑Relative Localization Using AprilTags and Real‑Time Pose Estimation*

---

# **What Is PhotonVision?**
**PhotonVision** is a vision processing system that uses cameras and AprilTags to determine the robot’s position on the field. By detecting known field markers and solving the robot’s pose relative to them, PhotonVision provides **absolute field‑relative localization** that complements odometry and gyro data.

Instead of relying solely on wheel encoders—which drift over time—PhotonVision gives the robot a way to **re‑anchor itself** to the field with high accuracy. This enables more reliable autonomous routines, smoother path following, and consistent robot behavior regardless of starting alignment.

---

# **Why This System Exists**
Odometry alone is not enough for accurate localization because:

- Wheels slip during acceleration or defense  
- Small encoder errors accumulate over time  
- Gyro drift slowly degrades heading accuracy  
- Autonomous routines depend on precise starting positions  
- Human alignment on the field is never perfect  

PhotonVision solves these problems by providing:

- **Absolute field‑relative pose estimates**  
- **Multi‑tag detection** for improved accuracy  
- **Low‑latency pose estimation**  
- **Automatic correction of odometry drift**  
- **Consistent localization even with imperfect robot placement**  

This transforms localization from “best guess” to a **robust, sensor‑fused system**.

---

# **How It Works (High‑Level)**
PhotonVision performs a series of steps every time the camera sees AprilTags:

1. **Detect AprilTags** — identify tag IDs and their pixel positions  
2. **Estimate Camera‑to‑Tag Geometry** — compute yaw, pitch, and distance  
3. **Solve Robot Pose** — use the known field layout to determine robot position  
4. **Timestamp the Measurement** — align vision data with robot motion  
5. **Feed Pose to the Robot** — update the drivetrain’s pose estimator  

During this process, PhotonVision provides:

- Tag count  
- Tag ambiguity  
- Estimated robot pose  
- Measurement timestamp  
- Per‑tag diagnostics (yaw, pitch, area)  

The robot then fuses this information with odometry to maintain an accurate, drift‑free pose.

---

# **What PhotonVision Produces**
Each valid frame produces a **field‑relative pose estimate**, including:

- Robot X/Y position  
- Robot heading  
- Pose ambiguity  
- Timestamp for latency compensation  

These measurements are fed into the drivetrain’s pose estimator, allowing the robot to:

- Correct drift  
- Maintain accurate field position  
- Execute autonomous paths reliably  
- Recover from misalignment or collisions  

---

# **When You Should Use It**
PhotonVision is useful whenever the robot needs to know where it is on the field:

- **Autonomous routines** that require precise starting alignment  
- **Path following** with RRT, PathPlanner, or QuestNav  
- **Teleop features** like auto‑aiming or assisted driving  
- **Drift correction** during long matches  
- **Debugging robot movement** with accurate field visualization  

It is especially valuable early in the season when autonomous paths are being developed and tuned.

---

# **What You Need Before Using It**
To use PhotonVision effectively, your robot must have:

- A properly mounted camera with a known transform  
- A calibrated AprilTag layout (provided by FIRST)  
- A drivetrain pose estimator (WPILib SwervePoseEstimator or similar)  
- Reasonable lighting and tag visibility  
- A stable network connection to the coprocessor  

The Quick Start Guide provides setup steps, calibration instructions, and integration details.

---

# **Who This System Is For**
PhotonVision is designed for:

- **Students** learning localization and vision processing  
- **Programmers** integrating advanced autonomous features  
- **Drive team members** who want consistent robot behavior  
- **Mentors** building reliable, reusable robot architectures  
- **Teams** aiming for high‑accuracy autonomous routines  

---

# **Where to Go Next**
➡️ [[Quick Start Guide|PhotonVision-Quick-Start]]  
Learn how to configure the camera, set up pipelines, and verify tag detection.

➡️ [[Integration Guide|PhotonVision-Integration]]  
See how to connect PhotonVision to the VisionSystem and drivetrain estimator.

➡️ [[Debugging & Tuning|PhotonVision-Debugging]]  
Troubleshoot tag detection, latency, and pose accuracy.