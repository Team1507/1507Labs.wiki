> 🗄️ **Archived (2026).** This page describes 2026 RoboRIO code, saved at tag [`labs-2026-final`](https://github.com/Team1507/1507Labs/tree/labs-2026-final). It uses 2026 APIs and does not match current 1507Labs or 1507Base code. See [[Archive (2026)|Archive-2026]] for what carried over to 2027.

# **🧭 QuestNav — Architecture**

**Navigation:**  
➡️ [[What Is QuestNav|QuestNav-Overview]]  
➡️ [[Integrating with RobotContainer|QuestNav-Integration]]  
➡️ [[Example Autonomous Routines|QuestNav-Examples]]  

# **QuestNav Architecture**
### *A Modular, Vision‑Integrated Navigation Layer for FRC Robots*

---

# **High‑Level Architecture**
QuestNav is built around a **layered architecture** that separates:

- **QuestNav I/O** (reading pose frames from the Quest device)  
- **Pose transformation** (converting Quest space → robot space)  
- **Vision integration** (feeding poses into the drivetrain estimator)  
- **Navigation utilities** (node lookup, timestamps, battery info, etc.)  

This structure makes QuestNav:

- Easy to integrate  
- Easy to debug  
- Easy to extend  
- Safe to fuse with other vision systems (PhotonVision, Limelight, etc.)

---

# **Core Components**
QuestNav consists of several tightly focused classes, each with a single responsibility.

---

## **1. QuestNav (Core Runtime)**
**Location:** `subsystems/quest/QuestNav.java`

QuestNav is the **runtime interface** to the Quest device. It handles:

- Reading pose frames  
- Tracking connection state  
- Managing timestamps  
- Providing battery and app‑level metadata  
- Maintaining an internal pose state  

QuestNav exposes a clean API:

- `isTracking()`  
- `getAllUnreadPoseFrames()`  
- `getBatteryPercent()`  
- `getAppTimestamp()`  
- `setPose(Pose3d)`  

This class does **not** know anything about the robot, drivetrain, or field.  
It only knows how to talk to the Quest device.

---

## **2. QuestIO / QuestIOReal**
**Location:**  
`subsystems/quest/QuestIO.java`  
`subsystems/quest/QuestIOReal.java`

These classes abstract the **hardware communication layer**.

- `QuestIO` defines the interface  
- `QuestIOReal` implements the real USB/network communication  

This separation allows:

- Simulation support  
- Unit testing  
- Future upgrades (e.g., wireless Quest streaming)  

QuestNav depends on QuestIO, not the other way around.

---

## **3. PoseFrame & TimestampedPose**
**Location:**  
`subsystems/quest/PoseFrame.java`  
`subsystems/quest/TimestampedPose.java`

These classes represent the **raw pose data** coming from the Quest device.

A `PoseFrame` contains:

- A `Pose3d` in Quest coordinate space  
- A timestamp  
- Additional metadata (tracking state, frame index, etc.)

A `TimestampedPose` is a lightweight wrapper used internally for buffering and ordering.

These classes ensure that pose data is:

- Immutable  
- Timestamped  
- Easy to transform  
- Easy to pass between subsystems  

---

## **4. QuestNavSubsystem (Vision Integration Layer)**
**Location:** `subsystems/QuestNavSubsystem.java`

This is where QuestNav becomes a **vision system**.

`QuestNavSubsystem` extends your shared `VisionSystem` base class, giving it:

- Pose lifecycle management  
- Freshness checks  
- Telemetry publishing  
- Drivetrain fusion hooks  
- A consistent API shared with PhotonVision  

Its responsibilities:

- Read unread Quest frames  
- Extract the most recent pose  
- Transform Quest pose → robot pose  
- Call `acceptPose()` or `invalidatePose()`  
- Optionally fuse into the drivetrain estimator  

This subsystem is the bridge between:

**QuestNav (raw device data)**  
and  
**Your robot’s pose estimator (odometry + vision fusion)**

---

## **5. VisionSystem (Shared Vision Framework)**
**Location:** `subsystems/vision/VisionSystem.java`

QuestNav and PhotonVision both inherit from this class.

VisionSystem provides:

- A unified pose lifecycle  
- Freshness filtering  
- Timestamp tracking  
- Telemetry publishing  
- A safe public API for commands and subsystems  

Key features:

- `acceptPose()` — store a new pose  
- `invalidatePose()` — mark pose as invalid  
- `getLatestPose()` — returns only fresh, valid poses  
- `resetDrivetrainToVisionPose()` — safe odometry reset  
- `addVisionMeasurementToDrivetrain()` — fusion hook  

This ensures all vision sources behave consistently.

---

# **Data Flow Overview**
Here is the full data pipeline from Quest device → drivetrain estimator:

```
Quest Device
    ↓
QuestIOReal (USB/Network)
    ↓
QuestNav (runtime pose manager)
    ↓
PoseFrame[] (unread frames)
    ↓
QuestNavSubsystem.update()
    ↓
Transform Quest → Robot coordinates
    ↓
VisionSystem.acceptPose()
    ↓
VisionSystem.periodic()
    ↓
addVisionMeasurementToDrivetrain()
    ↓
SwerveDrivePoseEstimator (WPILib)
```

This architecture ensures:

- Clean separation of concerns  
- Reliable pose fusion  
- Easy debugging  
- Consistent behavior across all vision systems  

---

# **Why This Architecture Works**
QuestNav’s architecture is intentionally modular:

- **QuestNav** handles device logic  
- **QuestNavSubsystem** handles robot logic  
- **VisionSystem** handles pose lifecycle  
- **Drivetrain** handles fusion  

This prevents:

- Circular dependencies  
- Hidden state  
- Hard‑to‑debug pose jumps  
- Inconsistent vision behavior  

It also makes QuestNav easy to extend with:

- PhotonVision fusion  
- Limelight fusion  
- RRT navigation  
- Autonomous routines  
- Field‑aware behaviors  

---

# **Where to Go Next**
➡️ [[Integrating with RobotContainer|QuestNav-Integration]]  
Add QuestNav to your robot code and bind commands.

➡️ [[Example Autonomous Routines|QuestNav-Examples]]  
See real examples of QuestNav‑powered autonomous paths.