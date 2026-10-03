> 🗄️ **Archived (2026).** This page describes 2026 RoboRIO code, saved at tag [`labs-2026-final`](https://github.com/Team1507/1507Labs/tree/labs-2026-final). It uses 2026 APIs and does not match current 1507Labs or 1507Base code. See [[Archive (2026)|Archive-2026]] for what carried over to 2027.

**Navigation:**  
➡️ [[Data Collection Workflow|Regression-Data-Collection]]  
➡️ [[Training Models|Regression-Training]]  
➡️ [[Using Models in Robot Code|Regression-Integration]]  
➡️ [[Accuracy Tips|Regression-Tips]]  

# **Shooter Regression Tools — Overview**
### *Learning‑Based RPM Prediction for Consistent, Data‑Driven Shooting*

---

# **What Are the Shooter Regression Tools?**
The **Shooter Regression Tools** are a set of data‑collection, labeling, and model‑training utilities that allow an FRC robot to *learn* the correct shooter RPM for any distance on the field. Instead of relying on hand‑tuned lookup tables or manually fitted equations, the robot gathers real shot data, trains a regression model, and uses that model to compute RPM automatically during a match.

These tools are designed for teams who want **repeatable, scalable, and mathematically grounded shooter performance**.

---

# **Why These Tools Exist**
Traditional shooter tuning is slow and error‑prone because:

- Manual data collection is inconsistent  
- Human‑fitted curves require high accuracy to avoid bias  
- Lookup tables drift as the robot changes  
- Retuning requires math expertise  
- Students must remember exact field positions  
- Multi‑shot behavior is difficult to model manually  

The Regression Tools solve these problems by providing:

- **Automated telemetry capture** for every shot  
- **A structured labeling workflow** using NetworkTables  
- **A regression model** that learns from made shots  
- **A JSON‑based model file** that loads directly into robot code  
- **Continuous improvement** as more data is collected  

This transforms shooter tuning from a manual process into a **data‑driven learning system**.

---

# **How the System Works (High‑Level)**
The regression workflow consists of four major stages:

1. **Data Collection**  
   The robot records telemetry for every shot: distance, RPM, currents, pose, error, and whether the shot scored.

2. **Labeling**  
   Students label shots as *made* or *missed* through a simple NT‑based interface.

3. **Training**  
   A quadratic regression model is trained using only made shots, producing coefficients that map distance → RPM.

4. **Inference**  
   During a match, the robot measures distance to the target and evaluates the model to compute the correct RPM.

This pipeline allows the robot to adapt to new distances, new shooting points, and even new hardware.

---

# **What the Tools Produce**
After training, the system outputs a **model.json** file containing:

- Learned regression coefficients  
- Training metadata  
- Model version and timestamp  
- Feature definitions  
- Optional diagnostics  

Robot code loads this file at startup and uses it to compute RPM in real time.

---

# **When You Should Use It**
Use the Regression Tools when:

- You want consistent shooting across the entire field  
- You add new shooting locations  
- You change shooter hardware  
- You want to reduce manual tuning time  
- You want students to understand data‑driven robotics  
- You want a scalable system that improves with more data  

---

# **Who This System Is For**
These tools are designed for:

- **Students** learning regression and data analysis  
- **Programmers** building adaptive shooter systems  
- **Drive teams** who want reliable, predictable shots  
- **Mentors** teaching engineering‑grade modeling  
- **Teams** who want to replace guesswork with real data  

---

# **Where to Go Next**
➡️ [[Data Collection Workflow|Regression-Data-Collection]]  
Learn how the robot records and publishes shot telemetry.

➡️ [[Training Models|Regression-Training]]  
See how to train the regression model and generate model.json.

➡️ [[Using Models in Robot Code|Regression-Integration]]  
Integrate the trained model into your shooter subsystem.

➡️ [[Accuracy Tips|Regression-Tips]]  
Improve data quality and model performance.