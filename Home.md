# 🧪 1507Labs

**1507Labs** is Team 1507's experiment repo. We use it to try new robot systems on a copy of [1507Base](https://github.com/Team1507/1507Base) before anything goes into the real robot code.

## How it works

- **`main` is an exact copy of 1507Base** (WPILib 2027, SystemCore, Commands v3). Nobody experiments on `main`.
- **Each experiment is its own branch,** `exp/<name>`, made from `main`.
- **Each experiment has one wiki page,** `Experiment-<Name>`, listed below. The wiki has no branches, so this page is how experiments stay organized.
- **A proven experiment is promoted to 1507Base.** An abandoned one is tagged and archived.

The full rules are on [[Rules|Rules]]. To learn how the base code works (swerve, autos, logging), see the [1507Base wiki](https://github.com/Team1507/1507Base/wiki).

## Active experiments

| Experiment | Branch | Status | Goal |
|---|---|---|---|
| [[Policy Driver|Experiment-Policy-Driver]] | `exp/policy-driver` | Working in simulation | Drive autos with the trained policy from [Swerve-Policy-Playground](https://github.com/Team1507/Swerve-Policy-Playground), run in Java on SystemCore: `new AutoSequence(Driver.POLICY)` |

## Ideas for later

| Idea | Notes |
|---|---|
| Auto path tester | Run every auto in the simulator and fail on a collision, leaving the field, and similar problems |
| Better simulation | CTRE motor simulation plus a simulated battery (current draw, voltage sag) |

## Finished experiments

None yet in 2027.

## Archive

The 2026 (RoboRIO) experiments are on [[Archive (2026)|Archive-2026]]: Shooter PID Tuner, RRT, QuestNav, PhotonVision, Regression tools, Nodes, the first AutoSequence, Policy Assist. They use 2026 APIs. Read them for ideas, not for code.
