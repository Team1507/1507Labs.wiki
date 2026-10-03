> 🗄️ **Archived (2026).** This page describes 2026 RoboRIO code, saved at tag [`labs-2026-final`](https://github.com/Team1507/1507Labs/tree/labs-2026-final). It uses 2026 APIs and does not match current 1507Labs or 1507Base code. See [[Archive (2026)|Archive-2026]] for what carried over to 2027.

# **Technical Report: CmdShooterPIDTuner Java Class**  
### *A Comprehensive Framework for Telemetry‑Driven PID + Feedforward Tuning in Modern Shooter Subsystems*

---

**Navigation:**  
⬅️ [[Quick Start Guide|Shooter-PID-Tuner-Quick-Start]]  
➡️ [[How to Interpret the Report|Shooter-PID-Tuner-Report-Guide]]  

---

# **Executive Summary**
The `CmdShooterPIDTuner` is a fully automated, telemetry‑driven tuning framework for FRC shooter subsystems. It replaces subjective, trial‑and‑error tuning with a deterministic sequence of controlled tests that evaluate both **PID feedback** and **feedforward prediction**.

The tuner now supports:

- **Transient‑response metrics** (initial spike, correction spike)  
- **Steady‑state feedforward evaluation**  
- **Phase‑aware filtering** (slow‑down phases excluded from spike/FF analysis)  
- **Failure detection** (insufficient kV, unreachable setpoints, catastrophic under‑performance)  
- **Physics‑accurate simulation** when paired with `FlywheelModel`  
- **Flexible ShooterSubsystem architectures** via multiple constructors  

These enhancements produce more accurate, actionable recommendations and allow the tuner to operate consistently across real hardware and simulation.

---

# **1. Introduction**
Shooter mechanisms require precise control to achieve consistent scoring performance. This control depends on:

- **PID feedback** for stability and responsiveness  
- **Feedforward prediction** for accurate steady‑state RPM  

Manual tuning is slow, inconsistent, and often fails to capture transient behavior such as:

- overshoot  
- undershoot  
- oscillation  
- aggressive correction spikes  
- feedforward drift  

The `CmdShooterPIDTuner` solves these issues by:

- executing a deterministic sequence of test phases  
- collecting high‑resolution telemetry  
- analyzing transient and steady‑state behavior  
- generating PID + FF recommendations  
- producing a complete, timestamped report  

The tuner is compatible with:

- **Basic shooters**  
- **GearRatio‑aware shooters**  
- **Model‑driven shooters**  
- **Physics‑accurate simulated shooters**  

depending on which constructor of `ShooterSubsystem` is used.

---

# **2. High‑Level Architecture**

## **2.1 Major Components**
### **State Machine Controller**
Executes a deterministic sequence of phases:

- slow ramp‑up  
- slow ramp‑down  
- max‑RPM spike  
- recovery spikes  

Each phase isolates a specific aspect of shooter behavior.

---

### **Telemetry Collector**
Samples:

- timestamp  
- setpoint  
- measured RPM  
- applied voltage  

Telemetry is stored per‑phase to ensure clean analysis.

---

### **Data Analyzer**
Computes:

- overshoot / undershoot  
- rise time  
- settling time  
- oscillation duration  
- **initial spike metric**  
- **correction spike metric**  
- **steady‑state feedforward fraction**  
- **failure detection thresholds**  

---

### **Report Generator**
Produces:

- per‑phase analysis  
- per‑phase PID recommendations  
- per‑phase FF recommendations  
- aggregated metrics  
- final PID + FF recommendations  
- timestamped output file  

---

# **2.2 ShooterSubsystem Compatibility and Constructor Tiers (Capabilities + Limitations)**

The `CmdShooterPIDTuner` is designed to work with a flexible `ShooterSubsystem` that supports multiple constructor tiers.  
Each tier adds new capabilities while remaining fully compatible with the tuner.  
Teams can start simple and progressively add more advanced features without changing how the tuner is invoked.

Below are the four supported tiers, each with its **capabilities** and **limitations**.

---

## **Tier 1 — Basic Shooter (Quick Start Default)**

```java
new ShooterSubsystem(new TalonFX(1));
```

### **Capabilities**
- Closed‑loop velocity control  
- Basic telemetry (RPM, voltage, current)  
- Fully compatible with the PID tuner  
- Easiest setup for new teams  
- Works on real hardware immediately  

### **Limitations**
- Assumes a 1:1 GearRatio  
- No physics‑accurate simulation  
- No model‑driven RPM prediction  
- Feedforward tuning still works, but simulation behavior is simplified  

This is the constructor used in the **Quick Start Guide**.

---

## **Tier 2 — Model‑Driven Shooter**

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
- Enables dynamic RPM control based on robot pose or distance  

### **Limitations**
- Still assumes a 1:1 GearRatio  
- Simulation remains simplified unless FlywheelModel is added  
- Model‑driven logic is optional and ignored if not used  

This tier is ideal for automated shooting systems.

---

## **Tier 3 — GearRatio + Model‑Driven Shooter**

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
- Accurate PID tuning behavior  
- Tuner metrics (overshoot, rise time, steady‑state fraction) now reflect real shooter physics  

### **Limitations**
- Simulation still simplified unless FlywheelModel is provided  
- Does not simulate inertia or friction  

This tier is recommended for any real robot with a non‑1:1 gearbox.

---

## **Tier 4 — Full Physics Simulation (Recommended for Simulation)**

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
- Friction modeling  
- Inertia modeling  
- Voltage‑based simulation  
- Accurate spike metrics in simulation  
- Accurate feedforward evaluation in simulation  
- Simulation behavior matches real hardware more closely  

### **Limitations**
- Requires correct FlywheelModel parameters  
- Requires correct GearRatio  
- Slightly more complex to configure  

This tier provides the **best possible simulation environment** for the tuner.

---

## **Summary (Narrative Form)**

A **Tier 1** subsystem gives you the fastest path to running the tuner, with minimal setup.  
A **Tier 2** subsystem adds intelligent RPM prediction but still uses simplified mechanics.  
A **Tier 3** subsystem introduces accurate gearbox modeling, significantly improving tuning accuracy.  
A **Tier 4** subsystem adds full physics simulation, enabling the tuner to behave identically in simulation and on real hardware.

Each tier builds on the previous one, and the tuner works correctly with all of them.  
Teams can start simple and upgrade their subsystem architecture over time without changing how the tuner is invoked.

---

# **3. State Machine and Phases**

## **3.1 Phase Purposes**
### **SLOW_UP_STEP**
- Evaluates rise time  
- Detects overshoot  
- Validates proportional gain  
- Performs catastrophic failure checks (kV too low)  

### **SLOW_DOWN_STEP**
- Evaluates damping  
- Detects undershoot  
- Measures settling behavior  
- **Spike metrics and FF evaluation are ignored here**  

### **FAST_SPIKE_MAX**
- Commands max RPM instantly  
- Exposes aggressive acceleration  
- Measures initial spike  
- Measures correction spike  
- Evaluates feedforward accuracy  

### **RECOVER1 / RECOVER2 / RECOVER3**
- Repeated spike‑and‑recover cycles  
- Validate consistency  
- Validate robustness  
- Validate repeatability  

---

## **3.2 Transition Logic**
Each phase:

1. Resets telemetry  
2. Computes start and end setpoints  
3. Runs for a fixed duration  
4. Triggers analysis  
5. Advances to the next phase  

This ensures reproducibility across runs.

---

# **4. Telemetry Collection and Analysis**

## **4.1 Telemetry Collection**
Each scheduler cycle, the tuner records:

- time  
- setpoint  
- measured RPM  
- voltage  

Telemetry is isolated per phase.

---

## **4.2 Core Metrics**

### **Overshoot / Undershoot**
Difference between measured RPM and target.

### **Rise Time**
Time to enter ±50 RPM of target (ignoring first 200 ms).

### **Settling Time**
Time after which RPM remains within tolerance.

### **Oscillation Duration**
Time between sign changes in error.

---

## **4.3 Transient‑Response Metrics**

### **Initial Spike Metric**
Maximum positive acceleration (dRPM/dt) during the first 200 ms.

Used to detect:

- overly aggressive Kp  
- insufficient damping  
- unstable feedforward  

Ignored during slow‑down phases.

---

### **Correction Spike Metric**
Maximum absolute slope (|dRPM/dt|) after entering the tolerance band.

Used to detect:

- sharp corrective actions  
- over‑correction  
- instability near the target  

Ignored during slow‑down phases.

---

### **Steady‑State Feedforward Evaluation**
Uses the last 20 samples of each spike phase to compute:

- steady‑state RPM fraction  
- feedforward severity  
- kV recommendation  

Ignored during slow‑down phases.

---

## **4.4 Failure Detection**
The tuner detects:

- **catastrophic failure** (<20% of target RPM)  
- **severe under‑performance** (<50% of target RPM)  
- **moderate under‑performance** (<90% of target RPM)  

In these cases, the tuner:

- aborts the test  
- outputs a failure report  
- recommends a new kV  

---

# **5. PID Recommendation Logic**

## **5.1 Per‑Phase Recommendations**
Based on:

- overshoot  
- rise time  
- settling time  
- oscillation  
- initial spike  
- correction spike  

Possible outputs:

- increase Kp  
- decrease Kp  
- add Kd  
- reduce Kd  
- stable response  

---

## **5.2 Aggregation**
The tuner selects the **most frequent** recommendation across all phases as the final PID suggestion.

This prevents outliers from dominating the result.

---

# **6. Feedforward Recommendation Logic**

## **6.1 Steady‑State Fraction**
Computed as:

```
steadyRPM / targetRPM
```

Interpretation:

- < 0.95 → kV too low  
- > 1.05 → kV too high  
- ~1.0 → kV correct  

---

## **6.2 Severity Scoring**
Each spike phase contributes a severity score based on:

- steady‑state error  
- overshoot  
- rise time  

The highest‑severity category becomes the final FF recommendation.

---

# **7. Final Summary and Report Generation**

## **7.1 Aggregated Metrics**
The final report includes:

- total phases  
- total duration  
- max overshoot  
- average rise time  
- average settling time  
- oscillation count  
- initial spike metrics  
- correction spike metrics  
- feedforward severity  
- PID + FF values used  

---

## **7.2 Output**
A timestamped text file is written to:

### **Real robot**
```
/home/lvuser/shooter_pid_report_YYYY-MM-DD_HH-mm-ss.txt
```

### **Simulation**
```
shooter_pid_report_YYYY-MM-DD_HH-mm-ss.txt
```

---

# **8. Conclusion**
The updated `CmdShooterPIDTuner` provides a rigorous, telemetry‑driven framework for tuning both PID and feedforward control. With:

- transient‑response metrics  
- steady‑state FF evaluation  
- phase‑aware filtering  
- failure detection  
- flexible subsystem compatibility  
- physics‑accurate simulation support  

the tuner now captures a complete picture of shooter dynamics and produces highly reliable tuning recommendations.