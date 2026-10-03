> 🗄️ **Archived (2026).** This page describes 2026 RoboRIO code, saved at tag [`labs-2026-final`](https://github.com/Team1507/1507Labs/tree/labs-2026-final). It uses 2026 APIs and does not match current 1507Labs or 1507Base code. See [[Archive (2026)|Archive-2026]] for what carried over to 2027.

**Navigation:**  
➡️ [[Overview — Regression Tools|Regression-Overview]]  
➡️ [[Data Collection Workflow|Regression-Data-Collection]]  
➡️ [[Training Models|Regression-Training]]  
➡️ [[Accuracy Tips|Regression-Tips]]  

# **Using Models in Robot Code**
### *How the Robot Loads, Evaluates, and Applies the Trained Regression Model*

---

# **What This Page Covers**
Once you’ve trained a model and generated `model.json`, the next step is integrating it into your robot code. This page explains:

- how the robot loads the model  
- how telemetry is converted into model inputs  
- how the model computes the correct RPM  
- how the shooter subsystem applies the prediction  
- how to switch targets dynamically  

This is where the learning system becomes part of real match play.

---

# **How the Model Is Loaded**
The robot loads the trained model at startup using the `ModelLoader`:

```java
ShooterModel shooterModel = ModelLoader.load("model.json", poseSupplier);
```

The loader:

- reads the JSON file from `src/main/deploy/`  
- parses regression coefficients  
- validates feature definitions  
- constructs a `ShooterModel` instance  

This model is now ready to evaluate RPM predictions in real time.

---

# **How Telemetry Becomes Model Input**
The shooter subsystem builds a `ShotRecord` every cycle:

- shooter RPM  
- motor voltage  
- stator/supply current  
- closed‑loop error  
- robot pose  
- **distanceToTarget**  

Only **distanceToTarget** is used for prediction, but the additional telemetry is valuable for logging, debugging, and future model upgrades.

---

# **How the Model Computes RPM**
The model evaluates the quadratic regression:

<p align="center"><b>RPM = a·d + b·d² + g</b></p>

Where:

- \( d \) = distance to the selected target  
- \( a, b, g \) = learned coefficients from training  

This produces a smooth, continuous RPM curve across the entire field.

---

# **How the Shooter Subsystem Applies the RPM**
The shooter’s default command runs continuously:

1. Build telemetry  
2. Evaluate the model  
3. Set the shooter’s target RPM  

This ensures the shooter always aims for the correct speed based on the robot’s current position.

---

# **Switching Targets Dynamically**
Your updated shooter subsystem supports multiple scoring locations by changing the **target pose**:

```java
shooterSubsystem.setTargetPose(SHOT_A_POSE);
shooterSubsystem.setTargetPose(SHOT_B_POSE);
shooterSubsystem.setTargetPose(HUB_POSE);
```

This allows:

- protected shots  
- podium shots  
- subwoofer shots  
- future auto‑aim points  

All using the **same model**, because the model only cares about distance.

---

# **Why This Integration Matters**
Using the model in robot code provides:

- **consistent RPM across the field**  
- **automatic adaptation to new shooting points**  
- **less manual tuning**  
- **predictable behavior for drivers**  
- **a scalable system that improves with more data**  

This is the foundation for advanced features like multi‑shot prediction, ball‑speed sensing, and dynamic recovery modeling.

---

# **Where to Go Next**
➡️ [[Accuracy Tips|Regression-Tips]]  
Learn how to improve data quality and model performance.