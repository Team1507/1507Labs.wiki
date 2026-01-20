# **Shooter PID Tuner — Quick Start Guide (Updated for GearRatio + FlywheelModel)**  
### *Implementing the CmdShooterPIDTuner with Physics‑Accurate Simulation*

**Navigation:**  
➡️ [[Overview – Shooter PID Tuner|Shooter-PID-Tuner]]  
➡️ [[Full Technical Report|Shooter-PID-Tuner-Technical-Report]]

---

# **Overview**
The `CmdShooterPIDTuner` is an automated, telemetry‑driven PID tuning command designed for modern FRC shooter subsystems.  
This updated guide reflects the **new required architecture**, including:

- **GearRatio** (motor ↔ wheel conversion)  
- **FlywheelModel** (physics‑based simulation)  
- **ShooterSubsystem** updates  
- **Accurate simulation of voltage, inertia, friction, and gearbox behavior**

This guide walks you through integrating the tuner, running it, and interpreting the generated report.

---

# **1. Prerequisites**

## **Required Subsystem Architecture**
Your `ShooterSubsystem` must now include:

- A **TalonFX** (or similar) motor controller  
- A **GearRatio** object describing the gearbox  
- A **FlywheelModel** describing inertia, Kv, Kt, friction, etc.  
- A **ShooterModel** (optional, for model‑driven RPM control)  
- A **PoseSupplier** (optional, for model‑driven RPM control)

### **Minimum Required Methods**
Your subsystem must expose:

- `setTargetRPM(double wheelRPM)`  
- `getTargetRPM()`  
- `getShooterRPM()`  
- `getShooterVoltage()`  
- `getStatorCurrent()`  
- `getSupplyCurrent()`  
- `getClosedLoopError()`  
- `getShooterMotor()`  
- `resetSimulationState()` *(required for simulation)*

### **Simulation Requirements**
If running in simulation:

- `FlywheelModel` **must** be provided  
- `GearRatio` **must** be correct  
- The subsystem must update simulated wheel RPM using the model  
- Voltage slew rate, sensor filtering, and command filtering must be implemented (as in your subsystem)

---

# **2. Creating the Required Mechanics Objects**

## **2.1 GearRatio**
```java
public static final GearRatio GEARBOX = GearRatio.gearBox(2, 1);
```

## **2.2 FlywheelModel**
```java
public static final FlywheelModel FLYWHEEL = new FlywheelModel(
    /* inertia */ 0.00032,
    /* motorKv */ 533, 
    /* motorKt */ 0.018,
    /* resistance */ 0.09,
    /* frictionTorque */ 0.01,
    GEARBOX
);
```

These values must match your real shooter.

---

# **3. ShooterSubsystem Integration**

Your subsystem must:

- Convert wheel RPM ↔ motor RPS using `GearRatio`
- Apply PID + FF using Phoenix 6
- Simulate wheel RPM using `FlywheelModel` when in simulation
- Provide telemetry to the tuner

### **Example Constructor**
```java
public ShooterSubsystem() {
    this.shooterMotor = new TalonFX(1);
    this.ratio = ShooterConstants.GEARBOX;
    this.flywheel = ShooterConstants.FLYWHEEL;
    this.model = new ShooterModel();
    this.poseSupplier = new RobotPoseSupplier();
    this.targetPose = new Pose2d();

    configurePID();
}
```

### **Simulation Loop**
Your subsystem must update simulated wheel RPM:

```java
simWheelRPM = flywheel.stepRPM(simWheelRPM, simVoltage, dt);
```

This is essential for the tuner to behave realistically in simulation.

---

# **4. Adding the Tuner to Your Project**

## **Step 1 — Add the Command**
Place `CmdShooterPIDTuner.java` in:

```
src/main/java/frc/robot/commands/
```

## **Step 2 — Instantiate the Tuner**
In `RobotContainer`:

```java
private final CmdShooterPIDTuner shooterTuner =
    new CmdShooterPIDTuner(shooterSubsystem, /* maxRPM */ 5000);
```

## **Step 3 — Bind to a Button**
```java
driverController.a().onTrue(shooterTuner);
```

When pressed, the tuner takes full control of the shooter until the sequence completes.

---

# **5. Running the Tuning Sequence**

## **Before Running**
- Ensure shooter is safe to spin at full speed  
- Open AdvantageScope or Elastic Dashboard  
- Clear the area  

## **During the Test**
The tuner will automatically:

1. Ramp up in 5 steps  
2. Ramp down in 5 steps  
3. Perform a max‑RPM spike  
4. Perform recovery spikes  
5. Generate a full report  

No manual input is required.

## **Live Telemetry**
The tuner publishes:

- `PIDTuner/ActualRPM`  
- `PIDTuner/TargetRPM`  
- `PIDTuner/Voltage`  
- `PIDTuner/StatorCurrent`  
- `PIDTuner/SupplyCurrent`  
- `PIDTuner/ClosedLoopError`  
- `PIDTuner Phase`  

---

# **6. Retrieving the Report**

## **Real Robot**
```
/home/lvuser/shooter_pid_report_YYYY-MM-DD_HH-mm-ss.txt
```

## **Simulation**
```
shooter_pid_report_YYYY-MM-DD_HH-mm-ss.txt
```

The report includes:

- Per‑phase overshoot, rise time, settling time  
- Initial spike + correction spike  
- Feedforward evaluation  
- PID recommendations  
- Final summary  

---

# **7. Applying the Results**

## **Step 1 — Read the Final Summary**
The tuner outputs:

```
Overall PID Recommendation:
  Increase Kp by ~10%
```

## **Step 2 — Update Gains**
Modify your Phoenix 6 Slot0 gains accordingly.

## **Step 3 — Re‑run the Tuner**
Repeat until:

- Overshoot is minimal  
- Rise time is acceptable  
- Settling time is short  
- Correction spikes are small  
- Oscillation is eliminated  

---

# **8. Troubleshooting**

### **Shooter does not reach setpoint**
- kV too low  
- GearRatio incorrect  
- FlywheelModel parameters inaccurate  

### **Overshoot is large**
- Kp too high  
- kV too high  
- FrictionTorque too low in simulation  

### **Rise time is slow**
- Kp too low  
- kV too low  

### **Correction spike is large**
- Kp too high  
- Add Kd  

---

# **9. Summary**
This updated Quick Start Guide reflects the modern architecture of the Shooter PID Tuner:

- **GearRatio required**  
- **FlywheelModel required**  
- **Accurate simulation required**  
- **Updated ShooterSubsystem API**  
- **Improved spike detection and feedforward evaluation**  

The tuner now provides a far more realistic, physics‑driven tuning workflow that produces reliable, competition‑ready PID and feedforward values.