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