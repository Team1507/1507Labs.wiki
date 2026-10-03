> 🗄️ **Archived (2026).** This page describes 2026 RoboRIO code, saved at tag [`labs-2026-final`](https://github.com/Team1507/1507Labs/tree/labs-2026-final). It uses 2026 APIs and does not match current 1507Labs or 1507Base code. See [[Archive (2026)|Archive-2026]] for what carried over to 2027.

**Navigation:**  
➡️ [[Quick Start Guide|Shooter-PID-Tuner-Quick-Start]]  
➡️ [[Full Technical Report|Shooter-PID-Tuner-Technical-Report]]  

# **Shooter PID Tuner — Overview**
### *Automated, Telemetry‑Driven PID Tuning for FRC Shooter Subsystems*

---

# **What Is the Shooter PID Tuner?**
The **Shooter PID Tuner** is an automated, data‑driven tool designed to tune the PID controller of an FRC shooter subsystem with precision and repeatability. Instead of relying on guesswork, manual adjustments, or subjective observation, this tool executes a structured sequence of controlled tests, collects high‑resolution telemetry, analyzes system behavior, and generates actionable PID recommendations.

It is built for teams who want **consistent, engineering‑grade tuning** that works across different robots, motors, gear ratios, and shooter designs.

---

# **Why This Tool Exists**
Shooter mechanisms are notoriously difficult to tune because:

- They accelerate rapidly  
- They overshoot easily  
- They oscillate if damping is too low  
- They behave differently at different RPM ranges  
- Manual tuning is slow, inconsistent, and error‑prone  

The Shooter PID Tuner solves these problems by providing:

- A **deterministic state machine**  
- A **repeatable test sequence**  
- **Phase‑based telemetry collection**  
- **Automated analysis and recommendations**  
- A **timestamped tuning report** for documentation  

This transforms PID tuning from an art into a measurable, repeatable engineering process.

---

# **How It Works (High‑Level)**
The tuner runs through a series of controlled phases:

1. **Ramp‑Up Steps** — gradually increasing RPM  
2. **Ramp‑Down Steps** — gradually decreasing RPM  
3. **Spike Tests** — instant jumps to max RPM  
4. **Recovery Cycles** — repeated transient response tests  
5. **Final Aggregation** — computing metrics and recommendations  

During each phase, the tuner records:

- Setpoint  
- Measured RPM  
- Applied voltage  
- Error  
- Timing information  

After the sequence completes, the tool analyzes:

- Overshoot  
- Rise time  
- Settling time  
- Oscillation duration  

Then it generates:

- Per‑phase PID recommendations  
- An overall recommendation  
- A complete text‑based report  

---

# **What the Tuner Produces**
At the end of a run, the system outputs a **timestamped report** containing:

- Detailed per‑phase metrics  
- Per‑phase PID suggestions  
- Aggregated system behavior  
- Overall PID recommendation  
- PID values used during the test  
- Total test duration  

This report becomes your reference for adjusting PID gains and validating shooter performance.

---

# **When You Should Use It**
Use the Shooter PID Tuner when:

- You install a new shooter  
- You change motors, gear ratios, or wheels  
- You modify flywheel mass or compression  
- You switch to a new control strategy  
- You want to validate shooter behavior before competition  
- You want to train students on PID tuning principles  

It is especially useful early in the season or when diagnosing inconsistent shooter performance.

---

# **What You Need Before Running It**
To use the tuner, your shooter subsystem must support:

- Closed‑loop velocity control  
- Methods for reading RPM, voltage, and error  
- A safe environment to spin the shooter at full speed  

The Quick Start Guide provides exact method requirements and integration steps.

---

# **Who This Tool Is For**
This tool is designed for:

- **Students** learning PID tuning  
- **Mentors** building reusable systems  
- **Programmers** integrating advanced control  
- **Teams** seeking consistent shooter performance  
- **Anyone** who wants to replace guesswork with data  

---

# **Where to Go Next**
➡️ [[Quick Start Guide|Shooter-PID-Tuner-Quick-Start]]  
Learn how to integrate and run the tuner.

➡️ [[Full Technical Report|Shooter-PID-Tuner-Technical-Report]]  
Dive into the engineering details, algorithms, and state machine design.