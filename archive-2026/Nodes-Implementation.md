> 🗄️ **Archived (2026).** This page describes 2026 RoboRIO code, saved at tag [`labs-2026-final`](https://github.com/Team1507/1507Labs/tree/labs-2026-final). It uses 2026 APIs and does not match current 1507Labs or 1507Base code. See [[Archive (2026)|Archive-2026]] for what carried over to 2027.

# **🧭 How to Use Nodes**

Navigation Nodes give your robot a shared, meaningful vocabulary for moving around the field. Instead of scattering raw coordinates throughout your code, Nodes let you reference locations by name, making autonomous routines clearer, safer, and easier to maintain.

This page explains how to use Nodes in navigation, path planning, vision, and autonomous routines.

---

# **📌 Referencing Nodes in Code**

Nodes are organized into nested classes, so you access them like this:

```java
Pose2d target = Nodes.Hub.APPROACH_FRONT;
```

This replaces hard‑coded coordinates with **semantic field locations** that are easy to read and understand.

Common examples:

- **Nodes.Hub.CENTER** — the center of a scoring structure  
- **Nodes.Depot.ENTRY_LEFT** — a safe entry point for game‑piece pickup  
- **Nodes.Midfield.SAFE_RIGHT** — a traversal lane  
- **Nodes.Start.CENTER** — an autonomous starting position  

Nodes become the “nouns” of your navigation system.

---

# **🚀 Using Nodes with Navigation Frameworks**

Most navigation systems accept a `Pose2d` as a target. Nodes plug directly into these calls.

### **QuestNav Example**
```java
nav.moveTo(Nodes.Hub.APPROACH_FRONT);
```

### **MoveToPose Example**
```java
drive.moveToPose(Nodes.Depot.PICKUP_RIGHT);
```

### **Command‑based Example**
```java
addCommands(
    new MoveToPoseCommand(drive, Nodes.Midfield.CENTER)
);
```

Using **named nodes** makes your autonomous routines self‑documenting.

---

# **🗺️ Using Nodes with Path Planning**

Path planners like RRT or spline‑based generators typically need:

- A start pose  
- A goal pose  
- Optional intermediate waypoints  

Nodes work perfectly for all three.

### **RRT Example**
```java
var path = rrt.generatePath(
    currentPose,
    Nodes.Midfield.SAFE_LEFT
);
```

### **Waypoint Example**
```java
rrt.addWaypoint(Nodes.Tower.APPROACH_RIGHT);
```

Nodes help planners produce **consistent, predictable paths** because they anchor navigation to stable field locations.

---

# **👁️ Using Nodes with Vision Systems**

Vision systems often produce a pose estimate relative to the field. Nodes help you:

- Validate vision measurements  
- Snap to known field locations  
- Blend odometry and vision intelligently  

### **Example: Checking Vision Against a Known Node**
```java
if (visionPose.isNear(Nodes.Hub.CENTER, 0.5)) {
    poseEstimator.addVisionMeasurement(visionPose);
}
```

Nodes give your vision system **context** about what it’s looking at.

---

# **🤖 Using Nodes in Autonomous Routines**

Nodes make autonomous sequences readable and maintainable.

### **Example Autonomous Sequence**
```java
sequence
    .moveTo(Nodes.Start.CENTER)
    .moveTo(Nodes.Hub.APPROACH_FRONT)
    .score()
    .moveTo(Nodes.Depot.PICKUP_LEFT)
    .intake()
    .moveTo(Nodes.Park.CENTER);
```

Each step references a **meaningful location** rather than a coordinate.

---

# **🧩 Approach Nodes in Practice**

Approach nodes are special positions placed:

- A fixed distance from a structure  
- Facing directly toward it  

They are ideal for:

- Scoring  
- Pickup  
- Alignment  
- Vision correction  
- Safe approach angles  

### **Example**
```java
nav.moveTo(Nodes.Hub.APPROACH_BACK);
```

Approach nodes ensure **clean, consistent alignment** without needing to hand‑tune angles.

---

# **🔧 Updating Nodes**

When the field changes:

1. Update the coordinates in `Nodes.java`  
2. Rebuild approach nodes if needed  
3. All navigation, vision, and autonomous code updates automatically  

Nodes act as a **single source of truth** for field geometry.