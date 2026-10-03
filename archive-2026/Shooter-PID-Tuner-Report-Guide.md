> 🗄️ **Archived (2026).** This page describes 2026 RoboRIO code, saved at tag [`labs-2026-final`](https://github.com/Team1507/1507Labs/tree/labs-2026-final). It uses 2026 APIs and does not match current 1507Labs or 1507Base code. See [[Archive (2026)|Archive-2026]] for what carried over to 2027.

# **How to Interpret the Shooter PID Tuner Report**
### *Understanding Metrics, Transients, and How to Make the Right Tuning Decisions*

**Navigation:**  
⬅️ [[Quick Start Guide|Shooter-PID-Tuner-Quick-Start]]  
➡️ [[Full Technical Report|Shooter-PID-Tuner-Technical-Report]]  

---

# **Overview**
When the Shooter PID Tuner finishes its automated test sequence, it generates a timestamped text report containing:

- detailed telemetry analysis  
- per‑phase metrics  
- spike‑based transient detection  
- feedforward evaluation  
- a final PID + FF recommendation  

However, **the report is only one part of the tuning process**.

To make the best tuning decisions, you should always consider **three sources of truth together**:

1. **The graph** (AdvantageScope or Elastic)  
2. **The per‑phase report data**  
3. **The final summary recommendation**

The final summary is important — but it intentionally simplifies the system’s behavior.  
Sometimes the *most important clues* appear in:

- the shape of the RPM curve  
- the spike metrics  
- the behavior of specific phases  
- the consistency (or inconsistency) across phases  

This page explains how to interpret all of these pieces together.

---

# **1. Report Structure**
A typical report contains:

1. **Header Information**  
2. **Per‑Phase Analysis**  
3. **Per‑Phase PID Recommendations**  
4. **Feedforward Evaluation**  
5. **Aggregated Metrics**  
6. **Overall PID Recommendation**  
7. **Overall Feedforward Recommendation**  
8. **PID/FF Values Used**  
9. **Timestamp and Duration**

Each section contributes a different part of the full picture.

---

# **2. Why the Graph Matters**
The graph (AdvantageScope or Elastic) shows **the real shape of the control loop’s behavior**, including:

- how aggressively the shooter accelerates  
- whether it overshoots and snaps back  
- whether it oscillates subtly  
- whether the feedforward is too high or too low  
- whether the PID loop is correcting smoothly or sharply  

Some behaviors are **visible in the graph but subtle in the numbers**, such as:

- a tiny overshoot followed by a sharp correction  
- a slow, lazy rise that technically enters the tolerance band  
- a feedforward value that is “close” but consistently under‑targets  
- a correction spike that happens too quickly to see in raw RPM values  

The tuner now computes **initial spike** and **correction spike** metrics to quantify these, but the graph still provides the most intuitive understanding.

**Always read the graph first, then the report.**

---

# **3. Per‑Phase Analysis**
Each phase includes:

- **Overshoot / undershoot**  
- **Rise time**  
- **Settling time**  
- **Oscillation duration**  
- **Initial spike metric**  
- **Correction spike metric**  
- **Feedforward evaluation (when applicable)**  
- **PID recommendation for that phase**

### **How to interpret these metrics**

#### **Overshoot**
How far the shooter exceeded the target.

- High overshoot → Kp too high or kV too high  
- Low/no overshoot → good proportional control  

#### **Rise Time**
How quickly the shooter reaches the target.

- Slow → Kp too low  
- Fast → good responsiveness  

#### **Settling Time**
How long it takes to stabilize.

- Long → insufficient damping (Kd too low)  
- Short → stable  

#### **Oscillation Duration**
How long the shooter crosses the target back and forth.

- Long → Kd too low or Kp too high  
- None → well‑damped  

#### **Initial Spike Metric**
Measures aggressive acceleration in the first 200 ms.

- Very high → Kp too high or kV too high  
- Moderate → normal shooter acceleration  

#### **Correction Spike Metric**
Measures sharp corrective actions near the target.

- High → Kp too high or missing Kd  
- Low → smooth convergence  

**Important:**  
Slow‑down phases naturally produce negative slopes, so correction spikes in those phases are **ignored**.

---

# **4. Why Per‑Phase Recommendations Matter**
Each phase stresses the shooter differently:

- low‑RPM behavior  
- high‑RPM behavior  
- spike behavior  
- recovery behavior  

If multiple phases agree, that’s a strong signal.  
If phases disagree, that’s also meaningful — it may indicate:

- nonlinear shooter behavior  
- feedforward mismatch  
- mechanical drag at certain speeds  
- insufficient damping at high RPM  

Patterns matter more than individual lines.

---

# **5. Aggregated Metrics**
The tuner computes:

- maximum overshoot  
- average rise time  
- average settling time  
- oscillation count  
- spike metrics  
- feedforward severity  

These give a **big‑picture** view, but they intentionally smooth out details.

For example:

- A single phase may show a dangerous correction spike  
- A spike phase may reveal feedforward drift  
- A slow‑down phase may show undershoot that the summary ignores  

This is why aggregated metrics should be read **after** reviewing per‑phase data.

---

# **6. Final PID and Feedforward Recommendations**
The tuner selects the **most frequent** recommendation across all phases.

This is useful, but it is not the whole story.

### **Why the final summary can miss important details**
- It does not include spike metrics  
- It does not include FF severity  
- It does not include phase‑specific anomalies  
- It does not include graph‑visible behavior  
- It intentionally simplifies the system’s behavior  

**The final summary is a starting point — not the full diagnosis.**

---

# **7. How to Make the Best Tuning Decision**
To tune correctly, follow this order:

### **Step 1 — Look at the graph**
Identify:

- overshoot shape  
- correction sharpness  
- oscillation  
- feedforward drift  
- nonlinear behavior  

### **Step 2 — Read the per‑phase data**
Look for:

- consistent overshoot  
- slow rise time  
- long settling time  
- high correction spikes  
- FF under‑ or over‑performance  

### **Step 3 — Read the aggregated metrics**
Confirm the big‑picture trends.

### **Step 4 — Read the final summary**
Apply the dominant recommendation.

### **Step 5 — Make an informed decision**
Use **all three sources**:

- Graph  
- Per‑phase data  
- Final summary  

This produces the most accurate tuning outcome.

---

# **8. Example Interpretation**
If the graph shows:

- a small overshoot  
- followed by a sharp downward correction  

And the report shows:

- overshoot = 0  
- correction spike = high  
- rise time = good  
- settling time = long  

Then the correct interpretation is:

- Kp is slightly too high  
- Kd is too low  
- Feedforward is probably fine  

Even if the **final summary** only says:

```
Increase Kd
```

you should still consider reducing Kp slightly because the graph and spike metrics reveal the full story.

---

# **9. Summary**
The Shooter PID Tuner provides a powerful, data‑driven tuning workflow — but the **best results come from combining all available information**:

- the graph  
- the per‑phase metrics  
- the aggregated metrics  
- the final summary  

The final summary is important, but it cannot capture every nuance.  
By reading the entire report and the graph together, you can make precise, confident tuning decisions and achieve a stable, competition‑ready shooter.