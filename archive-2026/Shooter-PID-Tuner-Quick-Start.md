> 🗄️ **Archived (2026).** This page describes 2026 RoboRIO code, saved at tag [`labs-2026-final`](https://github.com/Team1507/1507Labs/tree/labs-2026-final). It uses 2026 APIs and does not match current 1507Labs or 1507Base code. See [[Archive (2026)|Archive-2026]] for what carried over to 2027.

# **Shooter PID Tuner — Quick Start Guide**  
### *Run the CmdShooterPIDTuner in 2 Minutes*

**Navigation:**  
➡️ [[Overview – Shooter PID Tuner|Shooter-PID-Tuner]]  
➡️ [[Integration Guide|Shooter-PID-Tuner-Integration]]  
➡️ [[Full Technical Report|Shooter-PID-Tuner-Technical-Report]]

---

# **Overview**
The `CmdShooterPIDTuner` automatically runs your shooter through a structured sequence of ramp‑ups, ramp‑downs, and spike tests, then generates a detailed report with PID + Feedforward recommendations.

This Quick Start Guide shows you **how to add the tuner, run it, and retrieve the report** using the simplest possible shooter subsystem:

```java
new ShooterSubsystem(new TalonFX(1));
```

For advanced subsystem setups (GearRatio, FlywheelModel, model‑driven shooting, simulation accuracy), see the **Integration Guide**.

---

# **1. Add the Tuner Command**

Place the command file in:

```
src/main/java/frc/robot/commands/
```

Ensure the package declaration matches your project.

---

# **2. Instantiate the Tuner**

In `RobotContainer.java`:

```java
private final CmdShooterPIDTuner shooterTuner =
    new CmdShooterPIDTuner(shooterSubsystem, /* maxRPM */ 5000);
```

Choose a safe `maxRPM` for your shooter.

---

# **3. Bind the Tuner to a Button**

Modern WPILib syntax:

```java
driverController.a().onTrue(shooterTuner);
```

Once pressed, the tuner **takes full control** of the shooter until the sequence completes.

---

# **4. Run the Tuning Sequence**

## **Before Running**
- Ensure the shooter is pointed safely  
- Clear the area  
- Open AdvantageScope or Elastic Dashboard  

## **During the Test**
The tuner automatically:

1. Ramps up in 5 steps  
2. Ramps down in 5 steps  
3. Performs a max‑RPM spike  
4. Runs recovery spikes  
5. Generates a full report  

No manual input required.

## **Live Telemetry**
The tuner publishes:

- `PIDTuner/ActualRPM`  
- `PIDTuner/TargetRPM`  
- `PIDTuner/Voltage`  
- `PIDTuner/StatorCurrent`  
- `PIDTuner/SupplyCurrent`  
- `PIDTuner/ClosedLoopError`  
- `PIDTuner Phase`  

Use these to confirm the test is progressing normally.

---

# **5. Retrieve the Report**

## **On a real robot**
```
/home/lvuser/shooter_pid_report_YYYY-MM-DD_HH-mm-ss.txt
```

## **In simulation**
```
shooter_pid_report_YYYY-MM-DD_HH-mm-ss.txt
```

The report includes:

- Per‑phase metrics  
- Spike analysis  
- Feedforward evaluation  
- PID recommendations  
- Final summary  

---

# **6. Apply the Results**

## **Step 1 — Read the Final Summary**
Example:

```
Overall PID Recommendation:
  Increase Kp by ~10%
```

## **Step 2 — Update Your Gains**
Modify your Phoenix 6 Slot0 values accordingly.

## **Step 3 — Re‑run the Tuner**
Repeat until:

- Overshoot is low  
- Rise time is acceptable  
- Settling time is short  
- Correction spikes are small  
- Oscillation is eliminated  

---

# **7. Important Note: Read the Graph Too**
The final summary is helpful, but **not the whole story**.

Always review:

- The RPM graph (AdvantageScope / Elastic)  
- Per‑phase behavior  
- Spike metrics  
- Feedforward steady‑state fraction  

The best tuning decisions come from combining **graph + per‑phase data + summary**.

---

# **8. Summary**
You now know how to:

- Add the tuner  
- Bind it to a button  
- Run the full test sequence  
- Retrieve the report  
- Apply the recommendations  

For subsystem requirements, simulation details, and advanced configurations (GearRatio, FlywheelModel, ShooterModel), see the **Integration Guide**.