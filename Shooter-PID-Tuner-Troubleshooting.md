**Navigation:**  
⬅️ [[Integration Guide|Shooter-PID-Tuner-Integration]]  
⬅️ [[Back to Shooter PID Tuner Overview|Shooter-PID-Tuner]]  

# **Shooter PID Tuner — Troubleshooting Guide**
### *Diagnosing Common Issues During PID Tuning*

---

# **Overview**
This page helps you diagnose and resolve common issues that may occur when running the Shooter PID Tuner.  
If your shooter behaves unexpectedly, produces unusual telemetry, or generates confusing recommendations, this guide will help you identify the root cause and correct it.

---

# **1. Shooter Does Not Reach Setpoint**

### **Symptoms**
- RPM plateaus far below target  
- Shooter never enters the tolerance band  
- Voltage stays low or fluctuates unexpectedly  

### **Possible Causes**
- Motor inversion is incorrect  
- PID slot is misconfigured  
- Feedforward value is too low  
- Mechanical friction or binding  
- Incorrect gear ratio or encoder configuration  

### **Fixes**
- Verify motor inversion matches your subsystem  
- Confirm PID slot and gains are applied to the correct motor  
- Increase feedforward (kF) to match your shooter’s characteristics  
- Check for mechanical drag, loose belts, or rubbing wheels  
- Validate encoder CPR and velocity conversion factors  

---

# **2. Extreme Overshoot**

### **Symptoms**
- RPM spikes far above target  
- Shooter oscillates before settling  
- Report recommends “Reduce Kp” repeatedly  

### **Possible Causes**
- Kp is too high  
- Shooter has low inertia or fast acceleration  
- Feedforward is too strong  

### **Fixes**
- Reduce Kp in small increments  
- Increase Kd to add damping  
- Reduce feedforward slightly if it overshoots even with low Kp  

---

# **3. Slow Rise Time**

### **Symptoms**
- Shooter takes a long time to reach target RPM  
- Report recommends “Increase Kp”  
- Voltage stays low even when RPM is far below target  

### **Possible Causes**
- Kp is too low  
- Feedforward is too low  
- Motor current limiting is enabled  
- Battery voltage sag  

### **Fixes**
- Increase Kp  
- Increase feedforward  
- Check current limits in Phoenix Tuner  
- Ensure battery is fully charged  

---

# **4. Oscillation or Instability**

### **Symptoms**
- RPM oscillates around the target  
- Settling time is long  
- Report recommends “Increase Kd”  

### **Possible Causes**
- Kd is too low  
- Kp is too high  
- Shooter wheel has low inertia  
- Mechanical imbalance  

### **Fixes**
- Increase Kd  
- Reduce Kp if oscillation persists  
- Check shooter wheel balance  
- Ensure flywheel is securely mounted  

---

# **5. Sudden RPM Drops or Spikes**

### **Symptoms**
- RPM graph shows sharp dips or jumps  
- Voltage spikes unexpectedly  
- Shooter sounds inconsistent  

### **Possible Causes**
- Loose electrical connections  
- Faulty encoder wiring  
- Motor controller brownout  
- Mechanical slippage (belt, hub, or wheel)  

### **Fixes**
- Check all power and encoder connections  
- Inspect belts, pulleys, and hubs  
- Review PDP/PDH logs for brownouts  
- Ensure shooter wheel is firmly attached  

---

# **6. Report Shows “No Data Collected” for a Phase**

### **Symptoms**
- A phase block in the report is empty  
- Metrics show “N/A”  
- Recommendations skip that phase  

### **Possible Causes**
- ShooterSubsystem methods returned invalid values  
- Telemetry sampling was interrupted  
- Phase duration was too short  
- Robot code was disabled mid‑test  

### **Fixes**
- Verify all telemetry methods return real values  
- Ensure robot stays enabled for the full test  
- Check for exceptions in the console  
- Increase phase durations if needed  

---

# **7. Report Recommendations Seem Contradictory**

### **Symptoms**
- Some phases say “Increase Kp”  
- Others say “Reduce Kp”  
- Overall recommendation seems unclear  

### **Possible Causes**
- Shooter behaves differently at low vs. high RPM  
- Mechanical inconsistencies  
- Feedforward is mis‑tuned  
- Shooter wheel is not consistent across speeds  

### **Fixes**
- Focus on the **overall recommendation**  
- Tune feedforward first  
- Re‑run the tuner after mechanical inspection  
- Compare behavior across multiple runs  

---

# **8. Tuner Stops Early or Fails to Complete**

### **Symptoms**
- Command ends before all phases finish  
- Report is incomplete  
- Console shows warnings or errors  

### **Possible Causes**
- Robot disabled mid‑test  
- Exception thrown in ShooterSubsystem  
- Motor controller safety timeout  
- Brownout or voltage drop  

### **Fixes**
- Ensure robot remains enabled  
- Check console logs for stack traces  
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
- Stop the test immediately  
- Inspect shooter assembly  
- Replace damaged components  
- Re‑run the tuner after repairs  

---

# **10. When to Stop and Ask for Help**
Stop tuning and investigate deeper if:

- Shooter behavior is inconsistent across runs  
- Telemetry values don’t make sense  
- Voltage or current readings are unstable  
- The shooter behaves dangerously  

These issues often indicate mechanical or electrical problems, not PID tuning issues.

---

# **Summary**
This troubleshooting guide helps you diagnose:

- Overshoot  
- Slow rise time  
- Oscillation  
- Mechanical issues  
- Electrical faults  
- Telemetry problems  

By following these steps, you can ensure the Shooter PID Tuner produces accurate, reliable results and keeps your robot safe during testing.