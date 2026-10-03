> 🗄️ **Archived (2026).** This page describes 2026 RoboRIO code, saved at tag [`labs-2026-final`](https://github.com/Team1507/1507Labs/tree/labs-2026-final). It uses 2026 APIs and does not match current 1507Labs or 1507Base code. See [[Archive (2026)|Archive-2026]] for what carried over to 2027.

**Navigation:**  
➡️ [[Overview — RRT Path Generator|RRT-Overview]]  
➡️ [[Generating Paths|RRT-Generating-Paths]]  
➡️ [[Visualization Tools|RRT-Visualization]]  
➡️ [[Autonomous Integration|RRT-Autonomous-Integration]]  

# **Advanced Options**  
### *Tuning, optimizing, and extending your RRT implementation*

---

# **Why Advanced Options Matter**
Your RRT implementation already supports:

- Collision‑aware sampling  
- Reef inflation  
- RRT → RRT\* rewiring  
- Fallback straight‑line trajectories  
- WPILib trajectory generation  

But RRT is highly tunable.  
Small changes to parameters can dramatically affect:

- Path smoothness  
- Planning speed  
- Reliability  
- Obstacle avoidance  
- Autonomous consistency  

This page explains how to tune and extend the system for maximum performance.

---

# **1. Core Parameters You Can Tune**

Your `RRTGenerator` exposes several key parameters:

```java
int maxSamples = 600;
double stepSize = 0.4;
double neighborRadius = 0.8;
double goalSnapRadius = 0.6;
```

Here’s what each one does — and how to tune it.

---

## **maxSamples — Exploration Budget**
Controls how many random samples the tree attempts.

- **Higher values** → more reliable, slower  
- **Lower values** → faster, less reliable  

Recommended ranges:

- **Fast testing:** 200–300  
- **Competition:** 500–700  
- **Heavy obstacle fields:** 800–1200  

---

## **stepSize — Expansion Distance**
How far each tree extension moves toward a sample.

- **Large stepSize**  
  - Faster exploration  
  - Less smooth paths  
  - More likely to skip narrow passages  

- **Small stepSize**  
  - Smoother paths  
  - Better obstacle avoidance  
  - Slower to reach goal  

Recommended: **0.3–0.5 meters**

---

## **neighborRadius — RRT\* Rewiring Radius**
Controls how aggressively the tree optimizes itself.

- **Large radius**  
  - More rewiring  
  - Smoother, shorter paths  
  - More CPU time  

- **Small radius**  
  - Faster  
  - Less optimal paths  

Recommended: **0.6–1.0 meters**

---

## **goalSnapRadius — Goal Connection Threshold**
How close a node must be to the goal before attempting a final connection.

- **Large radius**  
  - Reaches goal more easily  
  - Risk of connecting through tight spaces  

- **Small radius**  
  - More precise  
  - Harder to reach goal  

Recommended: **0.4–0.7 meters**

---

# **2. Obstacle Handling Options**

Your implementation already supports:

- Reef polygon inflation  
- Robot footprint collision checks  
- Edge sampling for clearance  
- Segment‑polygon intersection  

But you can extend it further.

---

## **Option A — Dynamic Obstacles**
You can add:

- Other robots  
- Game pieces  
- Temporary no‑go zones  

By injecting additional polygons into the clearance checks.

---

## **Option B — Variable Inflation**
Instead of a fixed inflation margin:

- Inflate more when moving fast  
- Inflate less when precision is needed  
- Inflate differently for front vs. side of robot  

This can improve safety around tight structures.

---

## **Option C — Multi‑Polygon Fields**
Your generator already handles one reef polygon.  
You can extend it to:

- Multiple reefs  
- Walls  
- Charging stations  
- Field elements  

Just add them to the collision checks.

---

# **3. Path Smoothing Options**

Your current RRT\* rewiring already improves path quality.  
But you can add:

---

## **Option A — Shortcut Smoothing**
After extracting the waypoint list:

- Randomly pick two points  
- Check if a straight line between them is collision‑free  
- If yes → replace the segment  

This dramatically reduces path length.

---

## **Option B — Cubic or Quintic Splines**
Convert the waypoint list into:

- Cubic Hermite splines  
- Quintic splines  
- Bezier curves  

This produces extremely smooth trajectories.

---

## **Option C — Time Parameterization**
You already use WPILib’s trajectory generator.  
You can tune:

- Max velocity  
- Max acceleration  
- Max centripetal acceleration  

To match your drivetrain’s real capabilities.

---

# **4. Performance Optimization**

Your implementation is already efficient, but here are ways to improve runtime:

---

## **Option A — KD‑Tree for Nearest Neighbor**
Replace linear search with a KD‑tree:

- Reduces nearest‑node lookup from O(n) → O(log n)  
- Huge improvement for large trees  

---

## **Option B — Parallel Edge Collision Checks**
Edge sampling is the slowest part.  
You can parallelize:

- Segment sampling  
- Polygon intersection tests  

Java streams or a small thread pool work well.

---

## **Option C — Early Termination**
Stop early when:

- A good enough path is found  
- The tree is close to the goal  
- Time budget is exceeded  

This keeps autonomous responsive.

---

# **5. Debugging & Logging Options**

Your generator already prints:

```
[RRT] nodes=###, waypoints=###, time=## ms
```

You can extend this with:

- Fallback usage  
- Number of rewires  
- Number of rejected samples  
- Collision statistics  
- Average edge length  
- Goal connection attempts  

This helps diagnose tuning issues.

---

# **6. Experimental Features You Can Add**

These are optional but powerful:

---

## **Bidirectional RRT**
Grow two trees:

- One from start  
- One from goal  

Connect them in the middle.

---

## **RRT‑Connect**
Aggressive extension toward the goal:

- Faster  
- Less optimal  
- Great for open fields  

---

## **Informed RRT\***
Once a path is found:

- Restrict sampling to an ellipse around the optimal path  
- Dramatically improves convergence  

---

## **Heuristic‑Guided Sampling**
Bias sampling toward:

- The goal  
- Open space  
- Away from obstacles  

This reduces wasted samples.
Use RRT paths inside multi‑step autonomous routines.