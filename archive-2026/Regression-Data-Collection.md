> 🗄️ **Archived (2026).** This page describes 2026 RoboRIO code, saved at tag [`labs-2026-final`](https://github.com/Team1507/1507Labs/tree/labs-2026-final). It uses 2026 APIs and does not match current 1507Labs or 1507Base code. See [[Archive (2026)|Archive-2026]] for what carried over to 2027.

**Navigation:**  
➡️ [[Overview — Regression Tools|Regression-Overview]]  
➡️ [[Training Models|Regression-Training]]  
➡️ [[Using Models in Robot Code|Regression-Integration]]  
➡️ [[Accuracy Tips|Regression-Tips]]  

# **Data Collection Workflow**
### *How the Robot Records, Publishes, and Labels Shot Telemetry*

---

# **What Data Collection Does**
The **Data Collection Workflow** is responsible for capturing all telemetry associated with each shot the robot fires. This includes mechanical, electrical, and positional data, along with a human‑provided label indicating whether the shot scored.

This workflow is designed to be:

- **automatic** — the robot records data without operator intervention  
- **consistent** — every shot uses the same structure  
- **scalable** — supports hundreds of shots across multiple sessions  
- **model‑ready** — produces clean CSV files for training  

---

# **What the Robot Records**
Each shot produces a `ShotRecord` containing:

- **Shooter RPM**  
- **Motor voltage**  
- **Stator and supply current**  
- **Closed‑loop error**  
- **Robot pose (Pose2d)**  
- **Distance to target** (HUB, SHOT_A, SHOT_B, etc.)  
- **Shot ID**  
- **Press duration & burst count** (optional timing metadata)

This gives the model a rich, structured dataset to learn from.

---

# **How a Shot Is Captured**
The workflow is driven by the `ShotTrainer` class:

1. **Shot fired event**  
   The robot calls `notifyShotFired()` when the shooter launches a note.

2. **Telemetry snapshot**  
   `ShotTrainer` reads motor telemetry, pose, and distance to the selected target.

3. **ShotRecord created**  
   A unique ID is assigned and the record is added to the pending list.

4. **Published to NetworkTables**  
   The shot appears under:  
   `/Shooter/UnlabeledShots/<id>/`

5. **Students label the shot**  
   Using Elastic or Shuffleboard, students mark each shot as:  
   - `"made"`  
   - `"missed:<amount>"`  
   - `"processed"`  

6. **ShotTrainer polls for labels**  
   When a label is detected, the record is finalized.

7. **Written to CSV**  
   The labeled shot is appended to a dataset file for training.

8. **NetworkTables cleanup**  
   The shot’s NT entries are removed to keep the table clean.

---

# **Labeling Workflow**
Labeling is intentionally simple:

- Students watch the robot fire  
- They select the shot ID  
- They choose **made** or **missed**  
- Misses can include a numeric “miss amount” for future analysis  

This keeps humans out of the math and lets them focus on correctness.

---

# **Why This Workflow Matters**
A consistent data pipeline ensures:

- **High‑quality training data**  
- **Minimal human error**  
- **Fast iteration**  
- **Accurate regression models**  
- **Support for multiple targets** (distanceToTarget instead of distanceToHub)  

As the robot collects more shots, the model becomes more accurate and more reliable.

---

# **Where to Go Next**
➡️ [[Training Models|Regression-Training]]  
Learn how to turn your collected CSV data into a trained regression model.

➡️ [[Using Models in Robot Code|Regression-Integration]]  
Integrate the trained model into your shooter subsystem.