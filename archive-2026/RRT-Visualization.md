> 🗄️ **Archived (2026).** This page describes 2026 RoboRIO code, saved at tag [`labs-2026-final`](https://github.com/Team1507/1507Labs/tree/labs-2026-final). It uses 2026 APIs and does not match current 1507Labs or 1507Base code. See [[Archive (2026)|Archive-2026]] for what carried over to 2027.

**Navigation:**  
➡️ [[Overview — RRT Path Generator|RRT-Overview]]  
➡️ [[Generating Paths|RRT-Generating-Paths]]  
➡️ [[Autonomous Integration|RRT-Autonomous-Integration]]  

# **RRT Visualization Tools**
### *How to understand, inspect, and debug RRT trees and trajectories*

---

# **Why Visualize the RRT?**
RRT is a sampling‑based algorithm. It builds a tree of random points that expand outward until they reach the goal.  
Seeing the tree helps students understand:

- How the planner explores free space  
- Why some paths are longer or more curved  
- How obstacles influence the tree shape  
- When tuning parameters are too strict or too loose  
- Why the fallback path might trigger  

A visualization turns the algorithm from “magic” into something intuitive and teachable.

---

# **What an RRT Tree Looks Like**
An RRT tree has three main components:

- **Nodes** — random valid points in free space  
- **Edges** — straight‑line connections between nodes  
- **Final Path** — the optimized sequence of nodes from start → goal  

Below is a simple example of what an RRT tree *conceptually* looks like.

This is **not** generated from your robot — it’s a hand‑crafted SVG so GitHub Wiki can render it — but it visually matches the structure of a real RRT.

---

# **How to Visualize Your Robot’s Actual RRT Tree**
If you want to visualize the *real* tree your robot generates, you have two options:

---

## **Option 1 — Export Tree Data to CSV**
Log:

- Node positions  
- Parent indices  
- Final waypoint list  

Then load it into:

- Python (matplotlib)  
- Excel  
- Desmos  
- Jupyter Notebook  

This is the easiest way to get a high‑fidelity plot.

---

## **Option 2 — Render Live in SmartDashboard / AdvantageScope**
You can publish:

- Nodes as `Field2d` objects  
- Edges as line segments  
- Final path as a polyline  

AdvantageScope supports:

- Polylines  
- Field overlays  
- Real‑time updates  

This gives you a live view of the tree during autonomous.

---

# **What to Look For in a Visualization**
A good RRT tree should:

- Spread widely through free space  
- Bend around obstacles  
- Converge toward the goal  
- Produce a smooth final path  

If you see:

- **All nodes clustered** → stepSize too small  
- **Tree failing to reach goal** → goalSnapRadius too small  
- **Tree hitting obstacles** → inflate too small  
- **Very long paths** → neighborRadius too small  

Visualization makes tuning dramatically easier.

---

# **Where to Go Next**
➡️ [[Generating Paths|RRT-Generating-Paths]]  
Learn how to call and tune the planner.

➡️ [[Autonomous Integration|RRT-Autonomous-Integration]]  
Use RRT paths inside multi‑step autonomous routines.

➡️ [[Advanced Options|RRT-Advanced]]  
Explore tuning, rewiring, and performance optimization.