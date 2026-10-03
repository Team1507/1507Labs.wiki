> 🗄️ **Archived (2026).** This page describes 2026 RoboRIO code, saved at tag [`labs-2026-final`](https://github.com/Team1507/1507Labs/tree/labs-2026-final). It uses 2026 APIs and does not match current 1507Labs or 1507Base code. See [[Archive (2026)|Archive-2026]] for what carried over to 2027.

# **Shooter PID Tuner — Troubleshooting Guide**  
### *Diagnosing Common Issues Across All ShooterSubsystem Tiers*

**Navigation:**  
⬅️ [[Integration Guide|Shooter-PID-Tuner-Integration]]  
⬅️ [[Back to Shooter PID Tuner Overview|Shooter-PID-Tuner]]

---

# **Overview**
This guide helps you diagnose and resolve issues that may occur when running the Shooter PID Tuner.  
Because the ShooterSubsystem now supports **four constructor tiers**, some issues only apply to certain configurations.

This guide includes troubleshooting for:

- Basic shooters (Tier 1)  
- Model‑driven shooters (Tier 2)  
- GearRatio‑aware shooters (Tier 3)  
- Full physics simulation shooters (Tier 4)  

If your shooter behaves unexpectedly, produces unusual telemetry, or generates confusing recommendations, this guide will help you identify the root cause.

---

# **1. Shooter Does Not Reach Setpoint**

### **Symptoms**
- RPM plateaus far below target  
- Shooter never enters the tolerance band  
- Voltage stays low or fluctuates  

### **Possible Causes**
- Motor inversion incorrect  
- PID slot misconfigured  
- Feedforward (kV) too low  
- Mechanical friction or binding  
- **Tier 3–4:** Incorrect GearRatio  
- **Tier 4:** FlywheelModel inertia or friction unrealistic  

### **Fixes**
- Verify motor inversion  
- Confirm PID slot and gains  
- Increase kV  
- Inspect belts, bearings, and wheel alignment  
- **Tier 3–4:** Validate GearRatio  
- **Tier 4:** Adjust FlywheelModel inertia/friction  

---

# **2. Extreme Overshoot**

### **Symptoms**
- RPM spikes far above target  
- Oscillation before settling  
- Report repeatedly recommends “Reduce Kp”  

### **Possible Causes**
- Kp too high  
- Feedforward too strong  
- **Tier 4:** FlywheelModel inertia too low (sim only)  

### **Fixes**
- Reduce Kp  
- Increase Kd for damping  
- Reduce kV slightly  
- **Tier 4:** Increase inertia in FlywheelModel  

---

# **3. Slow Rise Time**

### **Symptoms**
- Shooter takes too long to reach target  
- Report recommends “Increase Kp”  
- Voltage stays low even when RPM is far below target  

### **Possible Causes**
- Kp too low  
- Feedforward too low  
- Current limiting enabled  
- Battery voltage sag  
- **Tier 4:** FlywheelModel inertia too high  

### **Fixes**
- Increase Kp  
- Increase kV  
- Check current limits  
- Use a fully charged battery  
- **Tier 4:** Reduce inertia in FlywheelModel  

---

# **4. Oscillation or Instability**

### **Symptoms**
- RPM oscillates around target  
- Settling time is long  
- Report recommends “Increase Kd”  

### **Possible Causes**
- Kd too low  
- Kp too high  
- Mechanical imbalance  
- **Tier 4:** Missing sensor filtering in simulation  

### **Fixes**
- Increase Kd  
- Reduce Kp  
- Check shooter wheel balance  
- **Tier 4:** Implement sensor filtering in simulationPeriodic  

---

# **5. Sudden RPM Drops or Spikes**

### **Symptoms**
- RPM graph shows sharp dips or jumps  
- Voltage spikes unexpectedly  
- Shooter sounds inconsistent  

### **Possible Causes**
- Loose electrical connections  
- Faulty encoder wiring  
- Brownout  
- Mechanical slippage  
- **Tier 4:** Missing voltage slew rate limiting  

### **Fixes**
- Check power and encoder wiring  
- Inspect belts, pulleys, hubs  
- Review PDH logs  
- **Tier 4:** Add voltage slew rate limiting  

---

# **6. Report Shows “No Data Collected” for a Phase**

### **Symptoms**
- A phase block is empty  
- Metrics show “N/A”  
- Recommendations skip that phase  

### **Possible Causes**
- Telemetry methods returned invalid values  
- Robot disabled mid‑test  
- Exception thrown in ShooterSubsystem  
- Phase duration too short  

### **Fixes**
- Verify telemetry methods return real values  
- Keep robot enabled for full test  
- Check console for exceptions  
- Increase phase durations if needed  

---

# **7. Report Recommendations Seem Contradictory**

### **Symptoms**
- Some phases say “Increase Kp”  
- Others say “Reduce Kp”  
- Final summary seems unclear  

### **Possible Causes**
- Shooter behaves differently at low vs high RPM  
- Mechanical inconsistencies  
- Feedforward mis‑tuned  
- **Tier 2–4:** Model‑driven RPM interfering with manual tuning  

### **Fixes**
- Focus on the **final summary**  
- Tune feedforward first  
- Re‑run tuner after mechanical inspection  
- **Tier 2–4:** Disable model‑driven updates during tuning  

---

# **8. Tuner Stops Early or Fails to Complete**

### **Symptoms**
- Command ends before all phases finish  
- Report incomplete  
- Console shows warnings or errors  

### **Possible Causes**
- Robot disabled mid‑test  
- Exception in ShooterSubsystem  
- Motor controller safety timeout  
- Brownout or voltage drop  

### **Fixes**
- Ensure robot stays enabled  
- Check console logs  
- Disable motor safety during tuning  
- Use a fully charged battery  

---

# **9. Shooter Sounds Unsafe or Vibrates Excessively**

### **Symptoms**
- Loud rattling or vibration  
- Shooter shakes the robot  
- RPM fluctuates wildly  

### **Possible Causes**
- Wheel imbalance  
- Loose mounting hardware  
- Bent shaft  
- Worn bearings  

### **Fixes**
- Stop test immediately  
- Inspect shooter assembly  
- Replace damaged components  
- Re‑run tuner after repairs  

---

# **10. Simulation Behaves Differently Than Real Robot**  
*(Tier 4 only)*

### **Symptoms**
- Rise time too fast or too slow  
- Overshoot doesn’t match real robot  
- Feedforward looks perfect in sim but not in real life  

### **Possible Causes**
- FlywheelModel inertia incorrect  
- FrictionTorque unrealistic  
- GearRatio mismatch  
- Missing voltage slew rate  
- Missing sensor filtering  

### **Fixes**
- Tune FlywheelModel inertia and friction  
- Verify GearRatio  
- Add slew rate limiting  
- Add sensor filtering  

---

# **11. Model‑Driven RPM Seems Wrong**  
*(Tier 2–4 only)*

### **Symptoms**
- RPM jumps unexpectedly  
- Shooter aims too high or too low  
- RPM changes when robot moves even if target is constant  

### **Possible Causes**
- ShooterModel returning unrealistic RPM  
- PoseSupplier returning stale pose  
- TargetPose incorrect  
- Distance calculation wrong  

### **Fixes**
- Log model output  
- Verify pose source  
- Check target pose logic  
- Compare model RPM vs manual RPM  

---

# **12. When to Stop and Investigate Deeper**

Stop tuning and investigate if:

- Shooter behavior is inconsistent across runs  
- Telemetry values don’t make sense  
- Voltage or current readings are unstable  
- Shooter behaves dangerously  
- Simulation and real robot diverge significantly  

These issues usually indicate mechanical or electrical faults, not PID tuning problems.

---

# **Summary**
This updated Troubleshooting Guide helps you diagnose:

- Overshoot  
- Slow rise time  
- Oscillation  
- Feedforward issues  
- Simulation mismatches  
- Model‑driven issues  
- GearRatio/FlywheelModel problems  
- Electrical and mechanical faults  

By following these steps, you can ensure the Shooter PID Tuner produces accurate, reliable results and keeps your robot safe during testing.