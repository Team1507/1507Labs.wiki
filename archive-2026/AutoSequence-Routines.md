> 🗄️ **Archived (2026).** This page describes 2026 RoboRIO code, saved at tag [`labs-2026-final`](https://github.com/Team1507/1507Labs/tree/labs-2026-final). It uses 2026 APIs and does not match current 1507Labs or 1507Base code. See [[Archive (2026)|Archive-2026]] for what carried over to 2027.

# **📘 Writing Autonomous Routines with AutoSequence**

Autonomous routines live in:

```
src/main/java/frc/robot/auto/routines/
```

Each routine is a simple class with a static `build()` method:

```java
public class OnePieceAuto {

    public static Command build(CommandSwerveDrivetrain drivetrain) {

        return new AutoSequence(drivetrain)
            .moveTo(Nodes.Start.CENTER)
            .moveTo(Nodes.Hub.APPROACH_FRONT)
            .score()
            .moveTo(Nodes.Depot.PICKUP_LEFT)
            .intake()
            .moveTo(Nodes.Park.CENTER)
            .build();
    }
}
```

### **Why this is powerful**
- Uses named Nodes  
- Reads like a strategy document  
- Easy to modify  
- Easy to test  
- Easy for students to understand  

Students can create as many routines as they want by composing actions.