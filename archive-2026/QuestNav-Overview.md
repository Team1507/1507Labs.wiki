> 🗄️ **Archived (2026).** This page describes 2026 RoboRIO code, saved at tag [`labs-2026-final`](https://github.com/Team1507/1507Labs/tree/labs-2026-final). It uses 2026 APIs and does not match current 1507Labs or 1507Base code. See [[Archive (2026)|Archive-2026]] for what carried over to 2027.

# **🧭 QuestNav — What Is QuestNav?**

---

**Navigation:**  
➡️ [[Architecture|QuestNav-Architecture]]  
➡️ [[Integrating with RobotContainer|QuestNav-Integration]]  
➡️ [[Example Autonomous Routines|QuestNav-Examples]]  

# **QuestNav — Overview**
### *Field‑Aware, Node‑Based Autonomous Navigation for FRC Robots*

---

# **What Is QuestNav?**
**QuestNav** is a lightweight, field‑aware navigation framework designed to help FRC robots move intelligently between known locations on the field. Instead of relying on complex trajectory files or hand‑tuned autonomous paths, QuestNav uses a **graph of navigation nodes**—each representing a meaningful field location—and computes smooth, safe motion between them at runtime.

QuestNav gives your robot a shared vocabulary of places: scoring locations, staging areas, intake zones, alignment points, and more. Commands like “go to the Source,” “drive to the Reef,” or “return to Midfield” become simple, readable, and reusable.

It is built for teams who want **modular, maintainable autonomous routines** that adapt easily to field layout changes, robot upgrades, and student‑driven iteration.

---

# **Why QuestNav Exists**
Traditional autonomous navigation often suffers from:

- **Hard‑coded paths** that break when the robot starts slightly off‑position  
- **Complex trajectory files** that are difficult for students to edit  
- **Inflexible autonomous routines** that don’t adapt to real‑time field conditions  
- **Duplicated logic** across multiple commands  
- **Poor readability** when autonomous code grows over time  

QuestNav solves these problems by providing:

- A **shared map of navigation nodes**  
- A **consistent coordinate system** for all autonomous commands  
- A **simple API** for moving between nodes  
- A **centralized place** to update field geometry  
- A **clean separation** between navigation logic and drivetrain control  

This transforms autonomous programming from a collection of one‑off commands into a **cohesive navigation system**.

---

# **How QuestNav Works (High‑Level)**
QuestNav is built around three core ideas:

1. **Navigation Nodes** — Named field locations with a Pose2d  
2. **Navigation Graph** — Logical connections between nodes  
3. **Movement Commands** — Code that moves the robot from its current pose to a target node

When a command requests a node:

- QuestNav looks up the node’s pose  
- Computes a safe, direct, or optimized path  
- Uses your drivetrain’s MoveToPose / RRT / trajectory tools  
- Executes the motion with built‑in collision checks  

This allows you to write autonomous routines like:

```java
questNav.goTo(Node.SOURCE);
questNav.goTo(Node.REEF_FRONT);
questNav.goTo(Node.MIDFIELD);
```

Instead of manually constructing trajectories or tuning PID paths for each routine.

---

# **What QuestNav Produces**
QuestNav provides a **consistent navigation layer** that your autonomous commands can rely on. It produces:

- **Named navigation nodes** for all important field locations  
- **Reusable movement commands** that work across the entire robot codebase  
- **Field‑aware path planning** using MoveToPose, RRT, or trajectories  
- **Collision‑safe navigation** using your existing obstacle maps  
- **Readable autonomous routines** that students can modify confidently  

QuestNav becomes the backbone of your autonomous system—simple to use, easy to extend, and robust across matches.

---

# **When You Should Use QuestNav**
QuestNav is ideal when:

- **You want modular autonomous routines**  
- **You have multiple scoring locations**  
- **You want students to write autonomous code easily**  
- **You want to avoid hand‑tuned trajectories**  
- **You need consistent field coordinates**  
- **You want to reuse navigation logic across commands**  

It is especially useful early in the season when field layouts are still being finalized, or when you want to iterate quickly on autonomous strategies.

---

# **What You Need Before Using QuestNav**
To use QuestNav effectively, your robot should have:

- **A working drivetrain pose estimator** (odometry + vision recommended)  
- **A MoveToPose or RRT command** for point‑to‑point motion  
- **A field coordinate system** (AprilTags, field constants, etc.)  
- **A Command‑based robot structure**  

If you already have these pieces, QuestNav drops cleanly into your codebase.

---

# **Who QuestNav Is For**
QuestNav is designed for:

- **Students** learning autonomous navigation  
- **Mentors** building reusable systems  
- **Programmers** who want clean, readable autonomous code  
- **Teams** seeking consistent, field‑aware navigation  
- **Anyone** who wants to simplify autonomous development  

---

# **Where to Go Next**
➡️ [[Architecture|QuestNav-Architecture]]  
Learn how QuestNav is structured internally.

➡️ [[Integrating with RobotContainer|QuestNav-Integration]]  
Add QuestNav to your robot code and bind commands.

➡️ [[Example Autonomous Routines|QuestNav-Examples]]  
See real examples of QuestNav‑powered autonomous paths.