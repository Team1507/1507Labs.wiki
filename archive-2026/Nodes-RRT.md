> 🗄️ **Archived (2026).** This page describes 2026 RoboRIO code, saved at tag [`labs-2026-final`](https://github.com/Team1507/1507Labs/tree/labs-2026-final). It uses 2026 APIs and does not match current 1507Labs or 1507Base code. See [[Archive (2026)|Archive-2026]] for what carried over to 2027.

# **🧭 Integrating Nodes with RRT Path Planning**

Navigation Nodes and RRT (Rapidly‑Exploring Random Trees) complement each other perfectly. Nodes define **meaningful field locations**, while RRT generates **collision‑free paths** between them. Together, they create a navigation system that is both **intelligent** and **predictable**, capable of handling complex field geometry and dynamic match conditions.

This page explains how RRT uses Nodes, how Nodes improve RRT performance, and how to design autonomous routines that combine both effectively.

---

# **📌 Why RRT Uses Nodes**

RRT is excellent at finding paths through cluttered or constrained environments, but it performs best when its goals and waypoints are:

- **Stable**  
- **Meaningful**  
- **Consistent**  
- **Well‑placed relative to obstacles**  

Navigation Nodes provide exactly that.

Nodes give RRT:

- Clear start and goal positions  
- Safe intermediate waypoints  
- Predictable approach angles  
- A structured map of the field  
- A consistent coordinate frame shared with vision and odometry  

RRT becomes more reliable when its inputs are **semantic**, not arbitrary.

---

# **🚀 Using Nodes as RRT Goals**

The simplest integration is using a Node as the goal pose for an RRT path.

### **Example**
```java
var path = rrt.generatePath(
    currentPose,
    Nodes.Midfield.SAFE_LEFT
);
```

This tells RRT:

- “Plan a safe path to the left midfield lane”
- “Avoid obstacles along the way”
- “Use the global field frame for consistency”

Nodes make RRT goals **clear and intentional**.

---

# **🗺️ Using Nodes as Waypoints**

RRT supports multi‑stage paths by chaining Nodes as intermediate waypoints.

### **Example**
```java
rrt.addWaypoint(Nodes.Tower.APPROACH_RIGHT);
rrt.addWaypoint(Nodes.Midfield.CENTER);

var path = rrt.generatePath(
    currentPose,
    Nodes.Depot.ENTRY_LEFT
);
```

This shapes the path by telling RRT:

- “Route around the Tower”  
- “Re‑center in midfield”  
- “Then approach the Depot safely”  

Nodes help RRT avoid:

- Traffic  
- Obstacles  
- Tight geometry  
- Unpredictable detours  

---

# **🧩 Using Approach Nodes with RRT**

Approach nodes are especially powerful when used as RRT goals because they encode:

- A safe offset from the structure  
- A clean approach angle  
- A predictable alignment target  

### **Example**
```java
var path = rrt.generatePath(
    currentPose,
    Nodes.Structure.APPROACH_FRONT
);
```

RRT doesn’t need to know:

- How far to stop  
- What angle to face  
- How to avoid the structure  

The approach node already encodes that information.

---

# **🛣️ Using Nodes to Shape RRT Corridors**

Nodes can define **safe traversal lanes** that guide RRT through predictable regions of the field.

### **Example**
```java
rrt.setCorridor(
    Nodes.Midfield.SAFE_LEFT,
    Nodes.Midfield.SAFE_RIGHT
);
```

This helps RRT:

- Stay out of congested areas  
- Avoid risky geometry  
- Maintain consistent routing patterns  

Nodes act as **anchors** for corridor‑based planning.

---

# **🔄 Using Nodes for Dynamic RRT Decisions**

RRT can make decisions based on proximity to Nodes.

### **Example**
```java
if (nav.isNear(Nodes.Midfield.CENTER)) {
    rrt.generatePath(currentPose, Nodes.Tower.APPROACH_LEFT);
}
```

Nodes become **decision points** in your navigation logic.

---

# **🧪 Testing RRT with Nodes**

Nodes make RRT testing easier:

- Test paths between known field locations  
- Validate approach angles  
- Check obstacle avoidance  
- Compare path quality across routines  

Because Nodes are stable and named, tests become **repeatable and meaningful**.

---

# **🛠 Updating RRT When Nodes Change**

When Nodes are updated:

- RRT automatically uses the new geometry  
- Paths adapt to new field layouts  
- Autonomous routines remain readable  
- No RRT code needs to change  

Nodes act as the **single source of truth** for RRT’s spatial understanding.