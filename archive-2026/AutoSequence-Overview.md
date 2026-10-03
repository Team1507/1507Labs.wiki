> 🗄️ **Archived (2026).** This page describes 2026 RoboRIO code, saved at tag [`labs-2026-final`](https://github.com/Team1507/1507Labs/tree/labs-2026-final). It uses 2026 APIs and does not match current 1507Labs or 1507Base code. See [[Archive (2026)|Archive-2026]] for what carried over to 2027.

# **📘 Auto Sequence Generator — Overview**

The Auto Sequence Generator provides a **fluent, readable way** to build autonomous routines using named Navigation Nodes and high‑level robot actions. Instead of manually wiring together WPILib command groups, the AutoSequence builder lets you write autonomous routines like a script:

```
Start → Hub → Score → Depot → Intake → Park
```

The goal is to make autonomous programming:

- **Readable**  
- **Modular**  
- **Node‑based**  
- **Student‑friendly**  
- **Strategy‑focused**  

The AutoSequence builder acts as a thin layer on top of WPILib’s command framework, producing a `SequentialCommandGroup` under the hood.