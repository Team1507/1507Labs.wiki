> 🗄️ **Archived (2026).** This page describes 2026 RoboRIO code, saved at tag [`labs-2026-final`](https://github.com/Team1507/1507Labs/tree/labs-2026-final). It uses 2026 APIs and does not match current 1507Labs or 1507Base code. See [[Archive (2026)|Archive-2026]] for what carried over to 2027.

# **🧭 Approach Nodes — Explained**

Approach Nodes define **how a robot should interact with a field structure**, not just *where* that structure is located. They provide safe, consistent, and predictable positions for aligning, scoring, picking up game pieces, or performing any action that requires controlled approach behavior.

While structure nodes mark the *center* or *location* of a field element, approach nodes describe the **best way to drive toward it**.

---

# **📌 What Are Approach Nodes?**

An approach node is a **Pose2d** placed:

- A fixed distance away from a structure  
- Along a meaningful direction  
- With a rotation that faces the structure  

This creates a standardized “approach vector” for the robot.

Approach nodes are not arbitrary — they encode **intent**:

- “Approach this structure from the front.”  
- “Align with this target from the left.”  
- “Enter this zone from a safe angle.”  

They turn raw geometry into **actionable navigation instructions**.

---

# **🎯 Why Approach Nodes Matter**

Approach nodes solve several navigation challenges:

### **1. Clean, repeatable alignment**
Robots approach structures from consistent angles, improving:

- Scoring accuracy  
- Pickup reliability  
- Vision alignment  
- Autonomous repeatability  

### **2. Safer navigation**
Approach nodes prevent:

- Driving too close to obstacles  
- Approaching from unsafe angles  
- Collisions with field elements  

### **3. Predictable path planning**
Path planners like RRT or spline generators perform better when goals:

- Are offset from obstacles  
- Have clear approach vectors  
- Avoid tight geometry  

### **4. Clear autonomous code**
Instead of:

```java
nav.moveTo(new Pose2d(4.2, 3.1, ...));
```

You write:

```java
nav.moveTo(Nodes.Hub.APPROACH_FRONT);
```

The intent becomes obvious.

---

# **📐 How Approach Nodes Are Computed**

Approach nodes are typically generated using three components:

### **1. Structure center**
The reference point the robot is approaching.

### **2. Approach direction**
The angle from which the robot should face the structure.

### **3. Approach distance**
A fixed offset (commonly 0.75–1.5 meters) that ensures:

- Safe clearance  
- Good visibility  
- Clean alignment  

The node is placed at:

```
structure_position - (direction_vector × approach_distance)
```

And its rotation is set to **face the structure**.

---

# **🧩 Where Approach Nodes Are Used**

Approach nodes appear throughout the navigation stack:

### **Navigation**
```java
nav.moveTo(Nodes.Structure.APPROACH_FRONT);
```

### **MoveToPose**
```java
drive.moveToPose(Nodes.Depot.APPROACH_LEFT);
```

### **Path Planning**
```java
rrt.generatePath(currentPose, Nodes.Tower.APPROACH_RIGHT);
```

### **Vision Alignment**
```java
vision.correctToField(Nodes.Hub.APPROACH_BACK);
```

Approach nodes give every subsystem a **consistent target** for interacting with field elements.

---

# **🛠 Tuning Approach Nodes**

Approach nodes can be tuned by adjusting:

- **Distance** — how far the robot stops from the structure  
- **Direction** — which side the robot approaches from  
- **Rotation** — how the robot should face  

These adjustments allow you to refine:

- Scoring alignment  
- Pickup reliability  
- Traffic flow  
- Multi‑robot coordination  

Approach nodes are flexible and evolve with your strategy.

---

# **🔄 Updating Approach Nodes**

When the field changes or your robot’s capabilities evolve:

1. Update structure positions  
2. Recompute approach directions  
3. Adjust approach distances  
4. Regenerate approach nodes  

Because approach nodes are computed from structure nodes, updating them is straightforward and centralized.