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