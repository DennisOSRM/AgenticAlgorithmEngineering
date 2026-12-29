# Anytime sequencing on one core: check why the exact solver's results are refused, then put a fast annealer in front of CP-SAT

## Problem

Improving a sequence of 20 to 80 items (chosen from a few hundred, with transition costs, time-dependent costs and hard sliding-window limits) with a small time budget on one CPU core. The starting point was a large neighbourhood search: OR-Tools CP-SAT solves one short section after the other (circuit model), everything else fixed, and a check of the complete plan accepts or refuses each result.

- **Metric:** per instance, the average over the first 600 s of processor time of (cost saved so far / best saving known before the session); geometric mean over 15 instances, 2 seeds. Higher is better.
- **Guards:** no new hard violation, primary cost never higher, secondary cost not worse on average, judged by a frozen copy of the cost code.

## What Worked

In the order they were found:

1. **Compare the gain the solver promises with the gain that is accepted (+10 %).** CP-SAT "gained" three times as much as arrived in the plan. A diff of the costs by rule showed why: a section could get longer and shift everything after it, which changed a transition far outside the section. One linear constraint (how late a section may end) fixed most refusals.
2. **Primary objective first at all short lengths, secondary objective later (+17 %).** 60 % of the time went to the secondary stage, mostly where the primary stage had gained nothing. Needs a memory of sections already solved to the end; that memory alone gave nothing.
3. **Short time limits and `cut_level = 0` together (+10 %), each alone nothing.** A tenth of the sections took over half of the time. Short limits help only if the normal solves fit into them, and faster solves help only if the hard ones don't absorb the time saved. On 252 saved models, `cut_level = 0` with `linearization_level = 1` took 0.33 s instead of 0.79 s (shifted geometric mean, linearization 2 with cuts before). Core-based search, objective probing and LB tree search were all slower on these small models.
4. **Simulated annealing over the whole sequence before CP-SAT (+12 %).** The section-wise search was stuck in a local optimum, which no solver setting could change. An annealer that existed already was refused most of the time until it got the one boundary cost it did not know.
5. **A six times faster annealer (+19 %), with identical results per step:**
   - draw the Metropolis threshold first (`limit = cur - T * log(u)`) and stop evaluating a candidate as soon as its partial cost is above it; evaluate cheap terms first,
   - keep prefix sums of times and costs and evaluate only from the first changed position; sliding windows then need checking only for the changed suffix.

## Experiment Data

| State | Speed | Cost saved after 600 s | after 60 s |
|---|---|---|---|
| Baseline | 0.55 | 249 | 139 |
| + 1 | 0.61 | 257 | |
| + 2 | 0.69 | 298 | |
| + 3 | 0.77 | 303 | |
| + 4 | 0.87 | 344 | |
| + 5 | 1.03 | 393 | 368 |

Nine held-out instances with new seeds: ratio 1.52, better on 9 of 9. The best version reaches the baseline's 600 s result after about 15 s.

## What Didn't Work

- Longer annealing runs, runs of growing length, more runs after CP-SAT: all within 3 %.
- CP-SAT's full presolve on models that a Lagrangian bound had already pruned.
- **Ablation:** annealing alone for the whole time is about as good as the hybrid (speed 0.96, final result 1 % better). Once the annealer is fast, the exact solver adds little within this budget.

## Lessons for Measuring

- Use processor time as the budget on a shared machine, and run base and candidate in the same batch. Unchanged instances then reproduced within 1 %.
- Anytime searches are path-dependent: single instances moved by 20 % for changes with no average effect. Decide on paired log ratios over instances.
- Save real solver models and tune solver settings on them offline: 45 settings in about an hour and a half.

## Environment

OR-Tools CP-SAT 9.14 with one worker, Python 3.11, Numba for the annealer, one core and 6 GB per run.
