> 🗄️ **Archived (2026).** This page describes 2026 RoboRIO code, saved at tag [`labs-2026-final`](https://github.com/Team1507/1507Labs/tree/labs-2026-final). It uses 2026 APIs and does not match current 1507Labs or 1507Base code. See [[Archive (2026)|Archive-2026]] for what carried over to 2027.

# **🧭 Updating Navigation Nodes**

Navigation Nodes act as the **single source of truth** for your robot’s understanding of the field. When a new game is released or the field geometry changes, updating the Nodes is the first step in preparing your navigation, path planning, and autonomous systems for the new season.

This page explains the workflow for updating Nodes, how to extract accurate geometry, and how to validate your changes.

---

# **📌 Why Nodes Need Updating**

Each season introduces:

- New field structures  
- New scoring elements  
- New traversal paths  
- New AprilTag layouts  
- New autonomous strategies  

Because Nodes encode the **semantic map** of the field, updating them ensures:

- Navigation remains accurate  
- Path planning remains safe  
- Vision localization remains consistent  
- Autonomous routines remain readable and maintainable  

Nodes are designed to be updated **once per season**, with all other systems adapting automatically.

---

# **📐 Step 1 — Gather Field Geometry**

Start by collecting the official field documentation:

- Field drawings  
- AprilTag coordinate tables  
- Field perimeter dimensions  
- Structure dimensions and orientations  

These documents provide the authoritative source for:

- Structure centers  
- Field boundaries  
- Tag positions  
- Clearances and offsets  

Accurate geometry is the foundation of accurate Nodes.

---

# **📍 Step 2 — Define Structure Nodes**

For each major field element:

1. Identify its center or primary interaction point  
2. Convert all measurements to meters  
3. Express the position in the field coordinate frame  
4. Add a `CENTER` node for that structure  

Structure nodes act as anchors for approach nodes, traversal paths, and vision alignment.

---

# **🧩 Step 3 — Generate Approach Nodes**

Approach nodes are computed from structure nodes using:

- A consistent offset distance  
- A meaningful approach direction  
- A rotation that faces the structure  

This ensures:

- Clean MoveToPose alignment  
- Predictable approach behavior  
- Safe scoring and pickup paths  

Approach nodes should be recomputed whenever:

- Structure geometry changes  
- Robot size or capabilities change  
- Strategy changes require new approach angles  

---

# **🛣️ Step 4 — Define Traversal and Midfield Nodes**

Traversal nodes represent:

- Lanes  
- Corridors  
- Safe paths  
- Routing anchors  

Midfield nodes represent:

- Neutral positions  
- Transition points  
- Traffic‑avoidance paths  

These nodes help shape the robot’s movement across the field and should be updated based on:

- New obstacles  
- New traffic patterns  
- New autonomous strategies  

---

# **🚀 Step 5 — Update Start and Endgame Nodes**

Starting nodes define where autonomous routines begin.  
Parking/endgame nodes define where the robot should finish.

Update these based on:

- Alliance wall geometry  
- Starting zone layout  
- Endgame scoring requirements  
- Multi‑robot coordination needs  

These nodes make autonomous routines modular and reusable.

---

# **🧪 Step 6 — Validate Nodes in Simulation**

Before running on a real robot:

- Visualize nodes on a field diagram  
- Load them into simulation  
- Run MoveToPose tests  
- Generate RRT paths  
- Validate approach angles  
- Check for collisions or unsafe clearances  

Simulation helps catch geometry errors early.

---

# **👁️ Step 7 — Validate Nodes with Vision**

Once the robot is on the field:

- Compare AprilTag‑based pose estimates to structure nodes  
- Check alignment at approach nodes  
- Verify that rotations match expected orientations  
- Confirm that distances and offsets feel correct  

Vision validation ensures the robot’s internal map matches the real field.

---

# **🔧 Step 8 — Update Autonomous Routines**

After Nodes are updated:

- Replace old node references  
- Adjust scoring paths  
- Update pickup cycles  
- Re‑tune approach distances if needed  

Because autonomous routines reference **named nodes**, updating them is usually straightforward.