# **Welcome to the 1507 Robotics Laboratory**

> **2026 (archived).** The pages in this wiki describe the 2026 (RoboRIO) experiments, which are archived at tag [`labs-2026-final`](https://github.com/Team1507/1507Labs/tree/labs-2026-final) (branch `archive/2026-experiments`). They use 2026 APIs. 1507Labs `main` is now an exact copy of [1507Base](https://github.com/Team1507/1507Base) (WPILib 2027, SystemCore), and each experiment is redone on its own `exp/<name>` branch: see the [README](https://github.com/Team1507/1507Labs#how-this-repo-works). For how the 2027 base works, see the [1507Base wiki](https://github.com/Team1507/1507Base/wiki).

A research‑driven workspace for exploring advanced robotics concepts, experimental algorithms, and next‑generation development tools.  
This wiki documents the ongoing work happening inside **1507Labs** — a place where ideas are tested, refined, and prepared for future integration into competition‑ready systems.

The Laboratory hosts a collection of engineering‑grade prototypes and utilities, including **path planning**, **regression modeling**, **autonomous navigation**, and **automated PID tuning**.  
Everything here is designed to be **iterative**, **extensible**, and accessible for students and mentors who want to push the boundaries of what our robots can do.

Use this wiki to explore active experiments, understand the engineering behind each module, and contribute to the evolution of our robotics ecosystem.

---

# **📘 Overview**
1507Labs includes a few major research areas:

- **Shooter PID Tuner** — Automated telemetry‑driven PID tuning with full report generation  
- **RRT Path Generator** — Rapidly‑Exploring Random Tree path planning for autonomous navigation  
- **QuestNav** — A navigation and decision‑making framework for complex autonomous routines  
- **Regression Model Tools** — Utilities for generating, training, and applying regression‑based control models  
- **General Robotics Utilities** — Math helpers, logging tools, simulation aids, and more  

Each module includes documentation, engineering notes, and ongoing development insights.

---

# **📂 Documentation Index**

## **Shooter PID Tuner**
Automated, multi‑phase PID tuning for shooter subsystems.

- **What the PID Tuner Does**  
- **Quick Start Guide**  
- **Full Technical Report**  
- **How to Interpret the Tuning Report**  
- **Integration Guide for ShooterSubsystem**  
- **Troubleshooting & Best Practices**  

---

## **RRT Path Generator**
A flexible implementation of Rapidly‑Exploring Random Trees for autonomous path planning.

- **Introduction to RRT**  
- **How to Generate Paths**  
- **Path Visualization**  
- **Integrating RRT into Autonomous Commands**  
- **Advanced Options & Customization**  

---

## **QuestNav**
A navigation and decision‑making system for autonomous routines.

- **What Is QuestNav**  
- **Architecture Overview**  
- **Creating Navigation Nodes**  
- **Integrating with RobotContainer**  
- **Example Autonomous Routines**  

---

## **PhotonVision**
AprilTag‑based vision processing and field‑relative localization.

- **Overview — PhotonVision**  
- **Quick Start Guide**  
- **Pose Estimation & Field Localization**  
- **Integrating with VisionSystem**  
- **Debugging & Tuning**  

---

## **Regression Model Tools**
Tools for building and applying regression‑based control models.

- **Data Collection Workflow**  
- **Training a Regression Model**  
- **Using Regression Models in Robot Code**  
- **Example Use Cases**  
- **Tips for Improving Accuracy**  

---

## **General Utilities**
Shared tools and helper classes used across the repository.

- **Math Utilities**  
- **Logging Tools**  
- **Simulation Helpers**  
- **File I/O Utilities**  
- **Mentor Notes & Design Philosophy**  

**Mechanics**
- **Gear Ratio**  
- **Flywheel Model**  

---

# **🧭 How to Use This Repository**
1507Labs is designed for:

- **Mentors building reusable tools**  
- **Students learning advanced robotics concepts**  
- **Programmers exploring new architectures**  
- **Teams seeking long‑term maintainability**  

Each module includes:

- **Setup instructions**  
- **Code examples**  
- **Engineering rationale**  
- **Best practices**  
- **Troubleshooting guides**  

---

# **🛠 Contributing**
Contributions are welcome from mentors, students, and collaborators.

Before submitting changes:

- **Review the documentation for the relevant module**  
- **Follow the repository’s coding style**  
- **Include comments and examples**  
- **Update the Wiki when needed**  

---

# **🚀 Start Exploring**
Use the sidebar to navigate through active research areas.  
If you’re new, begin with:

**➡️ [[Shooter PID Tuner — Quick Start Guide|Shooter-PID-Tuner]]**

It’s the most complete example of the documentation style used throughout the Laboratory.