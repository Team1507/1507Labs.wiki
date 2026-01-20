# **Shooter PID Tuner — Integration Guide**  
### *How to Integrate the CmdShooterPIDTuner with GearRatio, FlywheelModel, and Modern ShooterSubsystems*

**Navigation:**  
⬅️ [[How to Interpret the Report|Shooter-PID-Tuner-Report-Guide]]  
➡️ [[Troubleshooting|Shooter-PID-Tuner-Troubleshooting]]

---

# **Overview**
The `CmdShooterPIDTuner` is a fully automated, telemetry‑driven tuning tool for FRC shooter mechanisms.  
This guide explains how to integrate the tuner into a modern shooter architecture that uses:

- **GearRatio** for clean motor/output conversions  
- **FlywheelModel** for physics‑based simulation  
- **ShooterSubsystem** with Phoenix 6 closed‑loop control  
- **WPILib Command‑based structure**

This page focuses on **integration**, not tuning theory.  
If you want to understand the report, see the Report Guide.  
If you want the deep internals, see the Technical Report.

---

# **1. ShooterSubsystem Requirements**

Your `ShooterSubsystem` must provide a consistent API so the tuner can:

- Command the shooter  
- Read telemetry  
- Access PID + FF configuration  
- Reset simulation state  

A modern subsystem should include:

### **Required control methods**
- **setTargetRPM(double rpm)**  
- **getTargetRPM()**  
- **getShooterRPM()**  

### **Required telemetry**
- **getShooterVoltage()**  
- **getStatorCurrent()**  
- **getSupplyCurrent()**  
- **getClosedLoopError()**  

### **Required hardware access**
- **getShooterMotor()** — used to read PID/FF values at the end of the test  

### **Required simulation hooks**
- **resetSimulationState()** — clears wheel RPM, voltage, filters, etc.  

### **Required mechanical model**
Your subsystem must be constructed with:

- **GearRatio** — defines motor ↔ wheel conversion  
- **FlywheelModel** — provides physics‑accurate acceleration and steady‑state prediction  

This ensures the tuner behaves identically in simulation and on real hardware.

---

# **2. Adding the Tuner to Your Project**

## **Step 1 — Add the Command File**
Place `CmdShooterPIDTuner.java` into:

```
src/main/java/frc/robot/commands/
```

Keep your project organized:

- **commands/shooter** for shooter‑related commands  
- **commands/tools** for utilities like the tuner  

---

## **Step 2 — Instantiate the Tuner in RobotContainer**

```java
private final CmdShooterPIDTuner shooterPidTuner =
    new CmdShooterPIDTuner(shooterSubsystem, /* maxRPM */ 5000);
```

### **Choosing maxRPM**
- **Use your real shooter’s safe maximum**  
- **Start lower (e.g., 3000) for early testing**  
- **Increase once confident in mechanical safety**  

---

## **Step 3 — Bind the Tuner to a Controller Button**

### **Modern WPILib syntax**
```java
driverController.a().onTrue(shooterPidTuner);
```

### **Legacy syntax**
```java
new JoystickButton(driverController, Button.kA.value)
    .whenPressed(shooterPidTuner);
```

### **Best practices**
- **Bind to a hidden or two‑button combo**  
- **Never bind to a match‑critical button**  
- **Disable during competition**  

Once triggered, the tuner **takes full control** of the shooter until the sequence completes.

---

# **3. Running the Tuner Safely**

## **Safety Checklist**
Before running:

- **Shooter pointed in a safe direction**  
- **No people or objects near the flywheel**  
- **No game pieces loaded**  
- **SmartDashboard/Shuffleboard open**  

The tuner will:

- Ramp the shooter  
- Spike to max RPM  
- Perform aggressive recovery cycles  

Treat it like a live‑fire test.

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

These help confirm the test is progressing normally.

---

# **4. Retrieving and Using the Results**

## **Where the Report Is Saved**
### **Real robot**
```
/home/lvuser/shooter_pid_report_YYYY-MM-DD_HH-mm-ss.txt
```

### **Simulation**
```
shooter_pid_report_YYYY-MM-DD_HH-mm-ss.txt
```

---

## **How to Use the Report**
The report contains:

- **Per‑phase metrics**  
- **Per‑phase PID recommendations**  
- **Feedforward evaluation**  
- **Spike metrics**  
- **Aggregated summary**  
- **Final recommendation**  

### **IMPORTANT**  
The final summary is **not** the only thing you should read.

You must evaluate:

- **The graph (AdvantageScope/Elastic)**  
- **Per‑phase behavior**  
- **Spike metrics**  
- **Slow‑down vs. slow‑up differences**  
- **Steady‑state fraction**  

The tuner gives you the data — **you** make the engineering decision.

---

# **5. Updating Your Shooter’s PID + Feedforward**

## **Step 1 — Apply the Final Recommendation**
Typical adjustments:

- **Reduce Kp** for overshoot  
- **Increase Kp** for slow rise time  
- **Increase Kd** for oscillation or correction spikes  
- **Adjust kV** if steady‑state fraction is too low or too high  

---

## **Step 2 — Re‑run the Tuner**
The tuner is designed for **iterative refinement**:

**Run → Adjust → Run again**

Stop when:

- **Overshoot is minimal**  
- **Rise time is acceptable**  
- **Settling time is short**  
- **Correction spikes are small**  
- **Steady‑state fraction is near 1.0**  

---

# **6. Best Practices for Integration**

## **Use a Dedicated PID Slot**
- **Slot0 for tuning**  
- **Slot1 for competition**  

Prevents accidental overwrites.

---

## **Commit Reports to Version Control**
- **Track shooter behavior over time**  
- **Compare tuning across seasons**  
- **Diagnose mechanical degradation**  

---

## **Document Final Values**
```java
// Tuned on 2026-01-19 using CmdShooterPIDTuner
// Final values: Kp=0.013, Ki=0.0, Kd=0.0, kV=0.135
```

- **Improves maintainability**  
- **Helps future programmers**  

---

# **7. Summary**
Integrating the Shooter PID Tuner gives your team:

- **Automated, repeatable PID testing**  
- **Physics‑accurate simulation via FlywheelModel**  
- **Objective telemetry and spike metrics**  
- **Clear PID + FF recommendations**  
- **A complete report for documentation and debugging**  

This workflow dramatically reduces tuning time and produces a shooter that is **stable, predictable, and competition‑ready**.