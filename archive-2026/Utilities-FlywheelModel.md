> 🗄️ **Archived (2026).** This page describes 2026 RoboRIO code, saved at tag [`labs-2026-final`](https://github.com/Team1507/1507Labs/tree/labs-2026-final). It uses 2026 APIs and does not match current 1507Labs or 1507Base code. See [[Archive (2026)|Archive-2026]] for what carried over to 2027.

**Navigation:**  
➡️ [[Mechanics Overview|Utilities-Mechanics-Overview]]  
➡️ [[GearRatio Class|Utilities-GearRatio]]  

# **FlywheelModel Class — Overview**
### *A Physics‑Accurate Model for Simulating Rotational Inertia & Voltage‑Driven RPM Response*

---

# **What Is the FlywheelModel Class?**
The **FlywheelModel** is a physics‑based simulation tool that models how a real flywheel responds to voltage, torque, inertia, friction, and back‑EMF. It provides a realistic, time‑step‑based approximation of:

- Spin‑up behavior  
- Spin‑down behavior  
- Acceleration and deceleration  
- Overshoot and recovery  
- Load sensitivity  

This model is the backbone of your shooter simulation and enables accurate PID + feedforward tuning without touching real hardware.

---

# **Why This Class Exists**
Flywheels are deceptively complex:

- They store rotational energy  
- They accelerate slowly at high speeds  
- They decelerate slowly due to inertia  
- They respond non‑linearly to voltage  
- They exhibit overshoot if control is too aggressive  
- They behave differently depending on mass, radius, and friction  

Without modeling these effects, simulation becomes unrealistic and misleading.

The FlywheelModel solves this by providing:

- A **voltage‑driven torque model**  
- A **motor physics model** (Kv, Kt, R)  
- A **rotational inertia model**  
- A **friction model**  
- A **numerical integrator** for RPM updates  

This produces behavior that closely matches real FRC shooters.

---

# **Core Concepts**
The FlywheelModel is built on three fundamental physics relationships:

### **1. Motor Back‑EMF**
```
V = I·R + Kv·ω
```

### **2. Motor Torque**
```
τ = Kt · I
```

### **3. Rotational Dynamics**
```
τ = I_flywheel · α
α = dω/dt
```

Where:

- **V** = applied voltage  
- **I** = motor current  
- **Kv** = velocity constant  
- **Kt** = torque constant  
- **R** = motor resistance  
- **ω** = angular velocity  
- **α** = angular acceleration  
- **I_flywheel** = moment of inertia  

The FlywheelModel combines these into a single step function that updates RPM over time.

---

# **Key Features**

## **✔ Physics‑Accurate Voltage → RPM Simulation**
Each call to `stepRPM()` computes:

1. Motor torque from voltage  
2. Angular acceleration from torque  
3. New RPM from acceleration  
4. Frictional losses  
5. Clamping to physical limits  

## **✔ Supports Any Flywheel Geometry**
You can compute inertia from:

- Mass + radius  
- Custom inertia values  
- Multi‑wheel shooters  

## **✔ Works Seamlessly With GearRatio**
The model expects **wheel RPM**, not motor RPM.  
Your subsystem handles conversion using GearRatio.

## **✔ Perfect for PID + Feedforward Tuning**
The model produces realistic:

- Rise times  
- Overshoot  
- Settling behavior  
- Spike response  
- Recovery curves  

Exactly what your Shooter PID Tuner analyzes.

---

# **How It Works (High‑Level)**

### **Step 1 — Compute Motor Speed**
Convert wheel RPM → motor RPS using GearRatio.

### **Step 2 — Compute Back‑EMF**
Determine how much voltage is “lost” to motor speed.

### **Step 3 — Compute Motor Current**
Based on applied voltage and back‑EMF.

### **Step 4 — Compute Torque**
Using the motor’s torque constant.

### **Step 5 — Compute Angular Acceleration**
Using the flywheel’s moment of inertia.

### **Step 6 — Integrate RPM**
Update wheel RPM using:

```
rpm += accel * dt * 60
```

### **Step 7 — Apply Friction**
Subtract a small torque proportional to speed.

---

# **Example Usage in a Shooter Subsystem**
```java
// In ShooterSubsystem.periodic()
simWheelRPM = flywheel.stepRPM(simWheelRPM, simVoltage, dt);
```

This produces realistic shooter behavior in simulation.

---

# **When You Should Use FlywheelModel**
Use this class when:

- Simulating a shooter  
- Testing PID or feedforward  
- Modeling flywheel inertia  
- Teaching students about mechanism physics  
- Validating shooter behavior before hardware testing  
- Running the Shooter PID Tuner  

It is especially valuable early in the season or when hardware is unavailable.

---

# **Benefits for Students & Mentors**
### **Students learn:**
- How motors produce torque  
- How inertia affects acceleration  
- Why shooters overshoot  
- Why voltage doesn’t instantly change RPM  
- How physics and control loops interact  

### **Mentors gain:**
- A safe testing environment  
- A reusable physics model  
- More accurate tuning  
- Better subsystem reliability  