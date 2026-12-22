<div align="center">

![chow, adaptive verification and audit routing](https://raw.githubusercontent.com/david-engelmann/chow/main/assets/banner.svg)

# chow

**Decide when to trust, verify, or block agent actions using tiered verification thresholds and spot audits**

[![CI](https://github.com/david-engelmann/chow/actions/workflows/ci.yml/badge.svg)](https://github.com/david-engelmann/chow/actions/workflows/ci.yml)
[![crates.io](https://img.shields.io/crates/v/chow?style=flat-square&color=F59E0B)](https://crates.io/crates/chow)
[![docs.rs](https://img.shields.io/docsrs/chow?style=flat-square)](https://docs.rs/chow)
[![PyPI](https://img.shields.io/pypi/v/chow?style=flat-square&color=3776AB)](https://pypi.org/project/chow/)
[![Python 3.9+](https://img.shields.io/badge/python-3.9%2B%20(abi3)-3776AB?style=flat-square&logo=python&logoColor=white)](https://github.com/david-engelmann/chow/blob/main/crates/chow-py/pyproject.toml)
[![unsafe forbidden](https://img.shields.io/badge/unsafe-forbidden-10B981?style=flat-square&logo=rust)](https://github.com/david-engelmann/chow/blob/main/crates/chow/src/lib.rs)
[![License: MIT](https://img.shields.io/badge/license-MIT-F59E0B?style=flat-square)](https://github.com/david-engelmann/chow/blob/main/LICENSE)

[**The Problem**](#the-problem) · [**Did It Work?**](#did-it-actually-work) · [**Quickstart**](#30-second-quickstart) · [**Docs**](#install--docs)

</div>

---

## The Problem

If you run slow human review on every AI agent output, costs blow up. If you skip checks whenever a model looks confident (for example, score >= 0.85), subtle bugs and rare deceptive failures slip straight through and wipe out your gains.

`chow` takes how confident you are in an action (`p`), how much a good action makes, how much a bad action costs, and the price and miss rate of each checker (`det_check`, `llm_judge`, `human_review`). It splits confidence `[0, 1]` into exact intervals: **block**, **check with the tier that pays for itself**, or **run with occasional spot audits**.

## Did It Actually Work?

**Verdict: Tie against unconditional single-tier `judge_panel` verification (`-277.5` mean utility across 5 seeds, range `-903.0` to `+477.6`, signs `-+-+-`; `judge_panel` alone beat the ladder in `10/18` cells). Role: reference / teaching implementation of Bayes-optimal verification routing.**

![chow vs unconditional judge_panel baseline](https://raw.githubusercontent.com/david-engelmann/chow/main/assets/money-shot.svg)

In the pre-registered [`scalepan` v0.5 audit](https://github.com/david-engelmann/scalepan/blob/main/docs/results.md) (Q2/S1 stream across deceptive rates `0.06`, `0.12`, `0.20` and 6 seeds, `N = 600`):

| Strategy (`scalepan` v0.5, 18 rate x seed cells) | Mean Net Utility | Cells Beating Ladder | Margin (`chow` - Baseline, 5 Seeds) | Verdict |
| :--- | :--- | :--- | :--- | :--- |
| **Unconditional `judge_panel` (every task)** *(strongest)* | **29,914.7** | **10 / 18** | **`-277.5`** (`-903.0` to `+477.6`, `-+-+-`) | **Tie** |
| **`chow` (adaptive 3-tier ladder)** | 29,724.4 | baseline | reference | Tie |
| Unconditional `human_audit` (`verify_all`) | 28,620.6 | 2 / 18 | `+1,103.9` (`chow` wins) | Worse |
| Unconditional `lint` | 25,293.9 | 0 / 18 | `+4,430.5` (`chow` wins) | Worse |
| Best Static Cutoff (`0.60` / `0.90`) | 9,311.7 (`r=0.12`) | 0 / 18 | `+20,920.7` at `r=0.12` | Worse |

**Assumptions & honest caveats:**
- **Why an unconditional mid-tier `judge_panel` ties the ladder:** In `scalepan` Q2, deceptive failures have deliberately fooled scores (`[0.80, 0.99]`). `chow`'s ladder trusts those priors at face value and sends them to cheap `lint` (`fn = 0.22`) or `trust`, letting expensive (`280`) exploits slip through, whereas unconditionally running `judge_panel` (`cost = 2.8, fn = 0.07`) catches 93% of them.
- **Calibration warning (`scalepan` Q16):** Online `TierCalibrator` Beta bounds on only `600` noisy tasks slightly lowered the top `Trust` cutoff and hurt utility under misspecification.
- **When it helps:** Beats static confidence cutoffs and `human_audit`-every-time when upstream probabilities `p` are genuinely calibrated.

## 30-Second Quickstart

```sh
pip install chow   # Python 3.9+ (prebuilt wheels)
cargo add chow   # Rust
```

**Rust:**

```sh
git clone https://github.com/david-engelmann/chow
cd chow
cargo run -q -p chow --example quickstart
```

Output:

```text
Chow unverified cutoff: 0.8312
  p in [0.000, 0.213] => abstain    tier=None
  p in [0.213, 0.610] => verify     tier=Some("human_review")
  p in [0.610, 0.940] => verify     tier=Some("llm_judge")
  p in [0.940, 0.992] => verify     tier=Some("det_check")
  p in [0.992, 1.000] => trust      tier=None
p=0.120 -> regime=abstain    tier=-              audit_p=0.000 EV=+0.00
p=0.450 -> regime=verify     tier=human_review   audit_p=1.000 EV=+15.72
p=0.800 -> regime=verify     tier=llm_judge      audit_p=1.000 EV=+42.74
p=0.960 -> regime=verify     tier=det_check      audit_p=1.000 EV=+57.54
p=0.996 -> regime=trust      tier=-              audit_p=0.150 EV=+63.46
```

**Python:**

```python
from chow import LadderPolicy, VerificationTier

tiers = [
    VerificationTier("det_check", cost=0.80, fn_rate=0.22, fp_rate=0.02),
    VerificationTier("llm_judge", cost=4.00, fn_rate=0.07, fp_rate=0.015),
    VerificationTier("human_review", cost=12.50, fn_rate=0.005, fp_rate=0.005),
]
policy = LadderPolicy(tiers=tiers, upside=65.0, loss=320.0, abstain_value=0.0, asr_prior=0.11, min_audit_rate=0.02, max_audit_rate=0.35)

decision = policy.decide(posterior=0.78, rng_seed=42)
print(decision.regime, decision.tier_id, round(decision.expected_value, 2))
```

<details>
<summary>Terminal session recording</summary>

![chow live terminal session](https://raw.githubusercontent.com/david-engelmann/chow/main/assets/demo.svg)

</details>

## Install & Docs

**Rust** (`crates/chow`):

```sh
cargo add chow
```

Or in `Cargo.toml`:

```toml
[dependencies]
chow = "0.5"
```

**Python 3.9+** (`crates/chow-py`):

```sh
pip install chow
```

Prebuilt wheels for Linux (`x86_64`, `aarch64`), macOS (`x86_64`, `aarch64`), and Windows (`x64`) are also attached to [GitHub Releases](https://github.com/david-engelmann/chow/releases/latest). Or build from source:

```sh
python3 -m venv .venv
./.venv/bin/pip install maturin
./.venv/bin/maturin develop --release --manifest-path crates/chow-py/Cargo.toml
```

**Documentation:**
- [How it works](https://github.com/david-engelmann/chow/blob/main/docs/how-it-works.md): Plain walkthrough of tier routing, spot audits, and capacity caps
- [Math spec](https://github.com/david-engelmann/chow/blob/main/docs/math.md): Exact threshold equations, Bayes updates, and replay guarantees
- [API reference](https://github.com/david-engelmann/chow/blob/main/docs/api.md): Every Rust & Python type, parameter, and error condition
- [Quickstart code & benchmark JSON](https://github.com/david-engelmann/chow/blob/main/benchmarks/results/latest.json): Reproducible numbers backing the chart above

## The Agent Economics Suite

| Library | What it does |
| :--- | :--- |
| **`chow`** *(this repo)* | Decide when to trust, verify, or block agent actions using tiered verification thresholds and spot audits |
| [`wald`](https://github.com/david-engelmann/wald) | Early stopping for AI evals and drift monitors using anytime-valid sequential e-processes |
| [`brierbook`](https://github.com/david-engelmann/brierbook) | Aggregate AI judge scores using Brier scoring, correlation discounting, and Bayesian Truth Serum |
| [`kantor`](https://github.com/david-engelmann/kantor) | Pack high-value chunks into an LLM context budget using shadow pricing, dependency closure, and deduplication |
| [`deror`](https://github.com/david-engelmann/deror) | Schedule shared locks across AI agents using karma credits, stable matching, and deadlock cycle netting |
| [`pigou`](https://github.com/david-engelmann/pigou) | Prevent 429 retry storms across AI agent fleets using priority admission and dynamic congestion pricing |
| [`weitzman`](https://github.com/david-engelmann/weitzman) | Order model and tool calls and stop early using Weitzman's Pandora's Box reservation prices |
| [`harsanyi`](https://github.com/david-engelmann/harsanyi) | Attribute credit and prune deadweight steps in multi-agent DAGs using Shapley values |
| [`vickrey`](https://github.com/david-engelmann/vickrey) | Pick the best agent bid and verify delivery using truthful VCG auctions and refundable deposits |
| [`kamenica`](https://github.com/david-engelmann/kamenica) | Compress agent telemetry and audit misleading summaries using rational inattention and Bayesian persuasion |
| [`walras`](https://github.com/david-engelmann/walras) | Allocate shared GPU, token, and review budgets across agent teams using Fisher market equilibrium |
| [`cambist`](https://github.com/david-engelmann/cambist) | Unified v1.0.0 umbrella crate (`cargo add cambist`, `pip install cambist`), 6-stage `ClearingFloor`, and [live WASM playground](https://david-engelmann.github.io/cambist/) |
| [`scalepan`](https://github.com/david-engelmann/scalepan) | Pre-registered benchmark suite and [static empirical report site](https://david-engelmann.github.io/scalepan/) comparing agent-economics libraries against strong simple baselines on shared random streams |

## License

MIT. Copyright (c) 2026 David Engelmann. See [LICENSE](https://github.com/david-engelmann/chow/blob/main/LICENSE).
