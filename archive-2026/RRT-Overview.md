> 🗄️ **Archived (2026).** This page describes 2026 RoboRIO code, saved at tag [`labs-2026-final`](https://github.com/Team1507/1507Labs/tree/labs-2026-final). It uses 2026 APIs and does not match current 1507Labs or 1507Base code. See [[Archive (2026)|Archive-2026]] for what carried over to 2027.

**Navigation:**  
➡️ [[Generating Paths|RRT-Generating-Paths]]  
➡️ [[Visualization Tools|RRT-Visualization]]  
➡️ [[Autonomous Integration|RRT-Autonomous-Integration]]  

# **RRT Path Generator — Overview**
### *Real‑Time, Obstacle‑Aware Path Planning for FRC Robots*

---

# **What Is the RRT Path Generator?**
The **RRT Path Generator** is a real‑time motion planner that computes safe, smooth trajectories from the robot’s current pose to any target pose on the field. It uses a hybrid **RRT → RRT*** algorithm to explore free space, avoid obstacles, and optimize the resulting path.

Unlike pre‑baked autonomous paths, this system:

- Plans **live**, during teleop or autonomous  
- Adapts to **any field layout**  
- Avoids **any obstacles** defined in your field constants  
- Generates a WPILib **Trajectory** that your swerve drive can follow immediately  

It is designed to be field‑agnostic: whether the game uses a Reef, a Hub, or future field elements, the planner simply uses whatever polygons you define.

---

# **Why This Tool Exists**
Traditional FRC pathing tools assume:

- You know the robot’s starting pose  
- You can pre‑compute all trajectories  
- The field geometry is simple and static  

But real robots face real problems:

- Autonomous routines need **dynamic rerouting**  
- Teleop drivers want **“go to this pose”** commands  
- Field obstacles change every season  
- Precomputed paths break when the robot starts off‑path  

The RRT Path Generator solves these issues by giving your robot:

- **On‑demand path planning**  
- **Collision‑aware navigation**  
- **Robot‑footprint‑accurate clearance checks**  
- **Automatic fallback behavior** when no path is found  

This makes your autonomous and teleop systems dramatically more flexible and resilient.

---

# **How It Works (High‑Level)**

The planner runs through four major phases:

### **1. Exploration (RRT)**
- Samples random points across the field  
- Rejects points inside obstacles or outside boundaries  
- Builds a tree of reachable nodes  
- Expands toward samples using a fixed step size  

### **2. Goal Connection**
- Attempts to connect the tree to the target pose  
- Verifies that the final segment is collision‑free  
- Falls back to nearest‑node connection if needed  

### **3. Optimization (RRT\*)**
- Searches for nearby nodes  
- Rewires the tree to reduce total path cost  
- Produces a smoother, shorter path  

### **4. Trajectory Generation**
- Extracts waypoints from the optimized tree  
- Removes redundant start/end points  
- Converts the path into a WPILib **Trajectory**  

This trajectory is then fed into your swerve drive using PID controllers for X, Y, and rotation.

---

# **What the RRT Generator Produces**
Every call to `generateTrajectoryRRT()` returns a fully‑formed WPILib trajectory that:

- Starts at the robot’s **current pose**  
- Ends at the **target pose**  
- Avoids all defined obstacles  
- Respects velocity/acceleration limits  
- Is safe to follow immediately  

If no valid path exists, the system gracefully falls back to a **straight‑line trajectory**, ensuring your robot never stalls waiting for a plan.

---

# **When You Should Use It**
Use the RRT Path Generator when you need:

- **Dynamic autonomous movement**  
- **“Move to this pose” commands** in teleop  
- **Obstacle‑aware navigation**  
- **Field‑agnostic pathing** that works across seasons  
- **Fallback safety** when precomputed paths fail  

It is especially powerful for:

- Multi‑step autonomous routines  
- Real‑time adjustments based on vision  
- Complex field layouts with central obstacles  

---

# **What You Need Before Using It**
Your robot should have:

- A **swerve drivetrain** capable of field‑relative control  
- A reliable **pose estimator** (odometry + vision recommended)  
- Field geometry defined as polygons (reef, hub, walls, etc.)  
- Reasonable PID gains for X, Y, and rotation tracking  

The [[Generating Paths|RRT-Generating-Paths]] page walks through the exact API and integration steps.

---

# **Who This Tool Is For**
This tool is designed for:

- **Students** learning real‑time path planning  
- **Mentors** building reusable autonomous frameworks  
- **Teams** who want dynamic, flexible navigation  
- **Programmers** who want to avoid pre‑baked path bottlenecks  

---

# **Where to Go Next**
➡️ [[Generating Paths|RRT-Generating-Paths]]  
Learn how to call the planner and tune its parameters.

➡️ [[Autonomous Integration|RRT-Autonomous-Integration]]  
See how to use RRT paths inside your autonomous routines.

➡️ [[Visualization Tools|RRT-Visualization]]  
Debug and visualize the tree, waypoints, and final trajectory.