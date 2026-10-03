> 🗄️ **Archived (2026).** This page describes 2026 RoboRIO code, saved at tag [`labs-2026-final`](https://github.com/Team1507/1507Labs/tree/labs-2026-final). It uses 2026 APIs and does not match current 1507Labs or 1507Base code. See [[Archive (2026)|Archive-2026]] for what carried over to 2027.

**Navigation:**  
➡️ [[Overview — Regression Tools|Regression-Overview]]  
➡️ [[Data Collection Workflow|Regression-Data-Collection]]  
➡️ [[Training Models|Regression-Training]]  
➡️ [[Using Models in Robot Code|Regression-Integration]]  

# **Accuracy Tips**
### *Improving Data Quality, Model Reliability, and On‑Field Performance*

---

# **Why Accuracy Matters**
A regression model is only as good as the data it learns from. Clean, consistent, well‑labeled shots produce a smooth RPM curve that performs reliably across the entire field. Noisy or inconsistent data leads to unstable predictions, overfitting, or unexpected behavior during matches.

These accuracy tips help ensure your model is learning from the best possible information.

---

# **Collect Data Across the Full Field**
A common mistake is collecting shots from only one or two distances. This produces a model that works well in those zones but struggles elsewhere.

To maximize accuracy:

- **Shoot from many distances**  
- **Include both close and far shots**  
- **Cover the full range of expected match play**  
- **Use consistent target poses**  

More coverage → smoother curve → better predictions.

---

# **Label Shots Carefully**
The model only trains on **made** shots. Incorrect labels directly harm accuracy.

Tips for reliable labeling:

- **Have one student dedicated to labeling**  
- **Use slow‑motion video when possible**  
- **Avoid labeling during chaotic practice sessions**  
- **Double‑check ambiguous shots**  

Good labels are the foundation of a good model.

---

# **Avoid Collecting Data With a Cold Shooter**
Shooter behavior changes significantly during warm‑up.

For best results:

- **Spin the shooter for 10–15 seconds before collecting data**  
- **Avoid mixing cold and warm shots in the same dataset**  
- **Discard the first few shots of each session**  

This keeps your dataset consistent.

---

# **Use Consistent Game Pieces**
Ball variability introduces noise into your model.

To reduce this:

- **Use the same set of notes for all training**  
- **Avoid damaged or heavily worn game pieces**  
- **Replace inconsistent balls immediately**  

If you want to model ball variability later, collect that data separately.

---

# **Keep the Robot Still During Data Collection**
Movement introduces pose noise and distance jitter.

For clean data:

- **Shoot from a stationary robot**  
- **Avoid drift or rotation during firing**  
- **Use brake mode if needed**  

You can collect dynamic‑shot data later once the base model is stable.

---

# **Collect Enough Shots**
Regression models improve with volume.

Aim for:

- **10–20 made shots per distance**  
- **At least 50–100 total made shots**  
- **More data for long‑range shots**  

The more data you feed the model, the more accurate and reliable it becomes.

---

# **Retrain After Hardware Changes**
Any of the following require retraining:

- new wheels  
- new compression  
- new motors  
- new gear ratio  
- new shooter angle  
- new target pose  

The model must reflect the current mechanical system.

---

# **Check the Curve After Training**
After generating `model.json`, always:

- **Plot the curve**  
- **Look for sudden jumps**  
- **Check for unrealistic RPM values**  
- **Verify the curve matches intuition**  

If something looks wrong, retrain with cleaner data.

---

# **Where to Go Next**
➡️ [[Using Models in Robot Code|Regression-Integration]]  
Review how the robot loads and evaluates the trained model.

➡️ [[Overview — Regression Tools|Regression-Overview]]  
Return to the top of the regression workflow.