> 🗄️ **Archived (2026).** This page describes 2026 RoboRIO code, saved at tag [`labs-2026-final`](https://github.com/Team1507/1507Labs/tree/labs-2026-final). It uses 2026 APIs and does not match current 1507Labs or 1507Base code. See [[Archive (2026)|Archive-2026]] for what carried over to 2027.

# **🧭 QuestNav — Example Autonomous Routines**

**Navigation:**  
➡️ [[What Is QuestNav|QuestNav-Overview]]  
➡️ [[Architecture|QuestNav-Architecture]]  
➡️ [[Integrating with RobotContainer|QuestNav-Integration]]  

# **Example Autonomous Routines**
### *Real, field‑aware autonomous paths built using QuestNav nodes*

---

# **Overview**
QuestNav makes autonomous routines simple, readable, and modular by letting you reference field locations by name instead of hard‑coded coordinates.

This page provides several example routines that demonstrate:

- Moving to a single node  
- Chaining multiple nodes  
- Using RRT for obstacle‑aware navigation  
- Using MoveToPose for direct point‑to‑point motion  
- Combining QuestNav with vision resets  
- Building full multi‑step autonomous sequences  

All examples assume you have:

```java
QuestNavSubsystem questNavSubsystem;
CommandSwerveDrivetrain drivetrain;
```

---

# **1. Move to a Single Node**
The simplest QuestNav routine: drive to a named field location.

```java
Pose2d target = questNavSubsystem.getNode("REEF_FRONT_LEFT");

return new CmdMoveToPose(drivetrain, target);
```

This is ideal for:

- Alignment points  
- Staging positions  
- Simple scoring routines  

---

# **2. Move Through Multiple Nodes (Sequential Path)**
QuestNav makes multi‑step autonomous routines easy to read:

```java
return Commands.sequence(
    new CmdMoveToPose(drivetrain, questNavSubsystem.getNode("SOURCE_LEFT")),
    new CmdMoveToPose(drivetrain, questNavSubsystem.getNode("MIDFIELD_SAFE")),
    new CmdMoveToPose(drivetrain, questNavSubsystem.getNode("REEF_FRONT_RIGHT"))
);
```

This creates a clean, readable autonomous path:

**Source → Midfield → Reef**

---

# **3. Using RRT for Obstacle‑Aware Navigation**
If you want QuestNav to route around obstacles, use your RRT command:

```java
Pose2d target = questNavSubsystem.getNode("REEF_BACK_LEFT");

return new CmdMoveRRT(drivetrain, target);
```

This is ideal when:

- The direct path crosses the Reef  
- You want smoother, safer motion  
- You want dynamic path generation  

---

# **4. Combining RRT and MoveToPose**
Use RRT for long distances, then switch to precise alignment:

```java
return Commands.sequence(
    new CmdMoveRRT(drivetrain, questNavSubsystem.getNode("MIDFIELD_SAFE")),
    new CmdMoveToPose(drivetrain, questNavSubsystem.getNode("REEF_FRONT_LEFT"))
);
```

This gives you:

- **Fast global navigation** (RRT)  
- **Accurate final alignment** (MoveToPose)  

---

# **5. Full Example: Source Pickup → Reef Score**
A realistic autonomous routine:

```java
return Commands.sequence(
    // Reset odometry from QuestNav or PhotonVision
    Commands.runOnce(questNavSubsystem::resetDrivetrainToVisionPose),

    // Drive to the Source
    new CmdMoveRRT(drivetrain, questNavSubsystem.getNode("SOURCE_RIGHT")),

    // Pick up game piece (your intake command here)
    Commands.waitSeconds(0.5),

    // Drive to the Reef
    new CmdMoveRRT(drivetrain, questNavSubsystem.getNode("REEF_FRONT_RIGHT")),

    // Score (your scoring command here)
    Commands.waitSeconds(0.5)
);
```

This routine is:

- Field‑aware  
- Vision‑aligned  
- Obstacle‑safe  
- Easy to modify  

---

# **6. Example: 3‑Node Cycle Path**
A cycle routine for repeated scoring:

```java
return Commands.sequence(
    questNavSubsystem.goToNode("REEF_FRONT_LEFT"),
    Commands.waitSeconds(0.3),

    questNavSubsystem.goToNode("SOURCE_LEFT"),
    Commands.waitSeconds(0.3),

    questNavSubsystem.goToNode("MIDFIELD_SAFE")
);
```

This is perfect for:

- Reef → Source → Midfield cycles  
- Training drivers  
- Testing autonomous repeatability  

---

# **7. Example: Autonomous With Conditional Logic**
QuestNav supports dynamic decisions based on tracking:

```java
return Commands.either(
    // If QuestNav is tracking, use its pose
    Commands.runOnce(questNavSubsystem::resetDrivetrainToVisionPose)
        .andThen(new CmdMoveToPose(drivetrain, questNavSubsystem.getNode("REEF_FRONT_LEFT"))),

    // If not tracking, fall back to odometry
    new CmdMoveToPose(drivetrain, questNavSubsystem.getNode("REEF_FRONT_LEFT")),

    questNavSubsystem::isTracking
);
```

This gives you:

- Robustness  
- Fallback behavior  
- Vision‑aware autonomy  

---

# **8. Example: Autonomous Using Trajectories**
If you prefer WPILib trajectories:

```java
return new CmdMoveTrajectory(
    drivetrain,
    questNavSubsystem.getNode("MIDFIELD_SAFE")
);
```

QuestNav simply provides the target pose.

---

# **9. Example: Full Match‑Ready Autonomous**
A polished, multi‑step routine:

```java
return Commands.sequence(
    // Vision alignment
    Commands.runOnce(questNavSubsystem::resetDrivetrainToVisionPose),

    // Score preloaded piece
    Commands.waitSeconds(0.5),

    // Drive to Source
    new CmdMoveRRT(drivetrain, questNavSubsystem.getNode("SOURCE_LEFT")),
    Commands.waitSeconds(0.5),

    // Drive to Reef
    new CmdMoveRRT(drivetrain, questNavSubsystem.getNode("REEF_FRONT_LEFT")),
    Commands.waitSeconds(0.5),

    // Park
    new CmdMoveToPose(drivetrain, questNavSubsystem.getNode("MIDFIELD_SAFE"))
);
```

This is a complete, competition‑ready autonomous path.