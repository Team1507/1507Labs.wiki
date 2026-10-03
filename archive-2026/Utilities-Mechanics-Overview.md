> 🗄️ **Archived (2026).** This page describes 2026 RoboRIO code, saved at tag [`labs-2026-final`](https://github.com/Team1507/1507Labs/tree/labs-2026-final). It uses 2026 APIs and does not match current 1507Labs or 1507Base code. See [[Archive (2026)|Archive-2026]] for what carried over to 2027.

**Navigation:**  
➡️ [[GearRatio Class|Utilities-GearRatio]]  
➡️ [[FlywheelModel Class|Utilities-FlywheelModel]]  

# **Mechanics Utilities — Overview**
### *Foundational Models for Realistic, Physics‑Driven Robot Behavior*

---

# **What Are the Mechanics Utilities?**
The **Mechanics Utilities** are a set of reusable, physics‑oriented tools that model how real robot mechanisms behave. They provide the mathematical and physical foundation for:

- Accurate simulation  
- Predictable control loops  
- Reliable feedforward tuning  
- Consistent subsystem behavior across robots  

These utilities include:

- **GearRatio** — a clean abstraction for converting between motor‑side and mechanism‑side speeds and torques  
- **FlywheelModel** — a physics‑based integrator that simulates rotational inertia, acceleration, and voltage‑to‑RPM response  

Together, they allow your robot code to behave like real hardware, even when running in simulation.

---

# **Why These Tools Exist**
Mechanisms in FRC are heavily influenced by:

- Gear reductions  
- Motor characteristics  
- Flywheel mass and radius  
- Voltage limits and battery sag  
- Friction and back‑EMF  
- Inertia and load changes  

Ignoring these effects leads to:

- Unrealistic simulation  
- Incorrect feedforward values  
- Poor PID tuning  
- Unpredictable shooter or drivetrain behavior  

The Mechanics Utilities solve these problems by providing:

- A **consistent, unit‑safe API**  
- **Bidirectional conversions** between motor and mechanism speeds  
- A **voltage‑driven physics model** for flywheels  
- Behavior that matches real FRC hardware  

This transforms simulation from a toy into a **reliable engineering tool**.

---

# **How It Works (High‑Level)**

## **GearRatio**
The `GearRatio` class handles all conversions between:

- Motor RPM ↔ Wheel RPM  
- Motor RPS ↔ Wheel RPS  
- Motor torque ↔ Output torque  

It supports:

- Simple reductions (e.g., 1:3)  
- Compound reductions (e.g., 12:60 × 18:54)  
- Readable, student‑friendly methods like:  
  - `ratio.toOutput(motorRPS)`  
  - `ratio.toMotor(wheelRPM)`  

This ensures your subsystem math is always correct, regardless of motor type or reduction.

---

## **FlywheelModel**
The `FlywheelModel` simulates the physics of a rotating mass. Each update step:

1. Computes torque from applied voltage  
2. Applies inertia to compute angular acceleration  
3. Integrates acceleration into new RPM  
4. Applies friction and drag  
5. Returns the updated speed  

This produces realistic:

- Spin‑up curves  
- Spin‑down curves  
- Overshoot behavior  
- Recovery behavior  
- Load sensitivity  

It is the backbone of your shooter simulation and any mechanism with rotational inertia.

---

# **What These Tools Enable**
With GearRatio + FlywheelModel, your robot gains:

- **Accurate shooter simulation**  
- **Realistic PID and feedforward tuning**  
- **Predictable subsystem behavior**  
- **Safe testing without hardware**  
- **Better student understanding of physics**  
- **Reusable mechanical abstractions**  

These utilities are foundational for:

- Shooter PID Tuner  
- Autonomous trajectory simulation  
- Model‑based control  
- Subsystem‑level physics testing  

---

# **When You Should Use Them**
Use the Mechanics Utilities when:

- Designing a new shooter  
- Changing gear ratios  
- Adjusting flywheel mass or wheel size  
- Testing control loops in simulation  
- Teaching students about mechanism physics  
- Validating subsystem behavior before touching hardware  

They are especially valuable early in the season or when hardware is still being assembled.

---

# **What You Need to Use Them**
To integrate these utilities, you need:

- A known **gear ratio**  
- Flywheel **mass** and **radius**  
- Motor type (Falcon, NEO, Kraken, etc.)  
- Voltage limits (12V nominal)  
- A periodic update loop (20ms recommended)  

Your Simulation Helpers page provides additional integration examples.

---

# **Who These Tools Are For**
These utilities are designed for:

- **Students** learning mechanical and control concepts  
- **Programmers** building physics‑aware subsystems  
- **Mentors** teaching engineering fundamentals  
- **Teams** seeking realistic simulation and safer testing  
- **Anyone** who wants their robot code to behave like real hardware  

---

# **Where to Go Next**
➡️ [[GearRatio Class|Utilities-GearRatio]]  
Learn how to convert between motor and mechanism speeds.

➡️ [[FlywheelModel Class|Utilities-FlywheelModel]]  
Explore the physics model behind realistic shooter simulation.