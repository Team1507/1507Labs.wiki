> 🗄️ **Archived (2026).** This page describes 2026 RoboRIO code, saved at tag [`labs-2026-final`](https://github.com/Team1507/1507Labs/tree/labs-2026-final). It uses 2026 APIs and does not match current 1507Labs or 1507Base code. See [[Archive (2026)|Archive-2026]] for what carried over to 2027.

# **🧭 Node Categories & Field Map**

Navigation Nodes represent meaningful locations on the field, organized into categories that reflect how the robot interacts with the environment. These categories help structure your navigation system, making it easier to reason about movement, plan paths, and write autonomous routines.

This page explains the major types of nodes you’ll typically define in a robotics codebase and how they fit together into a coherent field map.

---

# **📌 Why Categorize Nodes?**

Organizing nodes into categories provides:

- **Clarity** — Students can quickly understand what each node represents  
- **Structure** — Nodes form a semantic map of the field  
- **Scalability** — New field elements can be added cleanly  
- **Maintainability** — Updating one category doesn’t affect others  
- **Navigation consistency** — Path planners and navigation systems can rely on predictable patterns  

Categories turn a flat list of coordinates into a **meaningful field model**.

---

# **🏗️ Core Node Categories**

Below are the most common categories used in a modern navigation system. These categories are intentionally field‑agnostic — they describe *roles* rather than specific game elements.

---

## **1. Structure Nodes**
These represent the centers or key interaction points of major field structures.

Examples of what might fall into this category:

- Scoring structures  
- Field obstacles  
- Landmarks used for localization  
- Vision‑relevant targets  

Structure nodes act as **anchors** for navigation and vision.

---

## **2. Approach Nodes**
Approach nodes are positioned at a consistent offset from a structure and oriented toward it.

They are used for:

- Clean alignment  
- Safe approach angles  
- Scoring or pickup positioning  
- Vision correction  
- MoveToPose targets  

Approach nodes ensure the robot interacts with structures **predictably and safely**.

---

## **3. Entry & Exit Nodes**
These nodes define safe or efficient ways to enter or leave an area.

They are useful for:

- Pickup zones  
- Loading stations  
- Human‑player interactions  
- Narrow corridors  
- Traffic‑heavy regions  

Entry/exit nodes help shape **flow** through the field.

---

## **4. Traversal Nodes**
Traversal nodes define lanes or corridors the robot can use to move efficiently across the field.

They support:

- High‑speed driving  
- RRT corridor shaping  
- Avoiding congested areas  
- Multi‑robot coordination  

Traversal nodes form the **backbone** of your path planning.

---

## **5. Midfield Nodes**
Midfield nodes represent neutral or central positions that help the robot:

- Re‑center itself  
- Transition between tasks  
- Avoid obstacles  
- Route around traffic  

They act as **routing hubs** for navigation.

---

## **6. Starting Nodes**
Starting nodes define the robot’s initial positions at the beginning of autonomous.

They are:

- Easy to reference  
- Easy to adjust  
- Consistent across routines  

Starting nodes make autonomous scripts **modular and reusable**.

---

## **7. Parking / Endgame Nodes**
These nodes represent final positions the robot should reach at the end of a match.

They support:

- Endgame scoring  
- Safe shutdown positions  
- Multi‑robot coordination  

Parking nodes ensure the robot ends the match **intentionally and safely**.

---

# **🗺️ How Categories Form a Field Map**

When combined, these categories create a **semantic field map**:

- Structure nodes define *where things are*  
- Approach nodes define *how to interact with them*  
- Entry/exit nodes define *how to reach them*  
- Traversal and midfield nodes define *how to move between them*  
- Start and park nodes define *how routines begin and end*  

Together, they give your robot a **complete mental model** of the field.

---

# **🔧 How Categories Are Implemented in Code**

Nodes are typically grouped into nested classes:

```java
Nodes.Hub.CENTER
Nodes.Depot.ENTRY_LEFT
Nodes.Midfield.SAFE_RIGHT
Nodes.Start.CENTER
```

This structure:

- Keeps related nodes together  
- Makes autocomplete useful  
- Prevents naming collisions  
- Improves readability  