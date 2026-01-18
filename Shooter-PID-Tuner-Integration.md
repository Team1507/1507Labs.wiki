**Navigation:**  
⬅️ [[How to Interpret the Report|Shooter-PID-Tuner-Report-Guide]]  
➡️ [[Troubleshooting|Shooter-PID-Tuner-Troubleshooting]]

# **Shooter PID Tuner — Integration Guide**
### *How to Integrate the CmdShooterPIDTuner into Your Robot Code*

---

# **Overview**
This guide explains how to integrate the `CmdShooterPIDTuner` into an FRC robot codebase using WPILib’s Command‑based framework.  
It focuses on **subsystem requirements**, **command setup**, **button bindings**, and **best practices** for safe and reliable operation.

This page is ideal for programmers who want to embed the tuner into their robot project in a clean, maintainable way.

---

# **1. ShooterSubsystem Requirements**
Before integrating the tuner, your shooter subsystem must provide a consistent API for:

- **setting the target RPM**  
- **reading the current RPM**  
- **accessing voltage and current telemetry**  
- **reading closed‑loop error**  
- **accessing the motor controller object**  

A typical subsystem should include:

```java
public void setTargetRPM(double rpm);
public double getShooterRPM();
public double getShooterVoltage();
public double getStatorCurrent();
public double getSupplyCurrent();
public double getClosedLoopError();
public TalonFX getShooterMotor(); // or equivalent
```

These methods allow the tuner to command the shooter, collect telemetry, and read PID values at the end of the test.

---

# **2. Adding the Tuner to Your Project**

## **Step 1 — Add the Command File**
Place the tuner command in:

```
src/main/java/frc/robot/commands/
```

Make sure the package declaration matches your project structure.

- **Organizing commands by subsystem**  
- **Keeping mentor utilities in a separate folder**  

---

## **Step 2 — Instantiate the Tuner in RobotContainer**
Inside `RobotContainer.java`, create an instance:

```java
private final CmdShooterPIDTuner shooterPidTuner =
    new CmdShooterPIDTuner(shooterSubsystem, /* maxRPM */ 5000);
```

Choose a `maxRPM` appropriate for your shooter’s safe operating range.

- **Choosing a safe max RPM**  
- **Testing at reduced RPM first**  

---

## **Step 3 — Bind the Tuner to a Controller Button**
Using the new WPILib button API:

```java
driverController.a().onTrue(shooterPidTuner);
```

Or using the legacy syntax:

```java
new JoystickButton(driverController, Button.kA.value)
    .whenPressed(shooterPidTuner);
```

Once triggered, the tuner takes full control of the shooter until the sequence completes.

- **Best practices for button bindings**  
- **Preventing accidental activation**  

---

# **3. Running the Tuner Safely**

## **Safety Checklist**
Before running the tuner:

- **Ensure the shooter is pointed safely**  
- **Clear all personnel from the area**  
- **Secure any loose game pieces**  
- **Open SmartDashboard/Shuffleboard**  

The tuner will spin the shooter at full speed and perform aggressive transient tests.

---

## **Telemetry Channels to Monitor**
The tuner publishes:

- **PIDTuner/ActualRPM**  
- **PIDTuner/TargetRPM**  
- **PIDTuner/Voltage**  
- **PIDTuner/StatorCurrent**  
- **PIDTuner/SupplyCurrent**  
- **PIDTuner/ClosedLoopError**  
- **PIDTuner Phase**  

These help you verify that the test is progressing normally.

---

# **4. Integrating the Results Into Your Code**

## **Step 1 — Read the Report**
After the test, retrieve the generated file:

- On robot: `/home/lvuser/...`  
- In simulation: project root directory  

The report includes:

- **per‑phase metrics**  
- **per‑phase recommendations**  
- **overall PID recommendation**  

---

## **Step 2 — Update PID Values**
Apply the tuner’s final recommendation:

- **Reduce Kp for overshoot**  
- **Increase Kp for slow rise time**  
- **Increase Kd for oscillation**  

Update your motor controller’s PID slot accordingly.

---

## **Step 3 — Re‑run the Tuner**
The tuner is designed for **iterative refinement**.

Run → Adjust → Run again  
until:

- **overshoot is minimal**  
- **settling time is short**  
- **oscillation is eliminated**  

---

# **5. Best Practices for Integration**

## **Use a Dedicated PID Slot**
Keep your tuning values separate from competition values:

- **Slot0 for tuning**  
- **Slot1 for competition**  

This prevents accidental overwrites.

---

## **Commit Reports to Version Control**
Store tuning reports in your repository:

- **Track shooter behavior over time**  
- **Compare tuning across seasons**  

---

## **Document Final Values**
Add comments in your subsystem:

```java
// Tuned on 2026-01-15 using CmdShooterPIDTuner
// Final values: Kp=0.12, Ki=0.0, Kd=0.001
```

- **Improves long‑term maintainability**  

---

# **6. Summary**
Integrating the Shooter PID Tuner into your robot code provides:

- **Automated, repeatable PID tuning**  
- **Objective telemetry‑driven analysis**  
- **Clear recommendations for Kp and Kd**  
- **A complete tuning report for documentation**  

This tool dramatically reduces tuning time and improves shooter consistency across matches and hardware configurations.