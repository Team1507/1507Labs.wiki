> 🗄️ **Archived (2026).** This page describes 2026 RoboRIO code, saved at tag [`labs-2026-final`](https://github.com/Team1507/1507Labs/tree/labs-2026-final). It uses 2026 APIs and does not match current 1507Labs or 1507Base code. See [[Archive (2026)|Archive-2026]] for what carried over to 2027.

**Navigation:**  
➡️ [[Overview — PhotonVision|PhotonVision-Overview]]  
➡️ [[Quick Start Guide|PhotonVision-Quick-Start]]  
➡️ [[Pose Estimation & Field Localization|PhotonVision-Pose]]  

# PhotonVision — Debugging & Tuning
### How to Diagnose Tag Detection, Latency, and Pose Accuracy Issues

---

## Purpose of This Page
This guide helps you troubleshoot common issues when using PhotonVision for field‑relative localization. It covers:

- Tag visibility problems  
- Incorrect or unstable pose estimates  
- Latency and timestamp issues  
- Camera configuration mistakes  
- Field testing and validation steps  

These checks are based on the VisionSystem + PhotonVisionSubsystem architecture used in this repository.

---

## 1. Verifying Tag Detection
Before debugging pose estimation, confirm that the camera is actually seeing AprilTags.

### Check in PhotonVision UI
- Tags should appear with green outlines  
- Tag IDs should match the field layout  
- Distance and yaw/pitch values should update smoothly  
- Tag count should increase as you move the robot  

### Common Issues

<table>
  <thead>
    <tr>
      <th>Symptom</th>
      <th>Likely Cause</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>No tags detected</td>
      <td>Exposure too high, camera too bright/dark</td>
    </tr>
    <tr>
      <td>Tags flicker</td>
      <td>Motion blur, low framerate, poor lighting</td>
    </tr>
    <tr>
      <td>Wrong tag IDs</td>
      <td>Incorrect pipeline or wrong field layout</td>
    </tr>
    <tr>
      <td>Tags detected but pose missing</td>
      <td>Tag ambiguity too high</td>
    </tr>
  </tbody>
</table>

### Fixes
- Lower exposure until tags are crisp  
- Increase gain only if needed  
- Ensure the camera is not angled too far upward or downward  
- Verify the correct field layout is selected  

---

## 2. Checking Camera‑to‑Robot Transform
Incorrect transforms are the most common cause of bad pose estimates.

### Verify in PhotonVision UI
- X/Y/Z offsets match your robot’s physical camera position  
- Roll/pitch/yaw match the camera’s actual orientation  
- Units are correct (meters, degrees)

### Symptoms of a Bad Transform
- Robot appears mirrored or rotated incorrectly  
- Pose jumps when switching between tags  
- Robot slides sideways when moving forward  
- Pose is consistently offset by a fixed amount  

### Fix
Measure the transform again with a tape measure and protractor.  
Small errors (2–3 cm or 2–3 degrees) can cause large pose inaccuracies.

---

## 3. Diagnosing Pose Ambiguity
PhotonVision reports pose ambiguity for each tag or multi‑tag solve.

### Check SmartDashboard
- PhotonVision/BestAmbiguity  
- Lower values are better (0.0 is perfect)

### High Ambiguity Causes
- Only one tag visible  
- Viewing tags at steep angles  
- Tags too far away  
- Poor lighting or motion blur  

### Fixes
- Move closer to tags  
- Improve lighting  
- Use multi‑tag solving whenever possible  
- Avoid extreme camera tilt angles  

---

## 4. Latency and Timestamp Issues
Your VisionSystem uses the timestamp from PhotonVision to compensate for latency.

### Symptoms of Latency Problems
- Pose lags behind robot movement  
- Robot rubber‑bands when moving quickly  
- Vision corrections overshoot or oscillate  

### Checks
- Ensure PhotonVision is reporting timestamps  
- Ensure your robot code uses `pose.timestampSeconds`  
- Avoid network congestion on the coprocessor  

### Fixes
- Reduce camera resolution  
- Increase framerate  
- Use USB 3.0 cameras when possible  

---

## 5. Fusion Issues (Estimator Behavior)
If the drivetrain pose estimator behaves strangely, check your standard deviations.

### Standard Deviations Used
```java
VecBuilder.fill(0.5, 0.5, Math.toRadians(10))
```

### Symptoms of Bad Tuning

<table>
  <thead>
    <tr>
      <th>Behavior</th>
      <th>Cause</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Vision ignored</td>
      <td>Standard deviations too large</td>
    </tr>
    <tr>
      <td>Vision dominates</td>
      <td>Standard deviations too small</td>
    </tr>
    <tr>
      <td>Pose jumps</td>
      <td>Bad transform or stale data</td>
    </tr>
    <tr>
      <td>Pose drifts</td>
      <td>Vision not being injected</td>
    </tr>
  </tbody>
</table>

### Fix
Tune the standard deviations gradually.  
Start with loose values and tighten as confidence improves.

---

## 6. Vision Flicker and Freshness
Your VisionSystem rejects poses older than 0.25 seconds.

### Symptoms
- Pose updates only sometimes  
- Hard reset button works inconsistently  
- Vision fusion appears spotty  

### Fixes
- Improve lighting  
- Reduce exposure  
- Increase framerate  
- Ensure the robot sees multiple tags whenever possible  

---

## 7. Field Testing Checklist
Use this checklist to validate your system on a real field.

### Tag Detection
- Tags visible from 2–8 meters  
- Tag count increases as robot moves  
- Ambiguity below 0.2 for multi‑tag solves  

### Pose Stability
- Robot pose does not jump when stationary  
- Pose follows robot movement smoothly  
- Pose remains stable when tags disappear  

### Fusion Behavior
- Odometry corrects itself when tags reappear  
- Robot starts auto accurately even with imperfect placement  
- AdvantageScope trace matches real robot movement  

---

## 8. Common Mistakes
- Wrong camera name in robot code  
- Wrong field layout selected  
- Incorrect camera transform  
- Exposure too high  
- Using single‑tag solves at long distances  
- Camera not mounted rigidly  
- Expecting vision to work with no visible tags  