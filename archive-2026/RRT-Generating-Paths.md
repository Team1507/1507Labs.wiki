> 🗄️ **Archived (2026).** This page describes 2026 RoboRIO code, saved at tag [`labs-2026-final`](https://github.com/Team1507/1507Labs/tree/labs-2026-final). It uses 2026 APIs and does not match current 1507Labs or 1507Base code. See [[Archive (2026)|Archive-2026]] for what carried over to 2027.

**Navigation:**  
➡️ [[Overview — RRT Path Generator|RRT-Overview]]  
➡️ [[Visualization Tools|RRT-Visualization]]  
➡️ [[Autonomous Integration|RRT-Autonomous-Integration]]

# **Generating Paths with the RRT Path Generator**
### *How to request, tune, and use real‑time RRT trajectories in robot code*

---

# **How to Generate a Path**
The RRT system is designed to be simple to call from anywhere in your robot code.  
To generate a path, you only need:

- **Start pose** (usually the robot’s current pose)  
- **Target pose**  
- The method `RRTGenerator.generateTrajectoryRRT()`  

### **Basic Usage**
```java
Pose2d start = drivetrain.getState().Pose;
Pose2d goal  = new Pose2d(5.0, 3.0, Rotation2d.fromDegrees(90));

Trajectory traj = RRTGenerator.generateTrajectoryRRT(start, goal);
```

This returns a WPILib **Trajectory** that:

- Begins at the robot’s current pose  
- Ends at the target pose  
- Avoids all defined obstacles  
- Respects velocity and acceleration limits  
- Is immediately safe to follow  

---

# **How the Command Uses the Trajectory**
The recommended integration pattern is the `CmdMoveRRT` command.

### **Command Flow**
- Read the robot’s current pose  
- Generate an RRT trajectory  
- Start a timer  
- Sample the trajectory each loop  
- Use PID controllers to track X, Y, and rotation  
- Convert to robot‑relative speeds  
- Drive the swerve  

### **Example Integration**
```java
Pose2d currentPose = drivetrain.getState().Pose;
trajectory = RRTGenerator.generateTrajectoryRRT(currentPose, targetPose);
```

The command handles:

- PID tracking  
- Speed limiting  
- Deadband near the goal  
- Stall detection  
- Automatic stopping  

This makes RRT a drop‑in replacement for precomputed autonomous paths.

---

# **Tuning the RRT Planner**

The generator exposes several internal parameters that control performance, reliability, and path quality. These live inside `generateTrajectoryRRT()`.

## **Key Parameters**

<div style="overflow-x: auto;">

<table>
  <thead>
    <tr>
      <th>Parameter</th>
      <th>Purpose</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>maxSamples</strong></td>
      <td>Maximum number of random samples to attempt before giving up</td>
    </tr>
    <tr>
      <td><strong>stepSize</strong></td>
      <td>Distance each tree expansion moves toward a sample</td>
    </tr>
    <tr>
      <td><strong>neighborRadius</strong></td>
      <td>Radius used for RRT* rewiring to optimize path cost</td>
    </tr>
    <tr>
      <td><strong>goalSnapRadius</strong></td>
      <td>Distance threshold for considering the goal “reached”</td>
    </tr>
    <tr>
      <td><strong>inflate</strong></td>
      <td>Clearance margin added around obstacles based on robot footprint</td>
    </tr>
  </tbody>
</table>

</div>

## **Recommended Adjustments**
- Increase **maxSamples** for complex fields  
- Increase **stepSize** for faster but rougher paths  
- Decrease **stepSize** for smoother, more precise paths  
- Increase **neighborRadius** for better RRT* optimization  
- Adjust **inflate** based on robot geometry accuracy  

Your defaults are already well‑balanced for FRC use.

---

# **Obstacle Definitions**
The planner is fully field‑agnostic. It avoids whatever polygons you define in your constants.

### **Examples**
- Reef (2025)  
- Hub (2026)  
- Stage legs  
- Walls  
- Charging stations  
- Any future game elements  

To add a new obstacle, update your `FieldElements` polygon list.

---

# **Fallback Behavior**
If the planner cannot find a valid path:

1. It attempts to connect the **nearest node** to the goal  
2. If that fails, it returns a **straight‑line trajectory**  

This ensures the robot:

- Never stalls  
- Never hangs waiting for a plan  
- Always receives a valid trajectory  

---

# **Debugging Path Generation**
If you see output like:

```
[RRT] nodes=53, waypoints=1
```

It usually means:

- Start and goal are extremely close  
- Odometry wasn’t updated before planning  
- Obstacle inflation is too large  
- Field boundaries are incorrect  

The [[Visualization Tools|RRT-Visualization]] page helps diagnose these issues.

---

# **Best Practices**
To get the most out of the RRT planner:

- Generate paths **after** updating odometry  
- Avoid regenerating RRT paths every loop  
- Use reasonable PID gains for tracking  
- Keep obstacle polygons accurate  
- Log node/waypoint counts for debugging  

---

# **Where to Go Next**
➡️ [[Visualization Tools|RRT-Visualization]]  
Visualize trees, waypoints, and trajectories.

➡️ [[Autonomous Integration|RRT-Autonomous-Integration]]  
Use RRT paths inside multi‑step autonomous routines.\