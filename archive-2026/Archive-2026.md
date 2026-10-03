# 🗄️ Archive (2026)

Everything on this page is **2026 RoboRIO code**: older WPILib APIs, and not the current 1507Labs or 1507Base code. Read it for ideas. To use an idea in 2027, redo it on a new `exp/<name>` branch (see [[Rules|Rules]]).

## Where the 2026 code is

| Code | Where | Contents |
|---|---|---|
| **Original Labs** (the topics on this wiki) | Commit [`1073e94`](https://github.com/Team1507/1507Labs/tree/1073e943a3363721a17c79416021b483611bc6ba) (2026-06-16), `frc.robot` / `frc.lib` packages | Shooter PID Tuner, RRT, PhotonVision, Regression tools, GearRatio, FlywheelModel, Nodes, the first AutoSequence |
| **Late 2026 Labs** (after the June reset to the 1507Base skeleton) | Tag [`labs-2026-final`](https://github.com/Team1507/1507Labs/tree/labs-2026-final), branch `archive/2026-experiments`, `org.team1507` packages | Policy Assist over NetworkTables (`PolicyAssist`), `Shooter` + `ShooterModel`, `QuestNavSubsystem` |

## Topics, and what happened to them in 2027

| Topic | What it was | 2027 status | Pages |
|---|---|---|---|
| **Shooter PID Tuner** | Runs the shooter through ramp, spike and recovery phases, measures overshoot / rise / settling, and writes a PID report | Not ported | [[Overview|Shooter-PID-Tuner]] · [[Quick Start|Shooter-PID-Tuner-Quick-Start]] · [[Technical Report|Shooter-PID-Tuner-Technical-Report]] · [[Report Guide|Shooter-PID-Tuner-Report-Guide]] · [[Integration|Shooter-PID-Tuner-Integration]] · [[Troubleshooting|Shooter-PID-Tuner-Troubleshooting]] |
| **RRT Path Generator** | Live obstacle-aware path planning (RRT / RRT\*) producing a WPILib Trajectory | Not ported. The policy driver experiment covers obstacle avoidance in autos | [[Overview|RRT-Overview]] · [[Generating Paths|RRT-Generating-Paths]] · [[Visualization|RRT-Visualization]] · [[Auto Integration|RRT-Autonomous-Integration]] · [[Advanced|RRT-Advanced]] · [[Nodes + RRT|Nodes-RRT]] |
| **QuestNav** | Meta Quest headset as a SLAM pose sensor, fused into the pose estimator | Waiting for QuestNav's 2027 build. 1507Base keeps the subsystem in `parked/` and has the `VisionConsumer` hook | [[Overview|QuestNav-Overview]] · [[Architecture|QuestNav-Architecture]] · [[Integration|QuestNav-Integration]] · [[Examples|QuestNav-Examples]] · [[Nodes + QuestNav|Nodes-QuestNav]] |
| **PhotonVision** | AprilTag pose estimation feeding the pose estimator, sharing a `VisionSystem` base class with QuestNav | Not ported | [[Overview|PhotonVision-Overview]] · [[Quick Start|PhotonVision-Quick-Start]] · [[Pose|PhotonVision-Pose]] · [[Integration|PhotonVision-Integration]] · [[Debugging|PhotonVision-Debugging]] |
| **Regression Model Tools** | Logs shots, students label them, a quadratic distance→RPM model is trained and loaded from `model.json` | Not ported (late 2026 had `ShooterModel` on `labs-2026-final`) | [[Overview|Regression-Overview]] · [[Data Collection|Regression-Data-Collection]] · [[Training|Regression-Training]] · [[Integration|Regression-Integration]] · [[Tips|Regression-Tips]] |
| **Navigation Nodes** | Named field locations (`Nodes.Hub.CENTER`) instead of magic numbers | **In 1507Base**, rewritten (`robot/auto/nodes`, checked by `NodeBoundsTest`). See the 1507Base wiki | [[Overview|Nodes-Overview]] · [[Implementation|Nodes-Implementation]] · [[Categories|Nodes-Categories]] · [[Approach Nodes|Nodes-Approach]] · [[Updating|Nodes-Updating]] |
| **AutoSequence Builder** | Fluent builder for auto routines from nodes and actions | **In 1507Base**, rewritten (checkpoints, endpoints, mirroring, classic/policy drivers). See the 1507Base wiki | [[Overview|AutoSequence-Overview]] · [[Architecture|AutoSequence-Architecture]] · [[Routines|AutoSequence-Routines]] · [[Extending|AutoSequence-Extending]] · [[Chooser|AutoSequence-Chooser]] |
| **GearRatio** | Unit-safe motor ↔ mechanism speed and torque conversion | Not ported | [[Mechanics Overview|Utilities-Mechanics-Overview]] · [[GearRatio|Utilities-GearRatio]] |
| **FlywheelModel** | DC motor + flywheel physics model for shooter simulation | Not ported. The "Better simulation" idea in the README would replace it | [[FlywheelModel|Utilities-FlywheelModel]] |
| **Policy Assist** | Teleop assist: the SAC policy from Swerve-Policy-Playground, run in Python and talking to the robot over NetworkTables | Replaced by the [[Policy Driver experiment|Experiment-Policy-Driver]] (policy runs in Java, for autos) | None (code on `labs-2026-final`) |

## 2026 notes on what to bring back

Written in mid-2026 when Labs was reset. Kept as written:

- **High:** PhotonVision + shared VisionSystem, QuestNav, Navigation Nodes, GearRatio
- **Medium:** RRT, AutoSequence, FlywheelModel
- **Lower:** Shooter PID Tuner, Regression tools
