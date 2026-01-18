**Navigation:**  
➡️ [[Overview - Shooter PID Tuner|Shooter-PID-Tuner]]  
➡️ [[Full Technical Report|Shooter-PID-Tuner-Technical-Report]]

# **Shooter PID Tuner — Quick Start Guide**
### *Implementing the CmdShooterPIDTuner*

---

# **Overview**
The `CmdShooterPIDTuner` is a self‑contained command designed to automate PID tuning for a shooter subsystem. This guide explains how to integrate the tuner into an FRC robot codebase, run the tuning sequence, and retrieve the generated report.

---

# **1. Prerequisites**

## **Required Subsystems and Hardware**
A functional `ShooterSubsystem` with:

- A motor controller supporting closed‑loop velocity control  
- Methods for setting target RPM and reading actual RPM  
- Access to voltage, current, and closed‑loop error telemetry  

## **Required Software**
- WPILib Command‑based project  
- Phoenix 6 (if using TalonFX)  
- SmartDashboard or Shuffleboard for monitoring  

## **ShooterSubsystem Requirements**
Your subsystem must expose the following methods (names may vary):

- `setTargetRPM(double rpm)`  
- `getShooterRPM()`  
- `getShooterVoltage()`  
- `getStatorCurrent()`  
- `getSupplyCurrent()`  
- `getClosedLoopError()`  
- `getShooterMotor()` *(for reading PID values at the end)*  

If your subsystem already supports closed‑loop velocity control, you’re ready to proceed.

---

# **2. Adding the Tuner to Your Project**

## **Step 1 — Add the Command File**
Place `CmdShooterPIDTuner.java` into:

```
src/main/java/frc/robot/commands/
```

Ensure the package declaration matches your project structure.

---

## **Step 2 — Instantiate the Command**
In `RobotContainer.java`, add:

```java
private final CmdShooterPIDTuner shooterPidTuner =
    new CmdShooterPIDTuner(shooterSubsystem, /* maxRPM */ 5000);
```

Choose a `maxRPM` appropriate for your shooter.

---

## **Step 3 — Bind to a Button**
Add a button binding so you can trigger the tuning sequence:

```java
driverController.a().onTrue(shooterPidTuner);
```

Or using the older syntax:

```java
new JoystickButton(driverController, Button.kA.value)
    .whenPressed(shooterPidTuner);
```

When pressed, the tuner will take full control of the shooter until the sequence completes.

---

# **3. Running the Tuning Sequence**

## **Step 1 — Prepare the Robot**
- Ensure the shooter is safe to spin at full speed  
- Clear the area  
- Open SmartDashboard/Shuffleboard to monitor telemetry  

## **Step 2 — Start the Tuner**
Press the assigned button.

The tuner will:

1. Step through ramp‑up phases  
2. Step through ramp‑down phases  
3. Perform spike tests  
4. Execute recovery cycles  
5. Automatically stop and generate a report  

No manual intervention is required.

## **Step 3 — Monitor Progress**
The tuner publishes live telemetry:

- `PIDTuner/ActualRPM`  
- `PIDTuner/TargetRPM`  
- `PIDTuner/Voltage`  
- `PIDTuner/StatorCurrent`  
- `PIDTuner/SupplyCurrent`  
- `PIDTuner/ClosedLoopError`  
- `PIDTuner Phase`  

This helps you verify that the test is running correctly.

---

# **4. Retrieving the Report**

## **Where the Report Is Saved**
**On a real robot:**
```
/home/lvuser/shooter_pid_report_YYYY-MM-DD_HH-mm-ss.txt
```

**In simulation:**
```
shooter_pid_report_YYYY-MM-DD_HH-mm-ss.txt
```

## **What the Report Contains**
- Per‑phase metrics  
- Per‑phase PID recommendations  
- Aggregated overshoot, rise time, settling time  
- PID values used during the test  
- Overall PID recommendation  
- Timestamp and test duration  

This file becomes your primary reference for adjusting PID gains.

---

# **5. Applying the Results**

## **Step 1 — Read the Overall Recommendation**
The report ends with:

```
Overall PID Recommendation:
  <suggestion>
```

This is the dominant recommendation across all phases.

## **Step 2 — Adjust PID Values**
Update your shooter’s PID slot (Slot0 for Phoenix 6) based on the recommendation:

- Reduce **Kp** if overshoot is high  
- Increase **Kp** if rise time is slow  
- Increase **Kd** if oscillation is detected  
- Leave values unchanged if stable  

## **Step 3 — Re‑run the Tuner**
Repeat the test until:

- Overshoot is minimal  
- Rise time is acceptable  
- Settling time is short  
- Oscillation is eliminated  

The tuner is designed for iterative refinement.

---

# **6. Troubleshooting**

### **Shooter does not reach setpoint**
- Check motor inversion  
- Verify PID slot configuration  
- Ensure feedforward values are reasonable  

### **Report shows extreme overshoot**
- Kp is too high  
- Shooter may have mechanical lag or low inertia  

### **Rise time is consistently slow**
- Kp is too low  
- Feedforward may need adjustment  

### **Oscillation detected**
- Increase Kd  
- Reduce Kp if oscillation persists  

---

# **7. Summary**
The `CmdShooterPIDTuner` provides a fully automated, telemetry‑driven PID tuning workflow. By integrating it into your robot code, you gain:

- Repeatable test conditions  
- Objective performance metrics  
- Automated PID recommendations  
- A complete tuning report for documentation  

This tool dramatically reduces tuning time and improves shooter consistency across matches and hardware configurations.