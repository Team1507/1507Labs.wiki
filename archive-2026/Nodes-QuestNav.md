> 🗄️ **Archived (2026).** This page describes 2026 RoboRIO code, saved at tag [`labs-2026-final`](https://github.com/Team1507/1507Labs/tree/labs-2026-final). It uses 2026 APIs and does not match current 1507Labs or 1507Base code. See [[Archive (2026)|Archive-2026]] for what carried over to 2027.

# **📌 Why QuestNav Uses Nodes**

QuestNav is built around the idea of **navigating between meaningful field locations**, not arbitrary coordinates. Nodes give QuestNav:

- **Named goals** instead of raw numbers  
- **Consistent approach vectors** for alignment  
- **Safe traversal paths** through midfield  
- **Clear entry/exit points** for complex structures  
- **A stable reference frame** shared with vision and odometry  

QuestNav becomes dramatically easier to use when its inputs are **semantic** rather than numeric.

---

# **🚀 Basic Usage: Moving to a Node**

QuestNav accepts a `Pose2d` as a navigation target.  
Nodes plug directly into this interface.

### **Example**
```java
nav.moveTo(Nodes.Hub.APPROACH_FRONT);
```

This tells QuestNav:

- “Drive to the front approach point of the Hub”
- “Face the structure when you arrive”
- “Use your configured navigation strategy to get there”

The intent is clear and readable.

---

# **🧭 Using Nodes for Multi‑Step Navigation**

QuestNav supports chaining movements. Nodes make these chains expressive.

### **Example: Scoring Cycle**
```java
nav.moveTo(Nodes.Start.CENTER);
nav.moveTo(Nodes.Hub.APPROACH_FRONT);
nav.moveTo(Nodes.Depot.ENTRY_LEFT);
nav.moveTo(Nodes.Park.CENTER);
```

Each step references a **meaningful location**, not a coordinate.

This makes autonomous routines:

- Easy to read  
- Easy to modify  
- Easy to debug  
- Easy for students to understand  

---

# **🗺️ Using Nodes for Routing Decisions**

QuestNav can use Nodes as **intermediate waypoints** to shape safe or efficient paths.

### **Example: Avoiding Traffic**
```java
nav.moveThrough(
    Nodes.Midfield.SAFE_LEFT,
    Nodes.Tower.APPROACH_RIGHT
);
```

This tells QuestNav:

- Route through a safe midfield lane  
- Then approach the Tower from the right  

Nodes give QuestNav a **structured map** to make smarter routing decisions.

---

# **🔄 Using Nodes with Vision‑Corrected Navigation**

QuestNav often blends odometry with vision. Nodes help validate and correct pose estimates.

### **Example**
```java
if (vision.isNear(Nodes.Hub.CENTER)) {
    nav.correctPose(visionPose);
}
```

Nodes provide **ground truth anchors** for pose correction.

---

# **🧩 Using Approach Nodes with QuestNav**

Approach nodes are especially powerful when used with QuestNav because they encode:

- A safe offset  
- A clean approach angle  
- A predictable alignment target  

### **Example**
```java
nav.moveTo(Nodes.Depot.PICKUP_RIGHT);
```

QuestNav doesn’t need to know:

- How far to stop  
- What angle to face  
- How to avoid the structure  

The approach node already encodes that information.

---

# **🛠 Using Nodes in Command‑Based Autonomous**

Nodes integrate naturally with command‑based frameworks.

### **Example**
```java
addCommands(
    new MoveToPoseCommand(drive, Nodes.Start.LEFT),
    new MoveToPoseCommand(drive, Nodes.Hub.APPROACH_BACK),
    new ScoreCommand(),
    new MoveToPoseCommand(drive, Nodes.Midfield.CENTER)
);
```

Nodes make autonomous sequences **modular and declarative**.

---

# **📐 Using Nodes for Conditional Navigation**

QuestNav can make decisions based on node proximity.

### **Example**
```java
if (nav.isNear(Nodes.Midfield.SAFE_RIGHT)) {
    nav.moveTo(Nodes.Tower.APPROACH_LEFT);
}
```

Nodes become **decision points** in your navigation logic.

---

# **🧱 Nodes as a Shared Abstraction Layer**

Nodes unify:

- QuestNav  
- RRT  
- Vision  
- Autonomous routines  
- Simulation  
- Testing  

Because every subsystem references the same named positions, your navigation stack becomes:

- Consistent  
- Predictable  
- Easy to maintain  
- Easy to extend  

Nodes are the **semantic backbone** of QuestNav.