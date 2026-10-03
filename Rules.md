# 📏 Rules

How 1507Labs is organized. Short version: **`main` is 1507Base, every experiment is a branch, every branch has one wiki page.**

---

## 1. `main` is 1507Base

- `main` is an exact copy of [1507Base](https://github.com/Team1507/1507Base)'s `SystemCore` branch. **Nobody commits experiment code to `main`.**
- The only commits on `main` are **syncs from 1507Base** and changes to the **Labs-only files**: `README.md` and `.claude/settings.local.json`. Nothing else may differ from 1507Base.
- Never merge an experiment branch into `main`. Proven work goes to 1507Base first and comes back to `main` with the next sync (rule 5).

## 2. One experiment = one branch = one wiki page

| Thing | Name | Example |
|---|---|---|
| Branch | `exp/<name>` (lowercase, dashes) | `exp/policy-driver` |
| Wiki page | `Experiment-<Name>` | `Experiment-Policy-Driver` |
| Final tag (when finished) | `exp-<name>-final` | `exp-policy-driver-final` |

- Make the branch from an up-to-date `main` (commands in the [README](https://github.com/Team1507/1507Labs#starting-an-experiment)) and push it right away.
- On the same day, make the wiki page from the template below, add it to the **Active experiments** table on [[Home|Home]] and to the sidebar.
- One experiment per branch. If an experiment needs another one's work, say so on its page and merge that branch in. Don't combine unrelated ideas on one branch.
- CI builds and tests every branch on every push. **Keep your branch green**: a broken build blocks promotion.

## 3. Where documentation goes

The wiki has no branches, so everything is split like this:

| Kind of document | Where | Why |
|---|---|---|
| Status, goal, results, how to run it | The experiment's **wiki page** | One place anyone can check, whatever branch they're on |
| Specs, designs and data formats that change with the code | **`docs/` on the experiment branch** | They stay in step with the code and get promoted with it |
| How 1507Base itself works | The [1507Base wiki](https://github.com/Team1507/1507Base/wiki) | Labs doesn't repeat it |

The wiki page links to the branch's `docs/` files. When the experiment is promoted, its `docs/` go to 1507Base with the code.

## 4. Keep the change easy to promote

The experiment's change is `git diff main..exp/<name>`. Keep that diff something 1507Base could take:

- **Add, don't rewrite.** Put new code in new classes. Use the hooks 1507Base already has (for example `RouteDriver` and `AutoBuilder.policyDriver` for drivers) instead of changing core classes.
- If the experiment does need a change in 1507Base's own code, keep it small and note it on the wiki page under **Changes to base code**.
- Follow 1507Base's style: the Warlocks header, the package layout (`org.team1507.lib.core` for season-independent code, `org.team1507.robot` for robot code), tests next to the code.
- **Every experiment has tests.** `./gradlew build` runs them; promotion needs them.
- Large generated files (trained weights, logs, recordings) stay out of git unless the robot needs them at runtime (`src/main/deploy/`).

## 5. When 1507Base changes

1. Sync `main`: copy 1507Base's files in (everything except `.git` and the Labs-only files), check that only the Labs-only files differ, build, commit `Sync with 1507Base <commit>`, push.
2. Merge `main` into **every active** experiment branch (`git switch exp/<name>`, `git merge main`), build, push.

Fixes found in Labs that belong in the base (bugs, not experiment features) go to 1507Base right away. Don't hold them on an experiment branch.

## 6. Ending an experiment

Every experiment ends one of two ways:

| Outcome | Steps |
|---|---|
| **Promoted** (proven on a real robot) | 1. Apply `git diff main..exp/<name>` to 1507Base and update the 1507Base wiki. 2. Sync Labs `main` (rule 5). 3. Tag the branch `exp-<name>-final` and delete the branch. 4. Set the wiki page's status to **Promoted**, link the 1507Base commit, and move it from **Active** to **Finished** on Home and the sidebar |
| **Stopped** (didn't work, or no longer needed) | 1. Write down on the wiki page what was learned and why it stopped. 2. Tag `exp-<name>-final` and delete the branch. 3. Set status to **Stopped** and move it to **Finished** |

**Tag before deleting.** The tag keeps the code forever. Deleting the branch keeps the branch list showing only what's active.

At the end of each season, finished pages move into an `archive-<year>/` folder in the wiki repo with an archive index, the same way as [[Archive (2026)|Archive-2026]].

---

## Experiment page template

Copy this into a new page named `Experiment-<Name>`:

```markdown
# 🧪 Experiment: <Name>

| | |
|---|---|
| **Branch** | `exp/<name>` |
| **Status** | Starting / In progress / Testing on robot / Promoted / Stopped |
| **Owner** | <who to ask> |
| **Started** | YYYY-MM-DD |
| **Based on 1507Base** | `<commit>` (update on each sync) |

## Goal
What this experiment should prove, in one or two sentences, and how we'll know it worked.

## How it works
Short explanation. Link the specs in `docs/` on the branch.

## How to run it
Commands and Driver Station / dashboard steps to try it in the simulator and on the robot.

## Changes to base code
Any change to 1507Base's own classes (not new files). "None" is the goal.

## Status log
- YYYY-MM-DD: what happened

## Results
What we measured. Fill in before promoting or stopping.
```
