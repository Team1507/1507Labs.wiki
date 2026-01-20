# **Technical Report: CmdShooterPIDTuner Java Class**  
### *A Comprehensive Framework for Telemetry‑Driven PID + Feedforward Tuning in Shooter Subsystems*

---

**Navigation:**  
⬅️ [[Quick Start Guide|Shooter-PID-Tuner-Quick-Start]]  
➡️ [[How to Interpret the Report|Shooter-PID-Tuner-Report-Guide]]  

---

# **Executive Summary**
The `CmdShooterPIDTuner` Java class automates the process of tuning both **PID** and **feedforward** control for robotic shooter mechanisms. It replaces subjective, trial‑and‑error tuning with a deterministic, telemetry‑driven workflow that evaluates system behavior across a structured sequence of controlled test phases.

The tuner now includes advanced transient‑response analysis, including:

- **Initial Spike Metric** — detects aggressive acceleration at the start of spike phases  
- **Correction Spike Metric** — detects sharp corrective actions near the target RPM  
- **Steady‑State Feedforward Evaluation** — evaluates kV accuracy using the final 20 samples  
- **Failure Detection** — identifies insufficient kV, unreachable setpoints, or catastrophic under‑performance  
- **Phase‑Aware Filtering** — ignores slow‑down phases for spike‑based metrics and FF evaluation  

These enhancements allow the tuner to produce more accurate, actionable recommendations for both PID and feedforward gains.

---

# **1. Introduction**
Accurate shooter control requires a well‑tuned combination of **PID feedback** and **feedforward prediction**. Manual tuning is slow, inconsistent, and often fails to capture transient behavior such as overshoot, undershoot, or aggressive correction spikes.

The `CmdShooterPIDTuner` class solves these issues by:

- executing a deterministic sequence of test phases  
- collecting high‑resolution telemetry  
- analyzing transient and steady‑state behavior  
- generating actionable PID and FF recommendations  
- producing a complete, timestamped report  

The result is a repeatable, objective tuning process suitable for both real robots and simulation environments.

---

# **2. High‑Level Structure**

## **2.1 Major Components**
### **State Machine Controller**
Defines and executes a deterministic sequence of tuning phases, ensuring reproducible test conditions.

### **Telemetry Collector**
Captures timestamped samples of:

- setpoint  
- measured RPM  
- applied voltage  

Buffers reset at each phase to isolate analysis.

### **Data Analyzer**
Computes:

- overshoot / undershoot  
- rise time  
- settling time  
- oscillation duration  
- **initial spike metric**  
- **correction spike metric**  
- **steady‑state feedforward accuracy**  

### **Report Generator**
Formats per‑phase results, aggregates recommendations, and writes a timestamped report.

---

## **2.2 Member Variables and Helper Structures**

### **Phase Enumeration**
The tuner executes the following phases:

- **SLOW_UP_STEP**  
- **SLOW_DOWN_STEP**  
- **FAST_SPIKE_MAX**  
- **RECOVER1_SPIKE_MAX**  
- **RECOVER2_SPIKE_4_5**  
- **RECOVER3_SPIKE_4_5_REPEAT**  
- **DONE**

### **Sample Class**
Each telemetry sample records:

- time `t`  
- setpoint  
- measured RPM  
- applied voltage  

### **Aggregated Metrics**
The tuner tracks:

- maximum overshoot  
- average rise time  
- average settling time  
- spike metrics  
- feedforward severity  
- per‑phase PID recommendations  

---

# **3. State Machine and Phases**

## **3.1 Phase Purposes**
### **SLOW_UP_STEP**
Evaluates rise time, overshoot, and proportional gain sensitivity.

### **SLOW_DOWN_STEP**
Evaluates damping and undershoot behavior.  
**Spike metrics and feedforward evaluation are intentionally ignored here.**

### **FAST_SPIKE_MAX**
Instantly commands max RPM to expose:

- aggressive acceleration  
- transient overshoot  
- correction spikes  
- feedforward accuracy  

### **Recovery Spike Phases**
Repeated spike‑and‑recover cycles test:

- consistency  
- robustness  
- repeatability  

---

## **3.2 Transition Logic**
Each phase:

- resets telemetry  
- computes start/end setpoints  
- runs until a fixed duration elapses  
- triggers analysis and recommendation generation  

This deterministic structure ensures reproducibility.

---

# **4. Telemetry Collection and Analysis**

## **4.1 Telemetry Collection**
Each scheduler cycle, the tuner records:

- timestamp  
- setpoint  
- measured RPM  
- voltage  

Phase buffers are isolated to ensure clean analysis.

---

## **4.2 Metric Computation Algorithms**

### **Overshoot / Undershoot**
Measured relative to the phase’s target setpoint.

### **Rise Time**
Time to enter the ±50 RPM tolerance band (ignoring the first 200 ms).

### **Settling Time**
Time after which the system remains within the tolerance band.

### **Oscillation Duration**
Time between sign changes in the error signal.

---

## **4.3 New Transient‑Response Metrics**

### **Initial Spike Metric**
Measures the maximum positive acceleration (dRPM/dt) during the first 200 ms of a spike phase.

Used to detect:

- overly aggressive Kp  
- insufficient damping  
- unstable feedforward values  

Ignored during slow‑down phases.

---

### **Correction Spike Metric**
Measures the maximum absolute slope (|dRPM/dt|) **after entering the tolerance band**.

Detects:

- sharp corrective actions  
- over‑correction  
- instability near the target  

Ignored during slow‑down phases.

---

### **Steady‑State Feedforward Evaluation**
Uses the last 20 samples of each spike phase to compute:

- steady‑state RPM fraction  
- feedforward severity score  
- kV recommendation  

Ignored during slow‑down phases.

---

# **5. PID Recommendation Generation**

## **5.1 Rule‑Based Logic**
The tuner evaluates:

- overshoot  
- rise time  
- settling time  
- oscillation  
- **initial spike metric**  
- **correction spike metric**  

and produces recommendations such as:

- increase Kp  
- decrease Kp  
- add Kd  
- reduce Kd  
- stable response  

## **5.2 Aggregation**
The tuner selects the **most frequent** recommendation across all phases as the final PID suggestion.

---

# **6. Feedforward Recommendation Generation**

## **6.1 Steady‑State Evaluation**
The tuner compares steady‑state RPM to the target to determine whether:

- kV is too low  
- kV is too high  
- kV is correct  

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

- max overshoot  
- average rise time  
- average settling time  
- oscillation count  
- initial spike metrics  
- correction spike metrics  
- feedforward severity  
- PID and FF values used  

## **7.2 Output**
A timestamped text file is written to the robot or simulation filesystem.

---

# **8. Conclusion**
The updated `CmdShooterPIDTuner` provides a rigorous, telemetry‑driven framework for tuning both PID and feedforward control. With the addition of spike metrics, steady‑state FF evaluation, and phase‑aware filtering, the tuner now captures a far more complete picture of shooter dynamics.