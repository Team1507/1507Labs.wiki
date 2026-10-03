> 🗄️ **Archived (2026).** This page describes 2026 RoboRIO code, saved at tag [`labs-2026-final`](https://github.com/Team1507/1507Labs/tree/labs-2026-final). It uses 2026 APIs and does not match current 1507Labs or 1507Base code. See [[Archive (2026)|Archive-2026]] for what carried over to 2027.

# **📘 Adding Autos to RobotContainer**

Autos are selected using a `SendableChooser<Command>`.

Inside `RobotContainer`:

```java
private final SendableChooser<Command> autoChooser = new SendableChooser<>();
```

Populate it:

```java
private void configureAutoChooser() {

    autoChooser.setDefaultOption(
        "Auto Do Nothing",
        Commands.print("Doing nothing")
    );

    autoChooser.addOption(
        "One Piece Auto",
        OnePieceAuto.build(drivetrain)
    );

    autoChooser.addOption(
        "Two Piece Auto",
        TwoPieceAuto.build(drivetrain)
    );

    SmartDashboard.putData("Auto Mode", autoChooser);
}
```

Return the selected auto:

```java
public Command getAutonomousCommand() {
    return autoChooser.getSelected();
}
```

### **Why this structure works**
- Autos are modular  
- Students can add/remove routines easily  
- Dashboard selection is clean  
- RobotContainer stays uncluttered  