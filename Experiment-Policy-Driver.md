# 🧪 Experiment: Policy Driver

| | |
|---|---|
| **Branch** | [`exp/policy-driver`](https://github.com/Team1507/1507Labs/tree/exp/policy-driver) |
| **Status** | In progress: working in simulation, not yet driven on a robot |
| **Owner** | Kelly Topolski |
| **Started** | 2026-10-05 |
| **Based on 1507Base** | `c52be20` (SystemCore) |
| **Policy** | Swerve-Policy-Playground `path_randomizer`, `run_20261005_0027/randomizer_final.zip` (2.5M steps) |

## Goal

Drive our autos with a **trained neural network** instead of straight lines. A routine written with `new AutoSequence(Driver.POLICY)` should drive through its nodes and **steer around field elements on its own**, with no extra nodes at the corners.

We'll know it worked when the policy autos drive their routes on a real robot without hitting anything, as reliably as the classic versions.

## How it works

```
Swerve-Policy-Playground (Python)          1507Labs exp/policy-driver (Java, on SystemCore)
─────────────────────────────────          ─────────────────────────────────────────────────
train the policy (SAC)                     Robot starts → loads deploy/policy/randomizer_policy.json
        │                                          │
export → randomizer_policy.json  ───────►  every 20 ms during a policy auto:
  (weights + input settings                  build 16 inputs → run the network → drive at that velocity
   + 200 test cases)
```

**Training** happens in [Swerve-Policy-Playground](https://github.com/Team1507/Swerve-Policy-Playground). The robot practices millions of random routes in a simulator and is rewarded for reaching each node and penalized for crashing. The student presentation deck in that repo explains how the training works.

**The export** is one JSON file. It holds:
- the network's weights;
- every setting the robot needs to build the inputs exactly as training did (scales, ray directions, the obstacles);
- 200 situations recorded in Python, with the inputs and the action Python computed for each.

Retraining only means replacing the file; the Java code doesn't change.

**On the robot**, the policy is one more *driver*, next to the classic one. 1507Base already had a slot for it (`AutoBuilder.policyDriver`), so the route runner does everything else the same way for both drivers:

| The policy decides | The route runner decides (same as classic) |
|---|---|
| Which way and how fast to drive toward the current node | Turning to the node's heading (`.heading()`, `.facing()`) |
| | When a node counts as reached (accuracy presets) |
| | The precise last 0.65 m into an endpoint (classic slow-down) |
| | Speed limits (`maxSpeed`, `slow()`), time cutoffs, giving up when stuck |

That's why the robot turns to face the hub while the policy drives. The network only moves the robot; our heading controller rotates it.

### What the network sees (16 inputs)

| Inputs | What | Scaled to |
|---|---|---|
| 0–1 | Robot velocity, field-relative | ÷ 5.04 m/s |
| 2–3 | Robot position on the field | ÷ field length / width |
| 4–5 | Vector to the node it's driving to | ÷ 6 m, at most length 1 |
| 6–7 | Vector to the node after that | the same |
| 8–15 | **Rays:** free distance in 8 directions (every 45°) before the bumper would touch a field element or wall | 0 = touching, 1 = clear for 2 m |

The rays are how it "sees" obstacles. Instead of memorizing where the hub is, it learns to steer away from whichever direction is blocked.

**Output:** a field-relative velocity (x and y, each −1..1 × 5.04 m/s), capped at the node's speed limit. The network is 16 → 256 → 256 → 3 (about 68,000 multiplications), well under 1 ms per loop on the robot.

## The code

All new, in `org.team1507.lib.core.auto.policy` on the branch:

| Class | Job |
|---|---|
| `PolicyRouteDriver` | The driver. Loads the file, and each loop builds the inputs, runs the network and returns the velocity. Logs to `Auto/Policy` |
| `PolicyNetwork` | The network math: matrix multiply + ReLU, tanh on the output |
| `PolicyInputs` | Builds the 16 inputs, including casting the 8 rays against the obstacles listed in the file |
| `Json` | A small JSON reader. WPILib 2027 no longer includes Jackson (which the 2026 `ShooterModel` used) |

### Demo autos

| Auto | What it shows |
|---|---|
| **Policy - Through the Hub** | Both legs aim straight through the hub; the policy drives around it. The classic driver can't run this route |
| **Policy - Around the Hub** | A lap from the right start that cuts across the hub's corners, finishing at the scoring spot facing the hub |
| **Policy - Midfield and Back** | The same steps as "Example Route" with only the driver changed, to compare the two |

### Writing a policy auto

The same as any auto, with `Driver.POLICY`. Use fewer nodes than a classic auto, because the policy finds its own way around obstacles:

```java
return new AutoSequence(Driver.POLICY)
    .resetPose(Nodes.Robot.Start.CENTER)
    .checkpoint(BEHIND_HUB)                 // straight line goes through the hub: the policy goes around
    .endpoint(Nodes.Robot.Start.CENTER)
    .build();
```

Rules that still apply: nodes at most **5 m apart** (checked at build time), and keep a **classic version** of every policy auto as the backup to pick on the Driver Station.

## How to run it

**Simulator**
1. `git switch exp/policy-driver`
2. `./gradlew simulateJava`. If the terminal says Java isn't found, set `JAVA_HOME` to `C:\Users\Public\wpilib\2027_alpha7\jdk`.
3. In the Sim GUI, pick a **Policy - …** auto and enable Autonomous.
4. In AdvantageScope, watch the robot pose and `Auto/Policy`. `Auto/Policy/Source` shows which trained checkpoint loaded. If it's missing, the Driver Station console says why the file didn't load.

**Tests** (`./gradlew build`):
- `PolicyRouteDriverTest`: Java's inputs and actions match Python on the file's 200 cases.
- `PolicyDrivesRoutesTest`: the policy drives all three demo routes in a 20 ms simulation without touching anything.

**Updating the policy:** export a new `randomizer_policy.json` from the playground into `src/main/deploy/policy/`, run `./gradlew build` (the tests use the new file's own test cases), and commit.

**Real robot:** not done yet. For the first drives, add `.maxSpeed(0.5)` to the demo autos and keep a hand on disable.

## Changes to base code

| File | Change |
|---|---|
| `robot/Robot.java` | One line at the end of the constructor: load the policy file into `AutoBuilder.policyDriver` |
| `robot/auto/AutoSequenceTest.java` | The "policy auto without the policy" test now removes the installed policy while it runs |

Everything else is new files.

## Known gaps

| Gap | Effect | Fix |
|---|---|---|
| Trained on the **2026 field**: both hubs and all four trench walls, field 8.21 m wide | The robot avoids those shapes even where nothing is there. 1507Base uses 8.069 m (the official layout) and only knows the Blue hub | Next training: use 1507Base's field. Each season: train on the new field |
| No **speed** input | `maxSpeed` / `slow()` only cap the output; the policy was trained at full speed | Add a speed-limit input in training |
| No **accuracy** input | Trained on a 0.40 m pass radius (`NORMAL`). `PRECISE` checkpoints may overshoot and come back | Add the checkpoint accuracy as an input |
| No **heading** input | Fine for now: our heading controller turns the robot while the policy drives | Later |

## Status log

- **2026-10-05:** Branch created from Labs `main` (1507Base `c52be20`). Path policy exported from the playground (2.5M steps, 90% of fresh routes completed in training). Java driver written; matches Python on all 200 test cases; drives the three demo routes in the test simulation without a collision. Checked in the WPILib simulator: drives the routes, turns, and finishes aimed at the hub.

## Results

| Check | Result |
|---|---|
| Java vs Python, 200 recorded cases | Inputs within 1e-5, actions within 1e-4: **all pass** |
| Network time | Well under 2 ms per loop (on a laptop; to measure on SystemCore) |
| Demo routes, test simulation | Through the Hub 3.2 s, Around the Hub 3.1 s, Midfield and Back 3.0 s, no collisions |
| WPILib simulator | Drives the demo autos, turns while driving, ends aimed to score |
| Real robot | Not yet |
