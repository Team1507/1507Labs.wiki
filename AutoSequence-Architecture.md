# **📘 How the AutoSequence Builder Works**

The AutoSequence builder is a **mentor‑provided architectural layer** that students extend with new actions.

At its core, AutoSequence:

- Stores a list of commands  
- Provides fluent methods like `.moveTo()`  
- Builds a final `SequentialCommandGroup`  

Example:

```java
new AutoSequence(drivetrain)
    .moveTo(Nodes.Start.CENTER)
    .moveTo(Nodes.Hub.APPROACH_FRONT)
    .score()
    .build();
```

### **Mentor‑Provided Features**
- `.moveTo(Pose2d)`  
- `.waitSeconds(double)`  
- `.build()`  

### **Student‑Provided Features**
- `.score()`  
- `.intake()`  
- `.shoot()`  
- `.moveThrough()`  
- `.parallel()`  
- `.race()`  

This separation ensures the architecture remains stable while students own the creative logic.