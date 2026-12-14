# AIReSim — AI Cluster Reliability Simulator

A discrete-event simulator for modeling reliability, failure recovery, scheduling,
and repair processes in large-scale AI training clusters.

Built on [SimPy](https://simpy.readthedocs.io/), AIReSim lets you explore how
different knobs — spare capacity, repair pipelines, warm standbys, failure rates,
scheduling policies, and diagnosis quality — affect end-to-end training time and
cluster utilization.

**Arriving from the DSN'26 paper?** See [`docs/FINDINGS.md`](docs/FINDINGS.md) for a
two-page summary of what this repo has found at the paper's Table I defaults and beyond.

## Quick Start

```bash
pip install -e ".[dev]"                              # installs simpy, pyyaml, matplotlib, pytest, ruff
python -m airesim.run examples/paper_table1_sweep.py
```

## Running the Tests

```bash
pytest tests/
```

147 tests across 11 test modules, all passing (2 skipped by default — a slower
full-equivalence check enabled with `AIRESIM_FULL_EQUIVALENCE=1`, and the Weibull golden
case, which age-aware failure sampling deliberately changed).

## Linting

[ruff](https://docs.astral.sh/ruff/) enforces PEP 8, import order, and unused-import rules
(rule sets E, W, F, I) with a 100-character line limit — matching the guidelines in
[`CONTRIBUTING.md`](CONTRIBUTING.md).

```bash
ruff check airesim/ tests/       # check
ruff check airesim/ tests/ --fix  # auto-fix safe issues
```

Both `pytest` and `ruff check` run automatically on every push and pull request via
`.github/workflows/test.yml`.

| Test file | Cases | What it covers |
|-----------|-------|---------------|
| `tests/test_airesim.py` | 23 | Core params, server state machine, coordinator, pool, scheduler, full simulation, sweeps, failure distributions |
| `tests/test_scored_removal.py` | 24 | `ScoredRemoval` score arithmetic, retirement thresholds, snapshot, integration |
| `tests/test_diagnosis_probability.py` | 18 | `diagnosis_probability` and `diagnosis_uncertainty` parameter validation and simulation behaviour; floating-server and duplication bug regressions |
| `tests/test_paper_conformance.py` | 19 | Paper-conformance fixes: stall only below `job_size`, depletion guard, `diagnosis_probability` default 0.8, returning borrowed spares, age-aware Weibull/lognormal sampling, regeneration scale and termination, `OneWaySweep` paper form |
| `tests/test_scheduling_policies.py` | 14 | `DefaultHostSelection` full-pool sampling, `HighestScoreFirst` ordering, untracked servers, reset, integration with `ScoredRemoval` |
| `tests/test_repair_escalation_policy.py` | 14 | `RepairEscalationPolicy` is actually consulted (not recomputed inline); `DefaultRepairEscalation` vs. `EscalateOnDetectedFailure` semantics; auto-repair-outcome contract |
| `tests/test_topology.py` | 13 | Rack assignment (`assign_racks`), `PackedByRackFirst` packing/spanning, `enable_topology` on/off integration |
| `tests/test_prefix_equivalence.py` | 8 | Default escalation policy reproduces the pre-`8896140` simulator bit-for-bit, against golden values in `tests/data/prefix_golden.json` (with later, deliberate behaviour changes neutralised — see `tests/prefix_cases.py`) |
| `tests/test_attributed_failures.py` | 6 | `attributed_failure_count` vs. ground-truth `total_failure_count` under misattribution; `FewestAttributedFailuresFirst` |
| `tests/test_edge_cases.py` | 5 | Race-condition fixes: warm-standby callback, misdiagnosis double-submit, missed-signal event |
| `tests/test_bad_server_repairs.py` | 3 | Repair counters: cures (bad → good) vs. silent failures; only consequential for servers that were actually bad |


## File Structure

```
airesim/                    # source package
├── params.py               # Params dataclass — every simulation knob
├── server.py               # Server entity: state machine, failure history
├── coordinator.py          # Failure engine: samples next failure, drives job clock
├── scheduler.py            # Host selection and warm-standby management
├── repairs.py              # Automated + manual repair pipeline (SimPy processes)
├── pool.py                 # Working pool / spare pool bookkeeping
├── scheduling_policies.py  # HostSelectionPolicy ABC + DefaultHostSelection,
│                           #   FewestFailuresFirst, FewestAttributedFailuresFirst,
│                           #   PackedByRackFirst, HighestScoreFirst
├── policies.py             # RepairEscalationPolicy + ServerRemovalPolicy ABCs;
│                           #   DefaultRepairEscalation, EscalateOnDetectedFailure;
│                           #   NeverRemove, ThresholdRemoval, ScoredRemoval,
│                           #   CompositeRemovalPolicy; re-exports scheduling_policies
├── topology.py             # Optional rack_id assignment (Params.enable_topology)
├── simulator.py            # Top-level DES orchestrator — wires everything together
├── stats.py                # StatsCollector (per-run) and AggregateStats (multi-rep)
├── sweep.py                # OneWaySweep / TwoWaySweep parameter sweep drivers
├── adaptive.py             # AdaptiveRunner — auto-determines sufficient replications
├── plotting.py             # Matplotlib chart helpers (optional dependency)
├── run.py                  # CLI entry point  (python -m airesim.run)
└── __init__.py

tests/                       # 147 tests, 11 modules (per-file breakdown in the table above)
├── test_airesim.py
├── test_scored_removal.py
├── test_diagnosis_probability.py
├── test_scheduling_policies.py
├── test_repair_escalation_policy.py
├── test_topology.py
├── test_prefix_equivalence.py
├── test_attributed_failures.py
├── test_edge_cases.py
├── test_bad_server_repairs.py
├── test_paper_conformance.py
├── prefix_cases.py           # Shared case definitions for the golden-value equivalence check
├── generate_prefix_golden.py # Regenerates tests/data/prefix_golden.json from a given commit
└── data/prefix_golden.json   # Golden values: pre-8896140 simulator output, bit-for-bit

examples/
├── sweep_common.py             # Shared per-replication CSV logging (ReplicationLog, MonitoredSimulator)
├── run_logged.py               # Runs a script from a clean tree with a provenance log (commit, date, command)
├── paper_table1_sweep.py       # Two-way sweeps of Table 1's parameters × working-pool size
├── generate_paper_figures.py   # Approximates Figure 2 (scaled-down cluster by default) + a sensitivity tornado
├── simulation_report_stats.py  # Stats behind docs/SIMULATION_REPORT.md: adaptive replication on config.yaml
├── job_length_sweep.py         # Systematic-vs-random failure counts across job lengths, at paper defaults
├── diagnosis_sweep.py          # diagnosis_probability/diagnosis_uncertainty × scheduling/retirement, payoff regime
├── diagnosis_crossover.py      # Where retirement stops beating failure-aware scheduling as diagnosis degrades
├── diagnosis_realistic_sweep.py   # Does diagnosis_uncertainty matter at Table I defaults? (feeds the report below)
├── diagnosis_realistic_report.py  # Builds docs/DIAGNOSIS_REALISTIC_REPORT.md from that sweep's results.csv
├── scheduling_comparison.py    # 3×3 scheduling × retirement policy comparison, payoff regime
├── 2d_heatmap_sweep.py         # Two-way sweep: failure multiplier × manual repair fail probability
├── scored_vs_threshold.py      # ScoredRemoval vs ThresholdRemoval head-to-head, payoff regime
├── threshold_sensitivity.py    # Seven-parameter ThresholdRemoval crossover analysis
├── retirement_payoff.py        # Regime analysis: where does active retirement pay off?
├── retirement_sweep.py         # Two-way sweep: auto_repair_fail_prob × retirement threshold
├── scored_sweep.py             # ScoredRemoval hyperparameter grid
└── stress_scenario.py          # Tight working pool, high failure rates, small spare pool

docs/
├── FINDINGS.md                 # Two-page summary for readers arriving from the DSN'26 paper
├── ARCHITECTURE.md             # Module-by-module reference and design decisions
├── TUTORIAL.md                 # Step-by-step guide for new users
├── SIMULATION_REPORT.md        # Full results report from config.yaml (with ETR, job-length sweep)
├── DIAGNOSIS_REALISTIC_REPORT.md    # Does diagnosis quality matter at Table I defaults?
├── RETIREMENT_POLICY_REPORT.md      # ScoredRemoval vs ThresholdRemoval, payoff regime
├── SCHEDULING_COMPARISON_REPORT.md  # Scheduling × retirement 3×3 experiment, payoff regime
├── 2D-HEAT_MAP_REPORT.md       # Two-way heatmap sweep results, payoff regime
├── THRESHOLD_SENSITIVITY_REPORT.md  # ThresholdRemoval crossover analysis
├── DIAGNOSIS_SWEEP_REPORT.md   # Diagnosis quality × scheduling/retirement, payoff regime (+ crossover, §6)
├── CAPACITY_STRESS_REPORT.md   # Tight working/spare pools: stalls, spare-pool size, retirement with little headroom
└── POLICY_SYNTHESIS_REPORT.md  # Synthesis of all reports above + deployment recommendations

config.yaml                     # Ready-to-use params file (Table I defaults + adaptive settings)
```

## Parameters

See `airesim/params.py` for the full list. Key inputs:

**Cluster topology**
- `working_pool_size`, `spare_pool_size` — pool sizes
- `job_size`, `warm_standbys` — job footprint and standby reserve

**Failure model**
- `random_failure_rate` — baseline failures per minute per server
- `systematic_failure_fraction`, `systematic_failure_rate_multiplier` — fraction of "bad" servers and their rate multiplier
- Weibull / lognormal failure distributions via `failure_distribution`, `weibull_shape`, `lognormal_sigma`

**Repair pipeline**
- `recovery_time` — checkpoint reload time after any failure
- `auto_repair_time`, `manual_repair_time` — mean repair durations
- `prob_auto_to_manual`, `auto_repair_fail_prob`, `manual_repair_fail_prob` — pipeline probabilities
- Escalation is independent of silent auto-repair failure, per the DSN'26 model: auto repair escalates to manual with probability `prob_auto_to_manual` regardless of whether the (unobservable) auto-repair outcome would have succeeded (see `docs/FINDINGS.md` §4, `CHANGELOG.md`)

**Diagnosis quality** *(both in [0, 1])*
- `diagnosis_probability` — P(failure triggers a repair attempt on any server). At 0, every failure goes undiagnosed: the failed server auto-recovers without entering the repair pipeline.
- `diagnosis_uncertainty` — P(wrong server blamed | failure diagnosed). At 1, every repair is sent to a randomly chosen innocent server while the actual bad server escapes.

**Timing**
- `host_selection_time`, `preemption_wait_time` — overhead costs
- `job_length`, `num_replications`, `seed`

**Adaptive replication** *(all configurable via YAML/JSON)*
- `adaptive_replications` — set to `true` to enable automatic run-count selection (default: `false`)
- `confidence_level` — desired CI confidence, e.g. `0.95` for a 95% confidence interval (default: `0.95`)
- `relative_accuracy` — target half-width as a fraction of the mean, e.g. `0.05` for ±5% (default: `0.05`)
- `num_replications` — minimum number of runs before the convergence check begins (default: `30`)
- `max_replications` — hard cap on total runs; if hit before convergence the report has `converged=False` (default: `1000`)

## Pluggable Policies

All three policy types are injected into `Simulator` at construction time:

### Host-selection policies  (`scheduling_policies.py`)

| Class | Behaviour |
|-------|-----------|
| `DefaultHostSelection` | Uniform random (default) |
| `FewestFailuresFirst` | Prefer servers with the fewest cumulative (ground-truth) failures |
| `FewestAttributedFailuresFirst` | Prefer servers with the fewest failures *blamed* on them by diagnosis |
| `HighestScoreFirst` | Prefer servers with the highest `ScoredRemoval` score |
| `PackedByRackFirst` | Pack the job into as few racks as possible (needs `enable_topology=True`) |

### Server-removal (retirement) policies  (`policies.py`)

| Class | Behaviour |
|-------|-----------|
| `NeverRemove` | Always reintegrate after repair (default) |
| `ThresholdRemoval(max_failures, window_minutes)` | Retire if failures in rolling window ≥ threshold |
| `ScoredRemoval(initial_score, failure_penalty, ...)` | Retire when score falls to or below threshold; score = initial − penalties + credits |
| `CompositeRemovalPolicy(primary, secondary)` | Fan-out hooks to two policies; delegates `should_remove` to primary |

### Repair-escalation policies  (`policies.py`)

| Class | Behaviour |
|-------|-----------|
| `DefaultRepairEscalation(prob_escalate)` | Fixed probability of escalating to manual repair, independent of the (silent) auto-repair outcome (default; the paper's model) |
| `EscalateOnDetectedFailure(prob_escalate)` | Escalate only when auto repair failed — assumes failures are observable (not the paper's model) |

### Custom policy example

```python
from airesim.scheduling_policies import HostSelectionPolicy
from airesim.policies import ScoredRemoval, CompositeRemovalPolicy
from airesim.simulator import Simulator
from airesim.params import Params

# Pair HighestScoreFirst scheduling with ThresholdRemoval retirement
from airesim.scheduling_policies import HighestScoreFirst
from airesim.policies import ThresholdRemoval

scorer = ScoredRemoval(
    initial_score=100.0, failure_penalty=60.0,
    retirement_threshold=float('-inf'),   # scores-only, never retires
)
policy = CompositeRemovalPolicy(
    primary=ThresholdRemoval(max_failures=2, window_minutes=7*24*60),
    secondary=scorer,
)
sim = Simulator(
    params=Params(),
    host_selection_policy=HighestScoreFirst(scorer),
    removal_policy=policy,
)
result = sim.run()
```

## Adaptive Replications

Instead of choosing a fixed number of replications upfront, `AdaptiveRunner`
keeps adding runs until the confidence interval (CI) for mean training time
satisfies a user-specified accuracy criterion:

```
half_width / mean  ≤  relative_accuracy
```

where `half_width = t_{α/2, n−1} × std / sqrt(n)` and `α` is derived from
`confidence_level`.

### Via YAML + CLI

Create a YAML config file:

```yaml
# config.yaml
job_size: 4096
warm_standbys: 16
working_pool_size: 4160
spare_pool_size: 200
seed: 42

# adaptive replication settings
confidence_level: 0.95   # 95% CI
relative_accuracy: 0.05  # stop when half-width ≤ 5% of mean
num_replications: 10     # run at least 10 before checking
max_replications: 500    # never exceed 500 runs
```

Then run:

```bash
python -m airesim.run --params config.yaml --adaptive
```

Example output:

```
AIReSim — Adaptive Replication
  confidence level : 95%
  relative accuracy: ±5.0% of mean
  min replications : 10
  max replications : 500

  rep    1: training_time=312.45 hrs
  rep    2: training_time=298.71 hrs
  ...
  rep   47: training_time=305.18 hrs
          CI: 307.32 ± 15.10 hrs (rel=4.9%, target=5.0%)

AdaptiveRunner [CONVERGED]
  runs              : 47
  mean training time: 307.32 hrs
  95% CI half-width : ±15.10 hrs (4.9% of mean)
  target accuracy   : ±5.0% of mean
```

### Via Python API

```python
from airesim.params import Params
from airesim.adaptive import AdaptiveRunner

params = Params(
    confidence_level=0.95,
    relative_accuracy=0.05,
    num_replications=10,    # minimum runs
    max_replications=500,
)
runner = AdaptiveRunner(params)
report = runner.run(verbose=True)

print(report)
print(f"Converged after {report.num_runs} runs")
print(f"All raw results: {report.raw_results}")
```

`scipy` is used for the t-distribution quantile when available; the runner
falls back to a normal approximation if `scipy` is not installed (accurate
for large sample sizes).

## Running Parameter Sweeps

```python
from airesim.sweep import OneWaySweep
from airesim.params import Params

sweep = OneWaySweep(
    param_name="recovery_time",
    values=[10, 20, 30],
    base_params=Params(),
    num_replications=30,
)
results = sweep.run()
results.summary()
```

## Outputs

Per simulation run (`StatsCollector`):

`total_training_time` is exactly `job_length + total_failures × recovery_time +
host_selection_count × host_selection_time + preemption_count ×
preemption_wait_time` whenever the job never stalls waiting for repairs
(`job_stall_count == 0`; stall time is not in any of these terms). Checkpoints are
assumed frequent enough that no separate lost-work term is charged beyond
`recovery_time`; verified to a residual of ~1e-10 h across 1,200 runs — see
`docs/FINDINGS.md` §1.

- `total_training_time` — wall-clock simulated time to job completion (minutes)
- `total_compute_time`, `total_recovery_time`, `total_host_selection_time`
- `effective_training_ratio` — fraction of wall-clock time spent on useful computation: `total_compute_time / total_training_time`. A value of 1.0 means no overhead; lower values indicate time lost to recovery, host selection, and spare-pool waits.
- `auto_repairs`, `manual_repairs`, `successful_repairs`, `failed_repairs`
- `servers_retired`, `cluster_depleted`
- `job_stall_count`, `host_selection_count`
- `preemption_count`, `spare_return_count`
- `misattributed_repairs`, `nonfaulty_repairs`, `bad_servers_cured`, `bad_server_repair_failures`

`effective_training_ratio` is included in `summary_dict()` and in `AggregateStats.summary_table()` / `effective_training_ratio_summary()`.

## Architecture

See [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) for a module-by-module reference
including design decisions and data-flow diagrams.

Key design decisions at a glance:

| Decision | Rationale |
|---|---|
| **Pluggable policies** | Host-selection, repair-escalation, and server-removal are injected strategy objects — swap in custom logic without touching the core |
| **`scheduling_policies.py` split** | Keeps scheduling and retirement concerns in separate files; `policies.py` re-exports for backward compatibility |
| **Aggregated failure sampling** | Exponential TTFs use the min-of-exponentials shortcut (two RNG calls instead of N SimPy processes) — critical for 4 000+ server simulations |
| **Dataclass params** | All parameters in one `Params` dataclass; `with_overrides()` creates isolated copies for sweep replications |
| **Deterministic seeding** | Every run uses an explicit seed; `seed + rep` gives independent, reproducible replications |
| **Adaptive replication** | `AdaptiveRunner` adds runs one at a time and stops when the Student-t CI for mean training time satisfies `half_width / mean ≤ relative_accuracy` — no need to guess `num_replications` upfront |
| **Effective Training Ratio** | `StatsCollector.effective_training_ratio` = `compute / total` gives an interpretable single-number summary of cluster efficiency; included in `summary_dict()` and `AggregateStats.summary_table()` |
| **Missed-signal-safe event** | The stall-wait event is owned by the main loop (checked before yield, replaced after wake) to avoid a race where repairs fire while the loop is running |
| **Floating-server fix** | Escaped bad servers (misdiagnosis) are explicitly returned to `working_pool`; `on_server_returned` is not called (server is still in `active_servers`) to prevent duplication |

## License

MIT

## Citation

If you use AIReSim in your research, please cite:

```bibtex
@article{airesim2026,
  title={AIReSim: A Discrete Event Simulator for Large-scale AI Cluster Reliability Modeling},
  author={Pattabiraman, Karthik and Patel, Mihir and Lin, Fred},
  journal={arXiv preprint arXiv:2603.07041},
  year={2026}
}
```

## Disclosure

Most of this codebase and documentation was generated with the help of a generative AI agent (Claude code), based on the arXiv paper above. 
