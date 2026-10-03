> 🗄️ **Archived (2026).** This page describes 2026 RoboRIO code, saved at tag [`labs-2026-final`](https://github.com/Team1507/1507Labs/tree/labs-2026-final). It uses 2026 APIs and does not match current 1507Labs or 1507Base code. See [[Archive (2026)|Archive-2026]] for what carried over to 2027.

# **🧭 Navigation Nodes — Overview**

**Navigation:**  
➡️ [[How to Use Nodes|Nodes-Implementation]]  
➡️ [[Node Categories & Field Map|Nodes-Categories]]  
➡️ [[Approach Nodes Explained|Nodes-Approach]]  
➡️ [[Updating Nodes for New Fields|Nodes-Updating]]  

---

Navigation Nodes provide a **shared vocabulary for field locations** within your robot’s navigation system. They represent meaningful points on the field — not as raw coordinates, but as **named, semantic positions** that your code can reference consistently and intuitively.

Nodes act as the bridge between **navigation**, **path planning**, **vision**, and **autonomous routines**, giving every subsystem a common understanding of “where things are” on the field.

---

# **📌 What Are Navigation Nodes?**

A Navigation Node is simply:

- A **named Pose2d**
- Expressed in **field‑relative coordinates**
- Representing a **meaningful location** on the field

Examples of what a node *might* represent:

- The center of a scoring structure  
- A safe approach point  
- A traversal lane  
- A midfield anchor  
- A starting or ending position  

The key idea is that Nodes describe **conceptual locations**, not arbitrary numbers.

---

# **🌍 Why Nodes Exist**

Nodes solve several long‑standing problems in robot navigation:

### **1. They eliminate magic numbers**
Instead of scattering coordinates throughout your code, Nodes centralize them in one place.

### **2. They make autonomous routines readable**
Your code becomes:

```
nav.moveTo(Nodes.Hub.APPROACH_FRONT);
```

instead of:

```
nav.moveTo(new Pose2d(4.545, 4.020, ...));
```

### **3. They unify all navigation systems**
Nodes are used by:

- Navigation frameworks  
- Path planners  
- Vision systems  
- Autonomous routines  
- Simulation tools  

Everything speaks the same coordinate language.

### **4. They make field updates easy**
When the field changes, you update one file — `Nodes.java` — and the entire robot adapts.

---

# **📐 Coordinate System**

Nodes use a **global, field‑relative coordinate frame**, typically:

- Origin at a field corner  
- +X across the field  
- +Y away from the alliance wall  
- Units in meters  
- Rotation in radians or degrees  

This matches the conventions used by:

- WPILib  
- Vision pose estimators  
- Path planners  
- Simulation environments  

---

# **🗂 How Nodes Are Organized**

Nodes are grouped into nested categories that reflect the structure of the field, such as:

- **Hub**  
- **Tower**  
- **Depot**  
- **Outpost**  
- **Trench**  
- **Midfield**  
- **Start**  
- **Park**  

Each category contains:

- **Core nodes** (e.g., CENTER)  
- **Approach nodes** (e.g., APPROACH_FRONT)  
- **Traversal nodes** (e.g., SAFE_LEFT)  

This organization makes Nodes easy to browse and reference.

---

# **🧩 Approach Nodes**

Approach nodes are special positions placed at a consistent offset from a structure and oriented toward it. They ensure:

- Clean alignment  
- Predictable approach behavior  
- Safe and consistent autonomous paths  

Approach nodes are computed automatically from the structure’s center and orientation.

---

# **🚀 How Nodes Are Used**

Nodes appear throughout the robot codebase:

### **Navigation**
```
nav.moveTo(Nodes.Depot.ENTRY_LEFT);
```

### **Path Planning**
```
rrt.generatePath(currentPose, Nodes.Midfield.SAFE_RIGHT);
```

### **Vision**
```
vision.correctToField(Nodes.Hub.CENTER);
```

### **Autonomous**
```
sequence.addMove(Nodes.Start.CENTER);
```

Nodes become the **semantic backbone** of your robot’s movement.

---

# **🛠 Updating Nodes**

Nodes are designed to be updated:

- When a new field is released  
- When geometry changes  
- When approach distances are tuned  
- When new navigation strategies are added  

Because Nodes are the **single source of truth**, updating them automatically updates every subsystem that depends on them.