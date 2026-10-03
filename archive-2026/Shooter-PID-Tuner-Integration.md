> 🗄️ **Archived (2026).** This page describes 2026 RoboRIO code, saved at tag [`labs-2026-final`](https://github.com/Team1507/1507Labs/tree/labs-2026-final). It uses 2026 APIs and does not match current 1507Labs or 1507Base code. See [[Archive (2026)|Archive-2026]] for what carried over to 2027.

# **Shooter PID Tuner — Integration Guide**  
### *How to Integrate the CmdShooterPIDTuner with All ShooterSubsystem Tiers*

**Navigation:**  
⬅️ [[How to Interpret the Report|Shooter-PID-Tuner-Report-Guide]]  
➡️ [[Troubleshooting|Shooter-PID-Tuner-Troubleshooting]]

---

# **Overview**
The `CmdShooterPIDTuner` is a fully automated, telemetry‑driven tuning tool for FRC shooter mechanisms.  
To work correctly, it relies on a ShooterSubsystem that provides:

- Accurate wheel‑RPM measurement  
- Correct motor ↔ wheel conversion (GearRatio)  
- Physics‑accurate simulation (FlywheelModel) when available  
- Phoenix 6 closed‑loop control  
- A consistent control + telemetry API  

This guide explains how to integrate the tuner using **any of the four ShooterSubsystem constructor tiers**, how to configure simulation, and how to verify your setup before running the first test.

---

# **1. ShooterSubsystem Requirements**

The tuner interacts with your subsystem through a small, well‑defined API.  
Regardless of which constructor tier you use, your subsystem must provide:

---

## **1.1 Required Control Methods**

### **setTargetRPM(double wheelRPM)**  
Called every 20ms. Must:

- Convert wheel RPM → motor RPS using GearRatio  
- Command Phoenix 6 using `VelocityVoltage`  

If this conversion is wrong, all tuner metrics become invalid.

### **getTargetRPM()**  
Used for telemetry and debugging.

### **getShooterRPM()**  
Must return **wheel RPM**, not motor RPM.  
Used for:

- overshoot  
- rise time  
- settling time  
- oscillation  
- spike metrics  
- feedforward evaluation  

---

## **1.2 Required Telemetry Methods**

Your subsystem must expose:

- `getShooterVoltage()`  
- `getStatorCurrent()`  
- `getSupplyCurrent()`  
- `getClosedLoopError()`  

These support analysis, safety, and debugging.

---

## **1.3 Required Hardware Access**

### **getShooterMotor()**  
The tuner uses this to:

- read PID values  
- read feedforward values  
- compute recommended kV  
- detect catastrophic failures  

Must return the actual Phoenix 6 motor object.

---

## **1.4 Required Simulation Hook**

### **resetSimulationState()**  
Called at the start of every tuning run. Must reset:

- wheel RPM  
- motor RPS filters  
- voltage  
- command filters  
- any internal simulation state  

---

# **2. ShooterSubsystem Structure (Recommended)**

A clean ShooterSubsystem includes:

- Hardware (TalonFX)  
- Mechanics (GearRatio, FlywheelModel)  
- Optional model‑driven shooter logic  
- Simulation state  
- PID configuration  
- Telemetry helpers  

### **Recommended folder structure**
```
/subsystems/ShooterSubsystem.java
/mechanics/GearRatio.java
/mechanics/FlywheelModel.java
/shooter/model/ShooterModel.java
/shooter/data/ShotRecord.java
```

---

# **3. ShooterSubsystem Constructor Tiers**

The subsystem supports four constructor tiers.  
The tuner works with all of them, but each tier enables different capabilities.

---

## **3.1 Tier 1 — Basic Shooter (Quick Start Default)**

```java
new ShooterSubsystem(new TalonFX(1));
```

### **Capabilities**
- Closed‑loop velocity control  
- Basic telemetry  
- Fully compatible with the tuner  

### **Limitations**
- Assumes 1:1 GearRatio  
- No physics simulation  
- No model‑driven RPM prediction  

### **Use this tier when:**
- You want to run the tuner immediately  
- You don’t need simulation accuracy  
- You’re building a simple shooter  

---

## **3.2 Tier 2 — Model‑Driven Shooter**

```java
new ShooterSubsystem(
    shooterMotor,
    model,
    poseSupplier,
    targetPose
);
```

### **Capabilities**
- All Tier 1 capabilities  
- Adds model‑driven RPM prediction  
- Supports ML‑based or physics‑based shooter models  

### **Limitations**
- Still assumes 1:1 GearRatio  
- Simulation remains simplified  

### **Use this tier when:**
- You want automated shooting  
- You want dynamic RPM based on pose  

---

## **3.3 Tier 3 — GearRatio + Model‑Driven Shooter**

```java
new ShooterSubsystem(
    shooterMotor,
    ratio,
    model,
    poseSupplier,
    targetPose
);
```

### **Capabilities**
- All Tier 2 capabilities  
- Correct motor↔wheel conversion  
- Accurate RPM reporting  
- Accurate feedforward behavior  
- Accurate PID tuning  

### **Limitations**
- Simulation still simplified unless FlywheelModel is added  

### **Use this tier when:**
- Your shooter has a real gearbox  
- You want accurate tuning on real hardware  

---

## **3.4 Tier 4 — Full Physics Simulation (Recommended for Simulation)**

```java
new ShooterSubsystem(
    shooterMotor,
    ratio,
    flywheel,
    model,
    poseSupplier,
    targetPose
);
```

### **Capabilities**
- All Tier 3 capabilities  
- Physics‑accurate acceleration  
- Realistic steady‑state RPM  
- Friction + inertia modeling  
- Accurate spike metrics in simulation  
- Accurate feedforward evaluation in simulation  

### **Limitations**
- Requires correct FlywheelModel parameters  
- Requires correct GearRatio  

### **Use this tier when:**
- You want simulation to behave like the real robot  
- You want accurate tuning without hardware  

---

# **4. Adding the Tuner to Your Project**

## **Step 1 — Add the Command File**
Place `CmdShooterPIDTuner.java` in:

```
src/main/java/frc/robot/commands/
```

Recommended organization:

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

# **5. Simulation Integration (Critical)**

The tuner is designed to behave **identically** in simulation and on real hardware.  
To achieve this, your simulation loop must:

- Convert wheel RPM ↔ motor RPS  
- Apply PID + FF in simulation  
- Apply voltage slew rate  
- Apply sensor filtering  
- Apply command filtering  
- Update wheel RPM using FlywheelModel  

If any of these steps are missing, simulation tuning will not match real behavior.

---

# **6. Verifying Integration Before First Run**

Before running the tuner, verify:

### **GearRatio is correct**
- Spin the shooter at a known motor RPS  
- Confirm wheel RPM matches expected value  

### **FlywheelModel parameters are reasonable**
- In simulation, command a constant voltage  
- Confirm RPM stabilizes at a believable value  

### **PID control works**
- Command a fixed RPM  
- Confirm shooter reaches and holds it  

### **Simulation reset works**
- Run → stop → run again  
- RPM should start at 0  

### **Telemetry is correct**
Check:

- ActualRPM  
- TargetRPM  
- Voltage  
- ClosedLoopError  

---

# **7. Running the Tuner Safely**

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
- Log telemetry  
- Generate a report  

Treat it like a live‑fire test.

---

# **8. Retrieving and Using the Results**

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
- Don’t blindly apply the final summary  
- Don’t ignore the graph  
- Don’t ignore slow‑down vs. slow‑up differences  

The tuner gives you the data — **you** make the engineering decision.

---

# **9. Updating PID + Feedforward**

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

# **10. Best Practices**

### **Use a dedicated PID slot**
- Slot0 for tuning  
- Slot1 for competition  

### **Commit reports to version control**
Track shooter behavior over time.

### **Document final values**
Include date + tuner version.

---

# **11. Summary**
A correct integration gives you:

- Automated, repeatable PID tuning  
- Physics‑accurate simulation (when available)  
- Objective telemetry  
- Spike‑aware transient analysis  
- Feedforward evaluation  
- A complete report for documentation  

This produces a shooter that is **stable, predictable, and competition‑ready**.