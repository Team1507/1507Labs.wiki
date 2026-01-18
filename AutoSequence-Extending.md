# **📘 Extending AutoSequence (Student Guide)**

Students extend the AutoSequence builder by adding new fluent actions.

Inside `AutoSequence.java`, they will see TODOs like:

```java
public AutoSequence score() {
    // TODO: Implement scoring command
    return this;
}
```

Students fill these in with real commands:

```java
public AutoSequence score() {
    steps.add(new ScoreCommand(shooterSubsystem));
    return this;
}
```

### **Common Actions Students Add**
- **score()** — run shooter sequence  
- **intake()** — run intake  
- **shoot()** — fire preloaded game piece  
- **outtake()** — eject  
- **moveThrough(Pose2d...)** — multi‑waypoint navigation  
- **parallel(Command...)** — run actions simultaneously  
- **race(Command...)** — run until one finishes  

### **Design Principles**
- Each method should add **one command**  
- Each method should return `this`  
- Keep actions small and composable  
- Use Nodes for all field positions  

This gives students ownership of the autonomous “vocabulary.”