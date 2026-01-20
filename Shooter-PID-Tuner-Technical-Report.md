**Navigation:**  
⬅️ [[Quick Start Guide|Shooter-PID-Tuner-Quick-Start]]  
➡️ [[How to Interpret the Report|Shooter-PID-Tuner-Report-Guide]]  

# **Technical Report: CmdShooterPIDTuner Java Class**  
### *A Comprehensive Framework for Telemetry‑Driven PID Tuning in Shooter Subsystems*

---

## **Executive Summary**
The `CmdShooterPIDTuner` Java class automates the process of PID controller tuning for robotic shooter mechanisms, addressing the limitations of manual, heuristic, and trial‑and‑error approaches commonly used in competitive robotics. By executing a deterministic sequence of control phases, collecting high‑resolution telemetry, and applying algorithmic analysis to system responses, the class produces precise, data‑driven PID recommendations tailored to the behavior of the specific shooter hardware under test.

This document provides a detailed technical breakdown of the class’s architecture, operational workflow, data structures, analysis algorithms, and engineering rationale. It is intended for software engineers, controls developers, and robotics teams seeking to integrate, extend, or validate the tuner within their own systems.

---

# **1. Introduction**
Accurate PID tuning is essential for achieving stable, responsive, and repeatable performance in shooter subsystems. Traditional tuning methods—manual adjustments, subjective observation, and iterative guesswork—are time‑consuming, inconsistent, and often fail to capture the full dynamics of the system.

The `CmdShooterPIDTuner` class resolves these challenges by providing a structured, telemetry‑driven workflow. It leverages:

- a deterministic state machine  
- phase‑based data collection  
- algorithmic analysis  

to evaluate system behavior under controlled conditions. The result is a repeatable, objective tuning process that produces actionable recommendations and a comprehensive summary report.

This approach is particularly valuable when tuning across different hardware configurations, environmental conditions, or advanced control strategies such as feedforward augmentation.

---

# **2. High‑Level Structure**

## **2.1 Major Components and Interactions**
The class is organized into four tightly integrated modules:

### **State Machine Controller**
Implements a deterministic, phase‑based workflow. Each phase defines a specific setpoint profile and transition condition, ensuring consistent and reproducible test conditions.

### **Telemetry Collector**
Samples key system variables—timestamp, setpoint, measured RPM, and applied voltage—once per scheduler cycle. Buffers are cleared at each phase transition to ensure phase‑specific analysis.

### **Data Analyzer**
Processes telemetry to compute overshoot, rise time, settling time, and oscillation duration. Threshold‑based logic is used to detect key events such as entering the tolerance band or crossing the setpoint.

### **Report Generator**
Aggregates per‑phase results, synthesizes PID recommendations, and formats the final output into a timestamped text report. Supports both robot and simulation environments.

These components interact through well‑defined control flow:  
phase transitions trigger telemetry resets, analysis routines run at phase completion, and results propagate to the report generator.

---

## **2.2 Member Variables and Helper Structures**

### **Phase Enumeration**
Defines the sequence of tuning phases:

- **SLOW_UP_STEP** – Ramped increase to evaluate rise time and overshoot  
- **SLOW_DOWN_STEP** – Ramped decrease to evaluate settling and undershoot  
- **FAST_SPIKE_MAX** – Instant spike to max RPM to expose transient behavior  
- **RECOVER1_SPIKE_MAX** – Recovery spike after controlled deceleration  
- **RECOVER2_SPIKE_4_5** – Spike to 80% of max RPM for mid‑range evaluation  
- **RECOVER3_SPIKE_4_5_REPEAT** – Repeat of 80% spike to confirm consistency  
- **DONE** – Terminal state for summary and report generation  

### **Sample Class**
Stores per‑timestamp telemetry:

- time `t`  
- commanded setpoint  
- measured RPM  
- applied voltage  

### **Aggregated Metrics**
Tracks:

- maximum overshoot  
- average rise time  
- average settling time  
- per‑phase PID recommendations  

These structures ensure efficient data handling and provide a foundation for future extensions.

---

# **3. State Machine and Phases**

## **3.1 Phase Definitions and Engineering Rationale**
Each phase is designed to expose specific control characteristics:

### **SLOW_UP_STEP**
Gradually increases the setpoint in 1/5 increments of max RPM.  
Reveals rise time, overshoot tendencies, and proportional gain sensitivity.

### **SLOW_DOWN_STEP**
Gradually decreases the setpoint.  
Highlights settling behavior, undershoot, and damping characteristics.

### **FAST_SPIKE_MAX**
Instantly commands maximum RPM.  
Stresses the control loop, revealing bandwidth limitations and potential instability.

### **RECOVER1_SPIKE_MAX / RECOVER2_SPIKE_4_5 / RECOVER3_SPIKE_4_5_REPEAT**
Repeated spike‑and‑recover cycles to evaluate:

- consistency  
- robustness  
- repeatability under aggressive transients  

### **DONE**
Final state used for aggregation and report generation.

---

## **3.2 Phase Logic and Transition Conditions**

### **Entry Logic**
- Reset telemetry buffers  
- Record phase start time  
- Compute start and end setpoints  

### **Execution Logic**
- Compute setpoint using linear interpolation (ramp phases) or constant target (spike phases)  
- Command shooter RPM  
- Record telemetry once per scheduler cycle  

### **Exit Logic**
- Ramp phases end after a fixed ramp + hold duration  
- Spike phases end after a fixed maximum test duration  

### **Transition Examples**
- Completion of all ramp‑up steps → transition to full ramp‑down  
- Ramp‑down completion → transition to `FAST_SPIKE_MAX`  
- Spike completion → transition to recovery cycles  

This deterministic structure ensures repeatability and enables automated batch tuning.

---

# **4. Telemetry Collection and Analysis**

## **4.1 Telemetry Collection Workflow**
During each phase, the tuner records:

- timestamp  
- commanded setpoint  
- measured RPM  
- applied voltage  

Telemetry is sampled once per scheduler cycle (typically ~20 ms).  
Each phase maintains its own buffer to ensure clean, isolated analysis.

---

## **4.2 Metric Computation Algorithms**

### **Overshoot**
Maximum positive deviation of measured RPM above the target.

### **Rise Time**
Time required for measured RPM to enter the tolerance band (±50 RPM).

### **Settling Time**
Time after which the system remains within the tolerance band without leaving it again.

### **Oscillation Duration**
Time between sign changes in the error signal after entering the tolerance band.

These metrics are computed using threshold‑based event detection.  
The algorithms are intentionally simple, robust, and deterministic—ideal for real‑time robotics environments.

---

# **5. PID Recommendation Generation**

## **5.1 Rule‑Based Logic and Aggregation**
After each phase, the tuner applies rule‑based logic:

- Large overshoot → reduce **Kp** or increase **Kd**  
- Slow rise time → increase **Kp**  
- Long settling time → increase **Kp** or **Kd**  
- Oscillation → increase **Kd**  
- Stable response → no change  

Each phase contributes a recommendation string.

The tuner aggregates these and selects the **most frequent** recommendation as the overall PID suggestion.  
This ensures the final recommendation reflects dominant system behavior rather than isolated anomalies.

---

## **5.2 Engineering Considerations**
The recommendation engine is designed for extensibility. Future enhancements may include:

- feedforward tuning  
- nonlinear PID adaptation  
- gain scheduling  
- weighted recommendation voting  
- integration with telemetry visualization tools  

---

# **6. Final Summary and Report Generation**

## **6.1 Aggregated Metrics and Formatting**
At test completion, the tuner computes:

- maximum overshoot  
- average rise time  
- average settling time  
- number of oscillatory phases  
- total test duration  
- PID and feedforward values used  

These metrics are formatted into a structured summary.

---

## **6.2 Report Output and Review Procedures**
The final report includes:

- per‑phase analysis  
- per‑phase PID recommendations  
- aggregated metrics  
- overall PID recommendation  
- timestamped file output  

Reports are saved to the robot’s filesystem (or simulation directory) with unique timestamps for traceability and historical comparison.

---

# **7. Conclusion**
The `CmdShooterPIDTuner` class provides a rigorous, repeatable, and data‑driven approach to PID tuning for shooter mechanisms. Its deterministic state machine, structured telemetry collection, and algorithmic analysis significantly reduce the guesswork and time investment associated with manual tuning.

The automated recommendation engine and comprehensive reporting framework empower engineers to achieve optimal control performance across diverse hardware configurations and operating conditions. Future extensions may include adaptive control algorithms, cloud‑based analysis, and enhanced telemetry visualization.