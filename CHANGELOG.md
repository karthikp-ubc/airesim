# Changelog

All notable changes to AIReSim are recorded here.

---

## [Unreleased] — 2026-12-14

### Fixed: `Simulator.run()` never returned with `bad_server_regeneration=True`

**Affected:** `airesim/simulator.py` (`_bad_server_regen`)

The regeneration process was an unconditional `while True` timeout loop and `env.run()`
has no end time, so after the job finished the event queue never emptied and `run()`
hung forever. No test exercised it through `Simulator.run()` (the regeneration-scale
test drives the process alone with `env.run(until=...)`). The process is now handed
the main-loop process and exits at its first wake-up after the job finishes, before
drawing any random numbers, so results of runs that did terminate are unchanged.
Regression test: `test_bad_server_regeneration_run_terminates`.

### Documentation

A consistency pass over the docs against the code:

- `TUTORIAL.md` §5: diagnosis guidance tables updated to the rerun
  `DIAGNOSIS_SWEEP_REPORT.md` (retirement still helps up to `diagnosis_uncertainty`
  0.8 with `FewestFailuresFirst`; only at 1.0 is `ScoredRemoval` harmful).
- `TUTORIAL.md` §9: ETR figures updated to `SIMULATION_REPORT.md` (61.9%, 9,926 h).
- `TUTORIAL.md` §10: calibration example fixed — the multiplier is
  `bad_rate / good_rate − 1` (≈ 117.5 in the example, not ≈ 30).
- `TUTORIAL.md` §11: a small `lognormal_sigma` does not approximate the exponential.
- `ARCHITECTURE.md`: `validate()` runs in `Simulator.__init__`; PyYAML is a declared
  dependency; diagnosis pseudo-code matches `_main_loop`.
- `CLAUDE.md`, `CONTRIBUTING.md`: new distributions go in
  `Coordinator._sample_residual()`; module and test lists completed.
- `README.md`: all host-selection and escalation policies listed; training-time
  identity holds only when the job never stalls; `max_replications` returns
  `converged=False` (no warning); full output-stat list.
- `config.yaml`, `params.py`: `prob_auto_to_manual` described as independent of the
  auto-repair outcome. `plotting.sensitivity_summary` docstring names the real keys
  (`min_mean`, `max_mean`); `run.py` docstring lists `--adaptive`.
- Test count is now 147 (145 pass, 2 skipped by default).

---

## [Unreleased] — 2026-11-20

### Paper conformance (arXiv 2603.07041v3)

A pass comparing the implementation against the paper found the following; each is
fixed here and covered by `tests/test_paper_conformance.py`.

#### Fixed: job stalled with enough servers to run

**Affected:** `airesim/simulator.py` (`_main_loop` stall loop and depletion guard)

`Scheduler.do_host_selection` succeeds with `job_size` idle servers, but once it failed,
the retry loop kept the job stalled until `job_size + warm_standbys` were idle, so with
the spare pool exhausted the job waited for repairs it did not need. The paper stalls
only "in the hypothetical event we run out of servers in both the working and spare
pools". In a small reproduction (`job_size=10`, `warm_standbys=4`, no spare pool), 120
of 150 stall waits happened with ≥ 10 servers idle. The depletion guard used the same
threshold, so a run could be aborted as `cluster_depleted` while it could still run.
Both thresholds are now `job_size`. Spare-pool preemption still refills the full
complement. At the paper defaults (config.yaml, seeds 42–71) this path is never hit:
all 60 golden runs are unchanged by it.

#### Changed: `diagnosis_probability` defaults to 0.8 (Table I)

**Affected:** `airesim/params.py`, `config.yaml`, docs

The default was 1.0; Table I lists 0.8. Scripts that do not set it explicitly now
run with 20% of failures undiagnosed (the failed server rejoins without repair).

#### New: borrowed spare-pool servers are returned (`return_borrowed_spares`, default on)

**Affected:** `airesim/pool.py`, `airesim/simulator.py`, `airesim/stats.py`

The paper (§II-B) returns spare-pool servers "when the need for additional servers for
the AI job subsides"; previously a preempted server stayed in the working pool forever
(`PoolManager.return_to_spare` was never called). Borrowed servers are now released,
idle and unassigned, whenever the working pool could re-host the whole job without
them (checked before each host selection and when a repaired server returns). Each
re-borrow pays `preemption_wait_time` again. New stat `spare_return_count`. Set
`return_borrowed_spares=False` for the previous behaviour.

#### Fixed: Weibull / lognormal ages reset at every job restart

**Affected:** `airesim/coordinator.py`, `airesim/server.py`

Every run segment redrew every server's time-to-failure from age zero, so after any
failure anywhere in the job all servers were "as good as new" -- wear-out (Weibull
k > 1) was largely cancelled. Servers now carry an `age` (job-running time since last
repair) and the coordinator samples the residual life conditioned on that age;
completing a repair resets it. Exponential runs are unaffected (memoryless).

#### Other

- `bad_server_regen_scale` (default 0.1) replaces the hardcoded factor in
  bad-server regeneration; behaviour unchanged at the default.
- `OneWaySweep` accepts the paper's `OneWaySweep(label, param_name, values)` form;
  the label is used as the sweep name.
- `examples/paper_table1_sweep.py` now covers all 14 Table I parameters (random
  failure rate, systematic multiplier, spare pool size and diagnosis probability were
  missing), sets `diagnosis_probability=0.8`, runs in parallel and writes CSVs and
  Figure 2.
- `tests/prefix_cases.py`: the golden-value equivalence check pins
  `diagnosis_probability=1.0` (the default when the goldens were made), switches off
  `return_borrowed_spares` for the config.yaml runs, and skips the `weibull` case,
  which age-aware sampling deliberately changes.

#### Measured impact (all example experiments rerun at be13c89, paired by seed)

- **Code fixes: no measurable change in training time, except in tight-capacity
  configurations where jobs stall** (see the last bullet of this list). config.yaml, 30 seeds: +0.8 ± 4.6 h (3 of 30 runs differ at all). Table I, rows
  where old and new use the same `diagnosis_probability` (0.6/0.8/1.0, 30 runs per
  pool): Δ ≤ 0.12% per pool, every 95% CI includes 0. Spare return does add
  preemptions at small pools (4112: 50 → 62 per run; 4128: 34 → 46; 4160: 4 → 6),
  but at 20 min each this is a few hours on ~9 900. No run in these experiments stalled.
- **Default `diagnosis_probability` 1.0 → 0.8: +0.5% to +7%.** config.yaml:
  +52.0 ± 14.7 h (+0.53%); Table I: +0.5–0.7%; job-length sweep: +0.4–1.8%;
  2D heat map / scheduling comparison: +2–7%, largest for retirement policies, which
  see fewer correctly attributed failures (scheduling comparison, Random+ScoredRemoval:
  390 → 338 retired, +6.9%). Experiments that set diagnosis explicitly
  (diagnosis_sweep, diagnosis_realistic) are unchanged.
- **Policy ranking changes under the 0.8 default.** In the 2D heat map,
  FewestFailuresFirst+NeverRemove now has the lowest mean in 24 of 25 cells (16
  significantly ahead of Random+ScoredRemoval); at diagnosis 1.0 the split was 13–12.
  (An earlier version of this entry said 21 of 25, and that ScoredRemoval had won
  most cells before; both were misread from a ranking diff.) Part of this is an
  information asymmetry: FewestFailuresFirst counts undiagnosed failures, while
  ScoredRemoval's score and every removal decision see only diagnosed ones. See
  `examples/diagnosis_crossover.py` and DIAGNOSIS_SWEEP_REPORT.md §6 for the
  comparison against FewestAttributedFailuresFirst.
- **Table I / Figure 2 conclusions unchanged.** Training time is dominated by the
  random failure rate (max/min 2.9× over its range) and recovery time (1.47×); every other
  parameter moves it by ≤ 2%, preemption wait time and working-pool size by ≤ 0.3%,
  before and after. The pre-fix baseline is in
  `examples/paper_table1_figures/before_fixes/` (master 63c1900 with this script,
  `--base-diagnosis-probability 1.0`).

#### New: `examples/diagnosis_crossover.py`; reports regenerated

- **Diagnosis crossover sweep** (DIAGNOSIS_SWEEP_REPORT.md §6, 5,040 runs, 30 paired
  seeds): diagnosis probability 0.5–1.0 × seven policies in three payoff-regime cells.
  `Random + ScoredRemoval` beats `FewestAttributedFailuresFirst + NeverRemove` only above
  diagnosis 0.91 / 0.81 / 0.59 (15×/75%, 20×/75%, 25×/90%). Scheduling keeps 84–107%
  of its value as diagnosis falls to 0.5, retirement 46–74%. Scheduling + ScoredRemoval
  is the fastest realistic policy at every diagnosis level.
- **Reports updated with the rerun numbers:** 2D-HEAT_MAP, SCHEDULING_COMPARISON,
  RETIREMENT_POLICY, THRESHOLD_SENSITIVITY, SIMULATION, POLICY_SYNTHESIS, FINDINGS
  (DIAGNOSIS_REALISTIC is generated; DIAGNOSIS_SWEEP's data was unchanged, so it gets a
  provenance note plus §6). Changed conclusions: `HighestScoreFirst` no longer matches
  `FewestFailuresFirst` below diagnosis 1.0 (its scores see only diagnosed failures);
  scheduling + ScoredRemoval now clearly beats ScoredRemoval alone; ScoredRemoval's lead
  over ThresholdRemoval is no longer significant at the mildest settings; the ceiling on
  any node-management policy at Table I defaults rises from 2.3% to 2.9%.
  ARCHITECTURE.md and TUTORIAL.md now qualify the `HighestScoreFirst` ≡
  `FewestFailuresFirst` equivalence.
- **The stall fix matters when capacity is tight** (`stress_scenario.py`, rerun
  2026-11-21: 16 servers of headroom, 10–100 spares, 7-day job). Paired by
  configuration, old vs new code both at diagnosis 1.0: the new code is up to 419 h
  (19%) faster at the 5× failure rate with 10 spares, 147 h (13%) at its 50-spare
  baseline, and unchanged with 100 spares. Turning `return_borrowed_spares` off changes
  nothing there (the pool never has spares to return), so the whole effect is the stall
  threshold: the old code kept the job waiting for `job_size + warm_standbys` servers.
  Jobs still stall heavily (about 1,400 stalls per run with 10 spares), and stall waiting
  is up to 41% of training time — time that is not in the accounting identity in
  FINDINGS.md §1. Spare-pool size remains a high-impact parameter there, with a smaller
  range (5×: 858–1,834 h at diagnosis 1.0, was 862–2,253 h). The diagnosis default then
  lowers times further in the tightest cells (fewer servers away in repair). Written up
  in the new docs/CAPACITY_STRESS_REPORT.md, together with the two reruns below.
- **Other reruns (2026-11-21):** `retirement_sweep.py` (16 servers of headroom):
  conclusions unchanged, `Thresh ≥2/7d` still costs 40–110 h against never retiring;
  code-fix differences are within noise. `scored_sweep.py`: identical except the one
  configuration that depletes the cluster, which now runs until fewer than `job_size`
  servers remain (265 retired instead of 252) and so reports a longer time-to-depletion;
  still no setting beats `NeverRemove`.

Not code issues, noted for the paper: Figure 1 loops a failed repair back into repair,
whereas the text (assumption 5, input 10) reintegrates the server still bad, which is
what the simulator does; and the implementation is now ~2 900 lines, not ~2 700.

---

## [Unreleased] — 2026-09-22

### Correction

#### Report correction: the "policy rarely consulted" explanation for `FewestFailuresFirst`'s null result was wrong

**Affected files:** `docs/SCHEDULING_COMPARISON_REPORT.md`, `docs/2D-HEAT_MAP_REPORT.md`,
`docs/DIAGNOSIS_SWEEP_REPORT.md`, `docs/POLICY_SYNTHESIS_REPORT.md`,
`docs/SIMULATION_REPORT.md`, `examples/diagnosis_realistic_report.py` (regenerates
`docs/DIAGNOSIS_REALISTIC_REPORT.md`)

Every report touching scheduling policy explained `FewestFailuresFirst`'s effect (or
lack of one) by how often `Scheduler.do_host_selection` runs relative to the number of
failures — e.g. "~99.7% of replacements bypass the policy" at the paper defaults. That's
wrong: `do_host_selection` re-picks the *entire* job (`job_size + warm_standbys`) from
the available pool each time it runs, not just the servers needed to fill a gap, so one
full selection can bench every server the policy currently regards as bad, up to the
pool's headroom (`working_pool_size − job_size − warm_standbys`). Only
`Scheduler.swap_in_standby`, the FIFO warm-standby swap between full selections, ignores
the policy.

`FewestFailuresFirst`'s benefit is bounded by headroom relative to the bad-server
population, not by consultation frequency — and further bounded because it can only
bench a bad server that has already failed at least once; one that hasn't yet failed
looks identical to a good one. In the payoff regime (headroom 488 servers against an
initial bad population of ~368, 8%) headroom exceeds the whole bad population, letting a
full selection bench every *known*-bad server; per-replication data show the measured
effect is a 24% reduction in time-averaged faulty servers in the active job
(`faulty_in_active_timeavg`: 129.7 under `FewestFailuresFirst` vs 170.9 under `Random`),
not near-total exclusion. At the paper defaults, headroom is only 48 servers against ~624
initially bad (7.7% coverage) — active-job faulty-server counts there are statistically
indistinguishable between the two policies — and systematic failures also saturate early
in the 256-day run (`SIMULATION_REPORT.md` §5a), so the null result at defaults has two
independent causes, neither of them the FIFO standby design. All four reports' design
caveats, `DIAGNOSIS_REALISTIC_REPORT.md`'s verdict text (`examples/diagnosis_realistic_report.py`,
regenerated), and `POLICY_SYNTHESIS_REPORT.md`'s finding 3 (now finding 4) are rewritten
around the corrected mechanism, with the benching evidence above.

**Follow-up correction (same day):** `faulty_in_pool_timeavg`
(`MonitoredSimulator._monitor` in `examples/sweep_common.py`) counts bad servers across
the *whole* working pool, active job included — not the idle pool, as first written.
Idle (benched) bad servers are `faulty_in_pool_timeavg − faulty_in_active_timeavg`:
112.6 under `FewestFailuresFirst` vs 30.2 under `Random` in the payoff regime (79.3 vs
28.6 in the 2-D heat-map sweep). `faulty_in_pool_timeavg` itself is *higher* under
`FewestFailuresFirst` (242.3 vs 201.1) — it keeps more bad servers in the cluster
overall, because a benched server never fails and so never enters repair and never gets
cured; it trades curing bad servers for avoiding them, and still wins. The "a full
selection can exclude essentially all of it" language was also removed: the measured
active-job reduction is 24% (scheduling sweep) and 16% (heat map), not near-total
exclusion.

#### `POLICY_SYNTHESIS_REPORT.md` rewritten: accounting identity, a ≈2.3% ceiling at
defaults, and why the payoff regime matters

**Affected files:** `docs/POLICY_SYNTHESIS_REPORT.md`

Beyond the `FewestFailuresFirst` correction above, the synthesis now states as findings:
the accounting identity (`training_time = job_length + failures × recovery_time` + small
host-selection and preemption terms, so every policy/parameter effect is exactly its
effect on the failure count); that any node-management policy at the paper defaults is
capped at ≈2.3% of training time (`systematic_failures × recovery_time` = 684.7 × 20 min
≈ 228 h, from `SIMULATION_REPORT.md` §5a's saturation finding); and that the payoff
regime's 14-day job matters because it's too short for its 28% per-attempt repair success
rate (vs. 76% at the paper defaults) to cure the bad-server population before the job
ends (73.8% cured, 26.2% still bad at job end) — not only because its failure-rate
multiplier is high.

#### Oracle caveats added: `FewestFailuresFirst` and `ThresholdRemoval` read ground truth, and `FewestAttributedFailuresFirst` is untested in the payoff regime

**Affected files:** `docs/DIAGNOSIS_SWEEP_REPORT.md`, `docs/POLICY_SYNTHESIS_REPORT.md`

Wherever a report credited either policy with robustness to misattribution or missed
diagnosis, it now states that `FewestFailuresFirst` reads `total_failure_count` and
`ThresholdRemoval` reads `failure_timestamps` — both recorded on the server that truly
failed, before diagnosis runs, including failures diagnosis missed entirely — and that
`FewestAttributedFailuresFirst`, the variant an operator without ground truth could
actually deploy, has been tested only at the paper defaults (where headroom is too small
for any scheduling policy to show an effect) and not in the payoff regime.

#### Fixed: wrong pool size in `SIMULATION_REPORT.md` §5a and finding 7

**Affected files:** `docs/SIMULATION_REPORT.md`

§5a and finding 7 said the initial bad population was "≈622 of 4,600 servers, ≈13.5%" —
4,600 is the payoff regime's working-pool size; the paper-default pool used by that
section's own data is 4,160 (`config.yaml`), giving ≈622/4,160 ≈ 15%, matching
`systematic_failure_fraction = 0.15`. Corrected both instances.

#### Reconciled: `POLICY_SYNTHESIS_REPORT.md`'s bad-server-fraction numbers

**Affected files:** `docs/POLICY_SYNTHESIS_REPORT.md`

Finding 6 (statistical significance from 3% bad servers) and the recommendations table
(a dependable recommendation from ≳12%) used different thresholds from
`THRESHOLD_SENSITIVITY_REPORT.md` without saying so, reading as contradictory. Both
numbers are correct and are now presented together as one monotonic curve from that
report's own bad-server-fraction sweep: significant from 3% (144 servers, −55 h), through
8% (−88.8 h — the payoff regime's own bad-server fraction) to a large, dependable −116 h
to −175 h from 12% (576 servers) to 20% (960 servers).

---

## [Unreleased] — 2026-09-21

### Changes

#### Revert: default escalation policy restored to the DSN'26 paper's model

**Affected files:** `airesim/policies.py`, `airesim/repairs.py`,
`tests/test_repair_escalation_policy.py`, `tests/test_prefix_equivalence.py` (new),
`tests/prefix_cases.py` (new), `tests/generate_prefix_golden.py` (new),
`tests/data/prefix_golden.json` (new)

**What stands and what is reverted.** Commit `8896140` did two things. The
*wiring fix* stands: `RepairShop` consults the injected `RepairEscalationPolicy`
(and no longer takes a `prob_auto_to_manual` argument). The *semantics change* is
reverted: that commit made the default policy escalate only when auto repair had
failed.

**Why.** In the paper, `prob_auto_to_manual` is the probability that auto repair
determines the problem is beyond its scope and escalates. It is independent of
`auto_repair_fail_prob`, which is a *silent* failure (the status says the repair
succeeded), so escalation cannot condition on it. `8896140` inferred the intended
behaviour from `DefaultRepairEscalation`'s code and its `auto_repair_succeeded`
argument, which contradicted that class's own docstring ("escalate ... when auto
repair determines it cannot handle the issue"), and did not check it against the
paper. Under the reverted semantics the escalation rate was
`auto_repair_fail_prob x prob_auto_to_manual` (32% at the Table I defaults)
instead of `prob_auto_to_manual` (80%), so manual repairs, repair failure rates and
training times differed from the paper's model.

**Now.**
- `DefaultRepairEscalation` escalates with probability `prob_escalate` regardless of
  the auto-repair outcome.
- `EscalateOnDetectedFailure` keeps the `8896140` behaviour (escalate with
  probability `prob_escalate` only if auto repair failed). Its docstring states it
  assumes auto-repair failures are observable, which the paper does not.
- `RepairEscalationPolicy.uses_auto_outcome` (default `True`, so existing subclasses
  are unaffected) selects the random-number order: `False` policies decide first,
  receive `auto_repair_succeeded=None`, and the auto outcome is drawn only if the
  server is not escalated. This is the pre-`8896140` order, which is what makes the
  default bit-identical.

**Verification.** `tests/test_prefix_equivalence.py` compares against golden values
generated from `9c7168c` (the commit before `8896140`): six small-cluster cases, and
`config.yaml` at seeds 42-71 with `diagnosis_probability` 1.0 and 0.8 (the
`SIMULATION_REPORT.md` and `sanity.csv` seeds). Every statistic, including the exact
float training time, matches; the 60-run check is enabled with
`AIRESIM_FULL_EQUIVALENCE=1`. Custom policies remain honoured (`test_repair_escalation_policy.py`).

**Impact.** Anything generated between `8896140` and this change used the
outcome-conditioned semantics. For example, `config.yaml` seeds 42-71 give a mean
training time of 9,872.90 h under the paper's model versus 9,832.33 h under the
reverted semantics. The reports and CSVs from that period were regenerated on 2026-09-21 under the
paper's semantics (see the commits from `0cab8fb` onward).

---

### New Features

#### `Server.attributed_failure_count` and `FewestAttributedFailuresFirst`

**Affected files:** `airesim/server.py`, `airesim/simulator.py`, `airesim/stats.py`,
`airesim/scheduling_policies.py`, `airesim/policies.py` (re-export),
`tests/test_attributed_failures.py` (new)

`total_failure_count` is incremented on the server that truly failed, so
`FewestFailuresFirst` sees ground truth even when diagnosis blames the wrong
server. `attributed_failure_count` is incremented only on the server diagnosis
blames (nothing for undiagnosed failures), and `FewestAttributedFailuresFirst`
sorts by it, giving a scheduler that uses only operator-visible information.
The existing `FewestFailuresFirst` is unchanged. `StatsCollector` also gains
`misattributed_repairs` (repair sent to a server that did not fail) and
`nonfaulty_repairs` (repair submitted for a server with `is_bad == False`).
None of this consumes RNG: seeds 42-71 on `config.yaml` reproduced the then-current
`SIMULATION_REPORT.md` mean (9,832.325 h, outcome-conditioned escalation; see the
revert entry above) exactly.

---

### Correction

#### The 2026-08-05 `DefaultHostSelection` fix (`2028107`) changed results by ≈8% in the payoff regime, not "<0.1%" everywhere

**Affected files:** none (documentation-only correction; the code from `2028107` is
unchanged and correct)

**What changed, and why (recap of `2028107`, 2026-08-05):** `DefaultHostSelection.select()`
took `available_servers[:needed]` and shuffled only that prefix, so servers beyond index
`needed` in `available_servers` could never be chosen regardless of RNG seed. This was
silent because a freshly-initialized pool's list order happens to line up with rack
boundaries, and because nothing in the test suite asserted on which specific servers were
selected — but `pool.py`'s `return_to_working` appends repaired servers to the *end* of
`working_pool`, so as the pool churns, `DefaultHostSelection` increasingly favored
early-list (i.e. not-recently-repaired) servers while documented and named as uniform
random. The fix replaced the prefix-shuffle with `rng.sample(available_servers, needed)`,
a true uniform sample of the full pool.

**Why this correction:** the `2028107` CHANGELOG entry claimed the fix left "mean training
time ... statistically unchanged (< 0.1% relative difference across 15 seeds, both under
normal and high-churn conditions)". That check was run only in a low-churn regime. Re-run
here at 15 seeds each, old prefix-shuffle vs current `rng.sample`, `NeverRemove`, same
seeds paired:

| Regime | Old (prefix-shuffle) | New (`rng.sample`) | Δ (new − old) |
|---|---|---|---|
| Paper defaults (`config.yaml`) | 9,861.7 ± 10.3 h | 9,874.4 ± 9.1 h | +12.7 h (+0.13%), SE 8.7 h — within noise, consistent with the original "<0.1%" claim |
| Payoff regime (`examples/scheduling_comparison.py`'s `BASE`: 20× multiplier, 75% manual repair fail, 4,600-server pool) | 2,208.7 ± 9.3 h | 2,394.8 ± 12.6 h | **+186.1 h (+8.4%), SE 15.5 h — a real effect, not noise** |

The payoff regime churns the pool much harder (more failures, more repairs returning
servers to the end of `working_pool`), which is exactly the condition under which the old
prefix bias was worst — so the "<0.1%" claim, true in the low-churn regime it was measured
in, does not generalize. `FewestFailuresFirst`/`HighestScoreFirst`/`PackedByRackFirst`
never call `rng.sample` (they sort deterministically), so they are bit-for-bit unaffected;
only `DefaultHostSelection` ("Random" in the reports) changed.

**Which reports predate the fix (their `Random`/`DefaultHostSelection` rows use the biased
prefix-shuffle selection; everything else about them is unaffected):** the original
`SIMULATION_REPORT.md` and `SCHEDULING_COMPARISON_REPORT.md` (2026-04-02),
`RETIREMENT_POLICY_REPORT.md`, `2D-HEAT_MAP_REPORT.md`, `THRESHOLD_SENSITIVITY_REPORT.md`,
and `DIAGNOSIS_SWEEP_REPORT.md`. All of these have since been regenerated (see the
2026-09-21 entries above and the commits from `8d2f3d1` onward) under the current
`rng.sample`-based selection, so the reports currently in `docs/` are not affected by this
correction — it applies only to anyone comparing against a pre-2026-08-05 checkout or an
archived copy of the original reports.

---

## [Unreleased] — 2026-09-20

### Bug Fixes

#### Bug: injected `RepairEscalationPolicy` was never consulted

> **Status (2026-09-21):** the wiring fix below stands, but the *semantics change*
> (escalating only when auto repair failed, and the Impact paragraph's conclusions
> about escalation rates) is reverted; see "Revert: default escalation policy
> restored to the DSN'26 paper's model" above.

**Affected files:** `airesim/repairs.py`, `airesim/simulator.py`, `tests/test_edge_cases.py`

**Symptom:** `RepairShop` stored the `escalation_policy` it was constructed with
(`self.escalation_policy = escalation_policy`) but `_repair_process` never called
`escalation_policy.should_escalate(...)`. Instead it recomputed the same decision
inline with a bare probability draw, and did so *before* the auto-repair
outcome was known:

```python
auto_handled = self.rng.random() >= self.prob_auto_to_manual
```

This broke `CLAUDE.md`'s "pluggable policies via dependency injection"
invariant for `RepairEscalationPolicy` specifically: a user-supplied subclass
of `RepairEscalationPolicy` had zero effect on simulation output, no matter
what it returned. It also meant the *default* policy's own documented rule —
`DefaultRepairEscalation.should_escalate` returns `False` whenever auto repair
already succeeded, i.e. "only escalate work that's actually still broken" —
was never enforced; escalation instead fired for a fixed fraction of *all*
repairs regardless of outcome.

**How it was found:** During an architecture-conformance review that traced
every constructor-injected policy to its call site. `test_edge_cases.py`'s
`make_repair_shop` helper always set both `prob_auto_to_manual` and
`DefaultRepairEscalation(prob_escalate=...)` to the same value, so the two
code paths were numerically indistinguishable in every existing test.

**Fix:** `_repair_process` now computes `auto_repair_succeeded` first, then
calls `self.escalation_policy.should_escalate(server, auto_repair_succeeded,
self.rng)` to decide escalation — mirroring how `removal_policy.should_remove`
is already called later in the same method. `RepairShop.__init__` no longer
takes a `prob_auto_to_manual` parameter (it was only ever used by the inline
check being removed); `Simulator` still builds
`DefaultRepairEscalation(prob_escalate=params.prob_auto_to_manual)` as the
default when no custom policy is supplied.

**Impact:** This is a genuine simulation-semantics change for anyone relying
on the default escalation policy, not just a fix for custom policies. Auto
repairs that succeed are no longer sent to manual repair at all (previously
~`prob_auto_to_manual` of them were, wasting `manual_repair_time` for no
reason); only auto repairs that actually fail can escalate, and only with
probability `prob_auto_to_manual`. This lowers the effective manual-repair
rate and total repair time for any run with `auto_repair_fail_prob < 1.0`
(the paper-default config uses `auto_repair_fail_prob=0.40`). Existing
`docs/*_REPORT.md` figures that cite an "escalation rate" derived from
`prob_auto_to_manual` alone predate this fix and should be regenerated before
being cited again. All 97 pre-existing tests still pass unchanged — none
asserted on absolute escalation/manual-repair counts.

**New tests:** `tests/test_repair_escalation_policy.py` (7 tests) — proves a
custom policy overrides `prob_auto_to_manual` in both directions, that
`should_escalate` receives the real post-repair outcome rather than a
precomputed guess, and that the default policy now correctly never escalates
an auto repair that already succeeded.

---

## [Unreleased] — 2026-08-05

### Bug Fixes

#### Bug: `DefaultHostSelection` sampled from a prefix, not the full pool

**Affected files:** `airesim/scheduling_policies.py`, `tests/test_scheduling_policies.py`

**Symptom:** `DefaultHostSelection.select()` is documented as "uniform random," but
took `available_servers[:needed]` first and only shuffled *within* that prefix.
Servers beyond index `needed` in `available_servers` could never be selected,
regardless of RNG seed.

**How it was found:** Discovered while verifying the new rack-topology feature.
`PackedByRackFirst` and `DefaultHostSelection` produced *identical* racks-spanned
results on a freshly-initialized pool, because `assign_racks` assigns rack IDs in
the same contiguous order the pool was constructed in — so the old prefix-based
"random" selection happened to line up with rack boundaries by construction. The
bug only became visible once the pool churned (repaired servers are appended to
the *end* of `working_pool` via `pool.py`'s `return_to_working`), at which point
`DefaultHostSelection` continued favoring early-list servers while claiming to be
uniform random.

**Fix:** `select()` now uses `rng.sample(available_servers, needed)` to draw a
true uniform sample from the entire available pool.

**Impact:** This changes *which* specific servers `DefaultHostSelection` picks
(and therefore RNG-call sequencing) but not simulation semantics — mean training
time was verified statistically unchanged (< 0.1% relative difference across
15 seeds, both under normal and high-churn conditions). No existing test asserted
on the specific servers selected, so no other test needed updating.

**New tests:** `tests/test_scheduling_policies.py::TestDefaultHostSelection` —
5 tests, including a regression test (`test_samples_across_entire_pool_not_just_a_prefix`)
that sweeps 50 seeds to confirm servers outside the old prefix window are
selectable, and `test_every_server_selectable_over_many_seeds`.

---

### New Features

#### Rack topology: `Params.enable_topology`, `airesim/topology.py`, `PackedByRackFirst`

**Affected files:** `airesim/topology.py` (new), `airesim/server.py`, `airesim/params.py`,
`airesim/simulator.py`, `airesim/scheduling_policies.py`, `airesim/policies.py` (re-export),
`tests/test_topology.py` (new)

A first step toward hierarchical-cluster modeling: an opt-in rack layer on top of the
flat working/spare pool.

- **`Server.rack_id: int | None`** — new field, defaults to `None` (topology not
  modeled).
- **`airesim/topology.py`** — new module; `assign_racks(servers, rack_size)` tags
  each server with `rack_id = index // rack_size` in place. No other component
  (`Coordinator`, `RepairShop`, `PoolManager`) needs to know about racks.
- **`Params.enable_topology`** (default `False`) and **`Params.rack_size`** (default
  `8`) — when `enable_topology` is `True`, `Simulator.run()` calls `assign_racks` on
  the full server list (after the bad-server shuffle, so rack membership isn't
  correlated with reliability). `rack_size` is validated `> 0`.
- **`PackedByRackFirst`** — new `HostSelectionPolicy` that groups available servers
  by `rack_id` and fills the job from the largest rack(s) first, minimizing the
  number of racks a job spans (network-locality heuristic). Servers with
  `rack_id is None` are grouped into a single implicit rack, so the policy is safe
  to use even with `enable_topology=False` (it just degrades to one rack).

Both new params default to values that leave existing simulations byte-for-byte
unaffected (`enable_topology=False` means every server's `rack_id` stays `None` and
no behavior changes).

#### New test module: `tests/test_topology.py` (13 tests)

Covers `assign_racks` (contiguous blocks, partial last rack), `rack_size`
validation, `PackedByRackFirst` unit behavior (packing, spanning multiple racks,
undersized pools, untagged/topology-disabled servers), and end-to-end `Simulator`
integration with `enable_topology` on and off.

Total test suite: **97 tests**, all passing.

---

## [Unreleased] — 2026-04-21

### Code Quality

#### Consistency pass: type annotations, docstrings, and line length

**Affected files:** `airesim/server.py`, `airesim/repairs.py`, `airesim/stats.py`,
`airesim/scheduling_policies.py`, `airesim/policies.py`, `airesim/sweep.py`,
`airesim/simulator.py`, `airesim/run.py`, `airesim/plotting.py`

Applied fixes to conform to the CONTRIBUTING.md guidelines (PEP 8, ≤100-char lines,
type annotations on all public functions, docstrings on all public items):

- Added docstrings to `ServerState` enum, `RepairResult` dataclass, and
  `StatsCollector.avg_run_duration` / `training_time_hours` properties.
- Added full type annotations (parameters + return types) to all concrete
  `select()` overrides in `scheduling_policies.py` and to the `should_escalate()`
  and `should_remove()` overrides in `policies.py`.
- Added `file: io.TextIOBase | None` type annotation to `SweepResult.summary()`.
- Broke 8 lines that exceeded 100 characters across `simulator.py`, `run.py`,
  `plotting.py`, `stats.py`, and `policies.py`.

#### Linter: ruff added for automatic style enforcement

**Affected files:** `pyproject.toml`, `.github/workflows/test.yml`

`ruff` (rules E, W, F, I — PEP 8 errors/warnings, unused imports, import
sorting) is now configured in `pyproject.toml` and runs as a CI step before
the test suite on every push and pull request.

Applied all violations ruff found in the existing codebase:
- Removed unused imports (`copy`, `field` in `params.py`; `numpy` in
  `plotting.py`; `pytest`, `DefaultHostSelection`, `FewestFailuresFirst`,
  `NeverRemove`, `ServerState` in test files).
- Sorted import blocks in all source and test modules (`I001`).
- Removed unused local assignments (`moved` in `simulator.py`; `rng` in
  `test_airesim.py`).
- Replaced `== True` boolean comparison with a bare truth check in
  `test_airesim.py` (`E712`).

`ruff` is added to the `[project.optional-dependencies] dev` group so
`pip install -e ".[dev]"` installs it automatically.

---

## [Unreleased] — 2026-03-30

### Bug Fixes

#### Bug: Floating-server deadlock at high `diagnosis_uncertainty`

**Affected file:** `airesim/simulator.py` (misdiagnosis branch)
**Commit:** `f437f10`

**Symptom:** When `diagnosis_uncertainty` was set to 0.4 or higher, the
simulation would silently exit with `total_training_time = 0.0` rather than
completing the job. The cluster never reported as depleted; SimPy simply ran
out of events.

**Root cause:** During a misdiagnosis event the actual failed server is removed
from `working_pool` (`pool_mgr.remove_from_working`) so that the innocent
server can be sent to the repair pipeline in its place. The code then rebound
the local variable `failed_server` to point at the innocent server, but
**never returned the actual bad server to any pool**. The bad server was
therefore stranded — its state was `IDLE` yet it appeared in neither
`working_pool` nor `spare_pool`. As misdiagnoses accumulated, the working pool
drained below the minimum needed to sustain the job. The stall loop waited for
a repair-completion event that would never fire (all repaired servers were
innocent), SimPy exhausted its event queue, and the environment exited without
the job ever completing.

**Fix:** Immediately before rebinding `failed_server = misdiagnosed`, the
actual bad server is now explicitly returned to the working pool and the repair
shop is notified that a server is available:

```python
failed_server.state = ServerState.IDLE
pool_mgr.return_to_working(failed_server)
repair_shop.notify_server_available()
failed_server = misdiagnosed   # now send the innocent server to repair
```

`notify_server_available()` is a thin public wrapper around the existing
`_signal_repaired()` private method on `RepairShop`, added in `airesim/repairs.py`
to expose the signal without coupling `simulator.py` to repair internals.

---

#### Bug: Active-server duplication after misdiagnosis

**Affected file:** `airesim/simulator.py` (misdiagnosis branch)
**Commit:** `abf8775`

**Symptom:** With `diagnosis_uncertainty = 1.0` and a small `warm_standbys`
count (e.g., 1), the simulator would intermittently record more active servers
than exist, inflating failure counts and corrupting statistics. In extreme cases
the job would complete with apparently impossible counts.

**Root cause:** An early version of the floating-server fix called
`repair_shop.on_server_returned(failed_server)` for the escaped bad server,
mirroring the code path used for legitimately missed diagnoses. However, the
two cases are not symmetric:

- In the **missed-diagnosis** branch the failed server is *swapped out* of
  `active_servers` before the auto-recovery path runs; calling
  `on_server_returned` adds it to `warm_standbys`, and the subsequent
  `swap_in_standby` call correctly moves a standby into `active_servers`.
- In the **misdiagnosis** branch the escaped bad server is **never swapped out**
  — it remains in `active_servers`. Calling `on_server_returned` added it to
  `warm_standbys` as well, so it now appeared in both `active_servers` and
  `warm_standbys`. The next `swap_in_standby` call popped it from standbys and
  appended it to `active_servers` a second time, creating a duplicate entry.
  Each subsequent failure sampling drew against this inflated active set.

**Fix:** Do **not** call `on_server_returned` in the misdiagnosis branch. The
bad server is returned directly to `working_pool` (see the floating-server fix
above) without going through the standby machinery, because it is still present
in `active_servers` and must stay there.

---

### New Features

#### Parameters: `diagnosis_probability` and `diagnosis_uncertainty`

**Affected files:** `airesim/params.py`, `airesim/simulator.py`
**Commit:** `69d8efe`

Two new parameters model imperfect failure diagnosis:

- **`diagnosis_probability`** ∈ [0, 1] — probability that a failure triggers
  any repair attempt. At 0, every failure auto-recovers without entering the
  repair pipeline; the job still incurs the checkpoint recovery overhead.
- **`diagnosis_uncertainty`** ∈ [0, 1] — probability that the wrong server is
  blamed given that a failure was diagnosed. At 1, every repair is dispatched
  to a randomly chosen innocent server while the actual bad server escapes back
  to the working pool.

Both parameters default to their "ideal" values (`1.0` and `0.0` respectively)
so existing simulations are unaffected.

#### `RepairShop.notify_server_available()`

**Affected file:** `airesim/repairs.py`
**Commit:** `f437f10`

A new public method that fires the internal repair-available signal. This
allows `simulator.py` to wake the stall loop when a server is returned to the
pool outside the normal repair pipeline (i.e., after a misdiagnosis), without
exposing or duplicating repair internals.

---

### Improvements

#### Scheduling policies extracted to `scheduling_policies.py`

**Affected files:** `airesim/scheduling_policies.py` (new),
`airesim/policies.py` (re-exports for backward compatibility)
**Commit:** `c546fd6`

`HostSelectionPolicy`, `DefaultHostSelection`, `FewestFailuresFirst`, and
`HighestScoreFirst` were moved from `policies.py` to a dedicated
`scheduling_policies.py` module. `policies.py` re-exports all four names so
existing imports continue to work unchanged.

#### Race-condition fixes (warm-standby callback, misdiagnosis double-submit, missed-signal event)

**Affected files:** `airesim/simulator.py`, `airesim/scheduler.py`
**Commit:** `8776025`

Three race conditions in the original discrete-event loop were fixed:

1. **Warm-standby callback race** — a repair completion could fire while the
   main loop was still running, causing the standby to be registered before the
   job had advanced its clock.
2. **Misdiagnosis double-submit** — a server in the repair pipeline could
   receive a second repair request before the first completed, corrupting its
   state.
3. **Missed-signal event** — the stall-wait `Event` was re-used across loop
   iterations; if a repair signal arrived while the loop was processing (not
   yielded), the event was already triggered and the next `yield` returned
   immediately without checking the pool condition first. Fixed by owning the
   event in the main loop and replacing it after each wake.

---

### Testing

#### New test module: `tests/test_diagnosis_probability.py` (18 tests)

Covers `diagnosis_probability` and `diagnosis_uncertainty` parameter
validation and simulation behaviour, including regression tests for both bugs
described above:

- Parameter boundary validation (0.0, 1.0, out-of-range)
- Zero-probability: no repairs, no retirements, job completes
- Partial probability: fewer repairs than full-diagnosis baseline
- `test_high_uncertainty_completes` — regression for floating-server deadlock;
  asserts `total_training_time > 0` at uncertainty ∈ {0.4, 0.6, 0.8, 1.0}
- `test_escaped_server_not_duplicated_in_active_servers` — regression for
  duplication bug; uses small pool (job_size=4, warm_standbys=1) to maximise
  the probability of hitting the empty-standby-slot condition

#### New test modules

| Module | Cases | What it covers |
|--------|-------|----------------|
| `tests/test_edge_cases.py` | 5 | Race-condition regressions |
| `tests/test_scored_removal.py` | 24 | `ScoredRemoval` score arithmetic, thresholds, snapshot, integration |
| `tests/test_scheduling_policies.py` | 9 | `HighestScoreFirst` ordering, untracked servers, reset |
| `tests/test_diagnosis_probability.py` | 18 | Diagnosis parameter validation and simulation behaviour |

Total test suite: **79 tests**, all passing.

---

## Prior history

See `git log` for commit-level history prior to 2026-03-29.
