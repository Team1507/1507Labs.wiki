**Navigation:**  
⬅️ [[Quick Start Guide|Shooter-PID-Tuner-Quick-Start]]  
➡️ [[Full Technical Report|Shooter-PID-Tuner-Technical-Report]]  

# **How to Interpret the Shooter PID Tuner Report**
### *Understanding Metrics, Recommendations, and System Behavior*

---

# **Overview**
After the Shooter PID Tuner completes its automated test sequence, it generates a timestamped text report. This report contains detailed telemetry analysis, per‑phase metrics, and a final PID recommendation.

This page explains **how to read the report**, what each metric means, and how to use the results to improve shooter performance.

---

# **1. Report Structure**
A typical report contains the following sections:

1. **Header Information**  
2. **Per‑Phase Analysis**  
3. **Per‑Phase PID Recommendations**  
4. **Aggregated Metrics**  
5. **Overall PID Recommendation**  
6. **PID Values Used During Test**  
7. **Timestamp and Duration**

Each section provides insight into how your shooter behaved during the tuning sequence.

---

# **2. Header Information**
The report begins with:

- Test timestamp  
- Max RPM used  
- Shooter subsystem name (if included)  
- Version or build information (optional)

This helps you track when the test was run and under what conditions.

---

# **3. Per‑Phase Analysis**
Each tuning phase (ramp‑up, ramp‑down, spike tests, recovery cycles) includes:

- **Phase name**  
- **Number of samples collected**  
- **Overshoot**  
- **Rise time**  
- **Settling time**  
- **Oscillation duration**  
- **Notes or warnings** (if applicable)

### **How to read these metrics:**

#### **Overshoot**
How far the shooter exceeded the target RPM.

- High overshoot → Kp too high  
- Low/no overshoot → good proportional control  

#### **Rise Time**
How long it took to reach the target RPM.

- Slow rise time → Kp too low  
- Fast rise time → good responsiveness  

#### **Settling Time**
How long it took to stabilize within ±50 RPM of the target.

- Long settling time → insufficient damping (Kd too low)  
- Short settling time → stable control  

#### **Oscillation Duration**
How long the shooter oscillated around the target RPM.

- Long oscillation → Kd too low or Kp too high  
- No oscillation → well‑damped system  

Each phase stresses the shooter differently, so you may see different behaviors at different RPM ranges.

---

# **4. Per‑Phase PID Recommendations**
After analyzing each phase, the tuner generates a recommendation such as:

- **“Reduce Kp”**  
- **“Increase Kp”**  
- **“Increase Kd”**  
- **“No change”**

These recommendations are based on rule‑based logic tied to the metrics above.

### **How to use them**
Look for patterns:

- If multiple phases say **“Reduce Kp”**, overshoot is your main issue.  
- If several phases say **“Increase Kd”**, oscillation is the problem.  
- If early phases say **“Increase Kp”** but later phases say **“Reduce Kp”**, your shooter may behave differently at low vs. high RPM.

This is why the tuner runs multiple phases — to expose behavior across the full operating range.

---

# **5. Aggregated Metrics**
This section summarizes the entire test:

- **Maximum overshoot across all phases**  
- **Average rise time**  
- **Average settling time**  
- **Number of oscillatory phases**  
- **Total test duration**  

### **How to interpret aggregated metrics**
- High average rise time → increase Kp  
- High average overshoot → reduce Kp or increase Kd  
- Many oscillatory phases → increase Kd  
- Long settling times → increase Kd or reduce Kp  

Aggregated metrics give you a “big picture” view of shooter behavior.

---

# **6. Overall PID Recommendation**
This is the most important part of the report.

The tuner selects the **most frequent** recommendation across all phases and outputs something like:

```
Overall PID Recommendation:
  Reduce Kp
```

This is the recommendation you should apply first.

### **Why frequency matters**
If 5 phases say “Reduce Kp” and 1 phase says “Increase Kd,” the dominant issue is proportional gain — not damping.

This prevents over‑correcting based on outlier behavior.

---

# **7. PID Values Used During the Test**
The report includes:

- Kp  
- Ki  
- Kd  
Feedforward
- Ks  
- Kv  

This helps you track:

- What values produced the observed behavior  
- How far you’ve adjusted from previous tests  
- Whether your tuning is converging  

---

# **8. What to Do After Reading the Report**

### **Step 1 — Apply the Overall Recommendation**
Adjust Kp or Kd based on the final suggestion.

### **Step 2 — Re‑run the Tuner**
The tuner is designed for **iterative refinement**.

### **Step 3 — Compare Reports**
Look for improvements in:

- Overshoot  
- Rise time  
- Settling time  
- Oscillation  

### **Step 4 — Stop When Stable**
You’re done when:

- Overshoot is minimal  
- Rise time is acceptable  
- Settling time is short  
- Oscillation is eliminated  

---

# **9. Example Interpretation**
If your report shows:

- High overshoot  
- Short rise time  
- Long oscillation  
- Long settling time  

Then the correct interpretation is:

- Kp is too high  
- Kd is too low  

The tuner will likely recommend:

- **Reduce Kp**  
- **Increase Kd**  

---

# **10. Summary**
The Shooter PID Tuner report provides a complete, data‑driven view of shooter performance. By understanding overshoot, rise time, settling time, and oscillation — and applying the tuner’s recommendations — you can achieve a stable, responsive, and competition‑ready shooter.