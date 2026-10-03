> 🗄️ **Archived (2026).** This page describes 2026 RoboRIO code, saved at tag [`labs-2026-final`](https://github.com/Team1507/1507Labs/tree/labs-2026-final). It uses 2026 APIs and does not match current 1507Labs or 1507Base code. See [[Archive (2026)|Archive-2026]] for what carried over to 2027.

**Navigation:**  
➡️ [[Overview — Regression Tools|Regression-Overview]]  
➡️ [[Data Collection Workflow|Regression-Data-Collection]]  
➡️ [[Using Models in Robot Code|Regression-Integration]]  
➡️ [[Accuracy Tips|Regression-Tips]]  

# **Training Models**
### *Turning Labeled Shot Data Into a Predictive Shooter Model*

---

# **What Model Training Does**
Model training converts your labeled shot data into a **quadratic regression model** that predicts the correct shooter RPM for any distance to the target. The output is a compact `model.json` file that the robot loads at runtime.

The training process is:

- **fully offline**  
- **repeatable**  
- **fast**  
- **mathematically grounded**  

This allows you to retrain the model anytime you collect new data.

---

# **What the Trainer Consumes**
The trainer reads a CSV dataset where each row represents a labeled shot. Each row includes:

- **distanceToTarget**  
- **shooterRPM**  
- **made/missed label**  
- **motor telemetry** (voltage, currents, error)  
- **robot pose**  
- **timing metadata**  

Only **made shots** are used for training, because they represent the correct mapping between distance and required RPM.

---

# **How Training Works**
The training tool performs a **least‑squares regression** to fit a second‑order polynomial:

\[
RPM = a \cdot d + b \cdot d^2 + g
\]

Where:

- \( d \) = distance to the selected target  
- \( a, b, g \) = learned coefficients  

The trainer:

- **loads the CSV**  
- **filters for made shots**  
- **extracts distance and RPM pairs**  
- **fits the quadratic model**  
- **computes error metrics**  
- **writes model.json**  

This produces a smooth, continuous RPM curve across all distances represented in your dataset.

---

# **What model.json Contains**
The generated file includes:

- **regression coefficients**  
- **feature definitions**  
- **training metadata**  
- **timestamp**  
- **model version**  

This file is placed in your robot’s `deploy/` directory and loaded automatically at startup.

---

# **Why Quadratic Regression?**
Shooter physics are inherently nonlinear. A quadratic model:

- **fits real shooter behavior well**  
- **avoids overfitting**  
- **is easy to evaluate on‑robot**  
- **is interpretable and debuggable**  

It strikes the right balance between accuracy and simplicity.

---

# **When to Retrain**
Retrain the model when:

- **you add new shooting locations**  
- **you collect more labeled shots**  
- **shooter hardware changes**  
- **ball behavior changes**  
- **you want to improve accuracy**  

More data → better model.

---

# **Where to Go Next**
➡️ [[Using Models in Robot Code|Regression-Integration]]  
Learn how the robot loads and evaluates the trained model.

➡️ [[Accuracy Tips|Regression-Tips]]  
Improve data quality and model performance.