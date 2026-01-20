# **Shooter PID Tuner — Integration Guide**  
### *How to Integrate the CmdShooterPIDTuner with GearRatio, FlywheelModel, and Modern ShooterSubsystems*

**Navigation:**  
⬅️ [[How to Interpret the Report|Shooter-PID-Tuner-Report-Guide]]  
➡️ [[Troubleshooting|Shooter-PID-Tuner-Troubleshooting]]

---

# **Overview**
The `CmdShooterPIDTuner` is a fully automated, telemetry‑driven tuning tool for FRC shooter mechanisms.  
To work correctly, it relies on a **modern shooter architecture** that provides:

- **Accurate RPM measurement**  
- **Correct motor ↔ wheel conversion (GearRatio)**  
- **Physics‑accurate simulation (FlywheelModel)**  
- **Phoenix 6 closed‑loop control**  
- **A clean, consistent ShooterSubsystem API**

This guide explains **exactly how to integrate the tuner**, what your subsystem must provide, and how to verify your integration before running the first test.

---

# **1. ShooterSubsystem Requirements (Deep Dive)**

The tuner interacts with your subsystem in a very specific way.  
It:

- Commands RPM setpoints  
- Reads actual RPM  
- Reads voltage and current  
- Reads closed‑loop error  
- Reads PID/FF values from the motor  
- Resets simulation state  
- Relies on GearRatio + FlywheelModel for simulation accuracy  

Below is a detailed breakdown of each requirement and *why* it matters.

---

## **1.1 Required Control Methods**

### **setTargetRPM(double wheelRPM)**  
The tuner calls this **every 20ms** to command the shooter.

Your implementation must:

- Convert wheel RPM → motor RPS using `GearRatio`
- Pass the motor RPS into Phoenix 6’s `VelocityVoltage` control mode

If this conversion is wrong, the tuner’s entire analysis becomes invalid.

---

### **getTargetRPM()**  
Used for telemetry and debugging.

---

### **getShooterRPM()**  
The tuner uses this to compute:

- overshoot  
- rise time  
- settling time  
- oscillation  
- spike metrics  
- feedforward accuracy  

This must return **wheel RPM**, not motor RPM.

---

## **1.2 Required Telemetry Methods**

### **getShooterVoltage()**  
Used to compute acceleration and feedforward behavior.

### **getStatorCurrent() / getSupplyCurrent()**  
Used for debugging and safety monitoring.

### **getClosedLoopError()**  
Displayed live during tuning.

---

## **1.3 Required Hardware Access**

### **getShooterMotor()**  
The tuner uses this to:

- read PID values  
- read feedforward values  
- compute recommended kV adjustments  
- detect catastrophic failures  

This must return the actual Phoenix 6 motor object.

---

## **1.4 Required Simulation Hooks**

### **resetSimulationState()**  
The tuner calls this at the start of every run.

Your implementation must reset:

- wheel RPM  
- motor RPS filters  
- voltage  
- command filters  
- any internal simulation state  

If this is missing, simulation results will be corrupted.

---

## **1.5 Required Mechanical Model**

### **GearRatio**  
Defines motor ↔ wheel conversion.

If this is wrong:

- RPM readings are wrong  
- kV tuning is wrong  
- spike metrics are wrong  
- feedforward evaluation is wrong  

### **FlywheelModel**  
Provides physics‑accurate:

- acceleration  
- steady‑state RPM  
- friction modeling  
- inertia modeling  

The tuner relies on this for:

- realistic spike behavior  
- realistic rise time  
- realistic feedforward evaluation  
- correct catastrophic failure detection  

Without FlywheelModel, simulation tuning is meaningless.

---

# **2. ShooterSubsystem Structure (Recommended)**

A clean ShooterSubsystem should contain:

- **Hardware** (TalonFX)  
- **Mechanics** (GearRatio, FlywheelModel)  
- **Model‑based shooter logic** (optional)  
- **Simulation state**  
- **PID configuration**  
- **Telemetry helpers**  

### **Recommended folder structure**
```
/src/main/java/frc/robot/subsystems/ShooterSubsystem.java
/src/main/java/frc/robot/mechanics/GearRatio.java
/src/main/java/frc/robot/mechanics/FlywheelModel.java
/src/main/java/frc/robot/shooter/model/ShooterModel.java
/src/main/java/frc/robot/shooter/data/ShotRecord.java
```

---

# **3. Adding the Tuner to Your Project**

## **Step 1 — Add the Command File**
Place `CmdShooterPIDTuner.java` in:

```
src/main/java/frc/robot/commands/
```

### **Recommended organization**
```
commands/tools/CmdShooterPIDTuner.java
```

---

## **Step 2 — Instantiate the Tuner**

```java
private final CmdShooterPIDTuner shooterPidTuner =
    new CmdShooterPIDTuner(shooterSubsystem, /* maxRPM */ 5000);
```

### **Choosing maxRPM**
- Use your shooter’s real maximum  
- Start lower for early testing  
- Increase once confident in safety  

---

## **Step 3 — Bind to a Button**

```java
driverController.a().onTrue(shooterPidTuner);
```

### **Best practices**
- Use a hidden button or two‑button combo  
- Never bind to a match‑critical button  
- Disable in competition builds  

---

# **4. Simulation Integration (Critical)**

The tuner is designed to work **identically** in simulation and on real hardware.  
To achieve this, your simulation loop must:

- Convert wheel RPM ↔ motor RPS  
- Apply PID + FF in simulation  
- Apply voltage slew rate  
- Apply sensor filtering  
- Apply command filtering  
- Update wheel RPM using FlywheelModel  

### **Simulation loop checklist**
Your `simulationPeriodic()` must:

- Compute motor RPS from wheel RPM  
- Apply sensor filtering  
- Apply command filtering  
- Compute desired voltage from PID + FF  
- Apply voltage slew rate  
- Clamp voltage to ±12V  
- Update wheel RPM using `flywheel.stepRPM()`  

If any of these steps are missing, simulation tuning will not match real behavior.

---

# **5. Verifying Integration Before First Run**

Before running the tuner, verify:

### **5.1 GearRatio is correct**
- Spin the shooter at a known motor RPS  
- Confirm wheel RPM matches expected value  

### **5.2 FlywheelModel parameters are reasonable**
- In simulation, command a constant voltage  
- Confirm RPM stabilizes at a believable value  

### **5.3 PID control works**
- Command a fixed RPM  
- Confirm shooter reaches and holds it  

### **5.4 Simulation reset works**
- Run the robot  
- Stop it  
- Run again  
- Confirm RPM starts at 0  

### **5.5 Telemetry is correct**
Check SmartDashboard:

- ActualRPM  
- TargetRPM  
- Voltage  
- ClosedLoopError  

If any of these look wrong, fix them before running the tuner.

---

# **6. Running the Tuner Safely**

### **Safety checklist**
- Shooter pointed safely  
- No game pieces loaded  
- No people near the robot  
- Dashboard open  
- Battery charged  

### **What the tuner will do**
- Ramp up  
- Ramp down  
- Spike to max RPM  
- Perform recovery spikes  
- Log all telemetry  
- Generate a report  

Treat it like a live‑fire test.

---

# **7. Retrieving and Using the Results**

### **Report location**
- **Real robot:** `/home/lvuser/...`  
- **Simulation:** project root  

### **What to read**
- Graph (AdvantageScope/Elastic)  
- Per‑phase metrics  
- Spike metrics  
- Feedforward evaluation  
- Final summary  

### **What NOT to do**
- Do not blindly apply the final summary  
- Do not ignore the graph  
- Do not ignore slow‑down vs. slow‑up differences  

The tuner gives you the data — **you** make the engineering decision.

---

# **8. Updating PID + Feedforward**

### **Typical adjustments**
- Overshoot → reduce Kp  
- Slow rise time → increase Kp  
- Oscillation → increase Kd  
- Correction spike → reduce Kp or add Kd  
- Low steady‑state fraction → increase kV  
- High steady‑state fraction → decrease kV  

### **Iterate**
Run → Adjust → Run again  
Stop when:

- Overshoot minimal  
- Rise time acceptable  
- Settling time short  
- Correction spikes small  
- Steady‑state fraction near 1.0  

---

# **9. Best Practices**

### **Use a dedicated PID slot**
- Slot0 for tuning  
- Slot1 for competition  

### **Commit reports to version control**
Track shooter behavior over time.

### **Document final values**
Include date + tuner version.

---

# **10. Summary**
A correct integration gives you:

- Automated, repeatable PID tuning  
- Physics‑accurate simulation  
- Objective telemetry  
- Spike‑aware transient analysis  
- Feedforward evaluation  
- A complete report for documentation  

This produces a shooter that is **stable, predictable, and competition‑ready**.