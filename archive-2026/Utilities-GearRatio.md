> 🗄️ **Archived (2026).** This page describes 2026 RoboRIO code, saved at tag [`labs-2026-final`](https://github.com/Team1507/1507Labs/tree/labs-2026-final). It uses 2026 APIs and does not match current 1507Labs or 1507Base code. See [[Archive (2026)|Archive-2026]] for what carried over to 2027.

**Navigation:**  
➡️ [[Mechanics Overview|Utilities-Mechanics-Overview]]  
➡️ [[FlywheelModel Class|Utilities-FlywheelModel]]  

# **GearRatio Class — Overview**
### *A Clean, Readable Abstraction for Mechanical Speed & Torque Conversion*

---

# **What Is the GearRatio Class?**
The **GearRatio** class is a lightweight, unit‑safe utility that models the mechanical relationship between a motor and the mechanism it drives. It provides simple, readable methods for converting:

- Motor RPM → Output RPM  
- Output RPM → Motor RPM  
- Motor torque → Output torque  
- Output torque → Motor torque  

It supports both **simple gear reductions** and **multi‑stage gear trains**, making it ideal for shooters, drivetrains, elevators, intakes, and any mechanism where gear ratios matter.

---

# **Why This Class Exists**
Gear math is one of the most common sources of mistakes in FRC code:

- Students mix up reduction vs. speedup  
- Ratios get inverted  
- Torque conversions are forgotten  
- Multi‑stage gearboxes become unreadable  
- Hard‑coded numbers become confusing  

The GearRatio class solves these problems by providing:

- A **clear, self‑documenting API**  
- **Named constructors** for readability  
- A **builder pattern** for multi‑stage gearboxes  
- A single source of truth for all conversions  

This keeps your subsystem code clean, correct, and beginner‑friendly.

---

# **Core Concepts**
A gear ratio describes how motor speed relates to mechanism speed:

```
motorSpeed / outputSpeed = ratio
```

Examples:

- A **10:1 reduction** → motor spins 10× faster than the wheel  
- A **1:3 speedup** → wheel spins 3× faster than the motor  

The GearRatio class stores this as:

```
motorToOutput = motorSpeed / outputSpeed
```

This makes conversions straightforward and intuitive.

---

# **Key Features**

## **✔ Simple, Readable Constructors**
```java
GearRatio shooter = GearRatio.gearBox(10, 1);   // 10:1 reduction
GearRatio intake  = GearRatio.gearBox(1, 3);    // 1:3 speedup
```

## **✔ Multi‑Stage Gearbox Builder**
```java
GearRatio ratio = GearRatio.Gears()
    .add(12, 36)   // 12T → 36T
    .add(18, 54)   // 18T → 54T
    .build();
```

## **✔ Bidirectional Conversions**
```java
double motorRPS  = ratio.toMotor(wheelRPS);
double wheelRPS  = ratio.toOutput(motorRPS);
```

## **✔ Clean API for Subsystems**
Subsystem code becomes readable and maintainable:

```java
double wheelRPM = ratio.toOutput(motorRPS) * 60.0;
```

---

# **How It Works (High‑Level)**

### **Motor → Output Conversion**
```java
outputSpeed = motorSpeed / motorToOutput;
```

### **Output → Motor Conversion**
```java
motorSpeed = outputSpeed * motorToOutput;
```

### **Multi‑Stage Gearboxes**
Each stage multiplies:

```
totalRatio = stage1 × stage2 × stage3 × ...
```

The builder handles this automatically.

---

# **Example Usage in a Shooter Subsystem**
```java
private final GearRatio ratio = GearRatio.Gears()
    .add(12, 36)
    .add(18, 54)
    .build();

public double getShooterRPM() {
    double motorRPS = motor.getVelocity().getValueAsDouble();
    return ratio.toOutput(motorRPS) * 60.0;
}
```

This ensures your shooter RPM is always correct, even if you change gear stages later.

---

# **When You Should Use GearRatio**
Use this class whenever your subsystem involves:

- A gearbox  
- A belt reduction  
- A chain reduction  
- A planetary stage  
- A multi‑stage shooter or intake  
- Any mechanism where motor speed ≠ output speed  

It is especially helpful when:

- Teaching students mechanical concepts  
- Refactoring subsystem code  
- Building simulation models  
- Changing gear ratios mid‑season  

---

# **Benefits for Students & Mentors**
### **Students learn:**
- What a gear ratio is  
- How reductions and speedups work  
- How torque and speed trade off  
- How to convert between motor and mechanism speeds  

### **Mentors gain:**
- Cleaner subsystem code  
- Fewer mechanical math bugs  
- A reusable, team‑wide standard  
- A foundation for physics‑based simulation  
