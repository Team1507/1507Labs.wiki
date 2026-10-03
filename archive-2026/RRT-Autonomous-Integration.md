> 🗄️ **Archived (2026).** This page describes 2026 RoboRIO code, saved at tag [`labs-2026-final`](https://github.com/Team1507/1507Labs/tree/labs-2026-final). It uses 2026 APIs and does not match current 1507Labs or 1507Base code. See [[Archive (2026)|Archive-2026]] for what carried over to 2027.

**Navigation:**  
➡️ [[Overview — RRT Path Generator|RRT-Overview]]  
➡️ [[Generating Paths|RRT-Generating-Paths]]  
➡️ [[Visualization Tools|RRT-Visualization]]  

# ✅ **RRT Autonomous Integration**  
### *How your robot generates, follows, and completes RRT paths during autonomous*

---

# **What This Page Covers**
This page explains how your robot uses:

- **`RRTGenerator.generateTrajectoryRRT()`** to build a safe, obstacle‑aware path  
- **`CmdMoveRRT`** to follow that path using PID + swerve control  
- **Stall detection**, **deadband logic**, and **trajectory timing**  
- How to integrate RRT into multi‑step autonomous routines  

Everything here is based on your actual code.

---

# **1. How Autonomous Uses the RRT Generator**
During autonomous, your robot:

1. Reads its **current pose** from the drivetrain state  
2. Calls **`RRTGenerator.generateTrajectoryRRT(start, goal)`**  
3. Receives a **WPILib Trajectory**  
4. Uses **PID controllers** to track the trajectory  
5. Stops when:
   - The trajectory time is complete  
   - The robot is within positional tolerance  
   - The robot is within angular tolerance  
   - OR stall detection triggers  

This makes your autonomous **adaptive**, **safe**, and **field‑aware**.

---

# **2. How `RRTGenerator` Works (Your Implementation)**

Your RRT generator performs:

### **✔ Field‑aware sampling**
- Samples random points inside the field  
- Rejects points inside or near the reef  
- Rejects edges that intersect the reef footprint  

### **✔ RRT → RRT\***  
- Builds a tree of nodes  
- Expands toward random samples  
- Snaps to the goal when close  
- Rewires neighbors to reduce cost  

### **✔ Collision‑safe path extraction**
- Backtracks from goal → start  
- Removes duplicate endpoints  
- Converts waypoints into a WPILib trajectory  

### **✔ Fallback behavior**
If the tree cannot reach the goal:

1. Attempts to connect the nearest node to the goal  
2. If that fails → returns a **straight‑line trajectory**  

This guarantees autonomous never stalls at path‑generation time.

---

# **3. How `CmdMoveRRT` Executes the Trajectory**

Your command handles:

---

## **Trajectory Generation**
In `initialize()`:

```java
Pose2d currentPose = drivetrain.getState().Pose;
trajectory = RRTGenerator.generateTrajectoryRRT(currentPose, targetPose);
```

This ensures the path always starts from the robot’s **actual** pose.

---

## **PID Tracking**
Every cycle, the command:

- Samples the trajectory at time `t`
- Computes desired pose
- Computes PID corrections for:
  - X translation  
  - Y translation  
  - Rotation  
- Caps speeds using your `getMaxSpeed()` and `getMaxAngularSpeed()`  
- Applies deadband near the goal  
- Converts to **robot‑relative** speeds  
- Sends speeds to the drivetrain via Phoenix6:

```java
drivetrain.setControl(
    new SwerveRequest.ApplyRobotSpeeds().withSpeeds(robotRelativeSpeeds)
);
```

This is a clean, modern swerve control loop.

---

## **Stall Detection**
Your command ends early if:

- The robot hasn’t moved more than `STALL_THRESHOLD`  
- For longer than `STALL_TIMEOUT`  

This prevents the robot from sitting still burning time.

---

## **Completion Conditions**
The command finishes when:

- Trajectory time is complete  
- AND robot is within:
  - `POSITION_TOLERANCE_METERS`  
  - `ANGLE_TOLERANCE_RADIANS`  

This ensures the robot reaches the intended pose cleanly.

---

# **4. Using CmdMoveRRT in Autonomous**

A typical autonomous sequence:

```java
addCommands(
    new CmdMoveRRT(drivetrain, AUTO_POSE_1),
    new CmdMoveRRT(drivetrain, AUTO_POSE_2),
    new CmdMoveRRT(drivetrain, AUTO_POSE_3)
);
```

Or combined with scoring:

```java
addCommands(
    new CmdMoveRRT(drivetrain, SCORING_POSE),
    new ShootCommand(),
    new CmdMoveRRT(drivetrain, RETREAT_POSE)
);
```

Because RRT generates a fresh trajectory each time, this works even if:

- The robot starts crooked  
- It gets bumped  
- Odometry drifts slightly  

---

# **5. Best Practices for Reliable Autonomous**

### **✔ Tune PID values for smooth tracking**  
Your X/Y/Theta controllers do the heavy lifting.

### **✔ Keep RRT timeouts reasonable**  
Your generator uses `maxSamples = 600`, which is good for reliability.

### **✔ Inflate obstacles slightly**  
Your reef inflation logic already does this.

### **✔ Visualize trees during testing**  
Use your Visualization Tools page.

### **✔ Log fallback events**  
If you see too many fallbacks, tune:
- `stepSize`
- `goalSnapRadius`
- `neighborRadius`

---

# **Where to Go Next**
➡️ [[Generating Paths|RRT-Generating-Paths]]  
Learn how to tune the planner.

➡️ [[Visualization Tools|RRT-Visualization]]  
See how to inspect and debug the generated trees.

➡️ [[Advanced Options|RRT-Advanced]]  
Explore rewiring, smoothing, and performance tuning.