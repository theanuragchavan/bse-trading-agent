# BSE Algorithmic Trading Agent — COMP4105

Implementation and experimental evaluation of the Adaptive Aggressive (AA) trading algorithm in the Bristol Stock Exchange (BSE) continuous double auction simulator, benchmarked against six other trader types under two market conditions.

---

## What This Is

The BSE is an open-source Python simulator of a continuous double auction market, developed by Dave Cliff (University of Bristol). This project implements the **AA (Adaptive Aggressive)** trader — a sophisticated algorithmic strategy originally described by Perukrishnen, Cliff, and Jennings (2008) in the *Artificial Intelligence Journal* — and runs controlled experiments to measure how it and competing trader types perform as market noise increases.

---

## The AA Algorithm

AA does not simply bid at its private limit price. Instead, it:

1. **Tracks market equilibrium** via an exponential moving average (EMA) of recent transaction prices
2. **Measures market volatility** using Smith's Alpha — the normalised root mean squared deviation of the last N trades from the EMA
3. **Adapts its bid/ask curvature** (`theta`) based on observed alpha: in calm markets, theta pushes the target price aggressively toward equilibrium; in volatile markets, theta relaxes, reducing risk
4. **Updates aggressiveness** (`aggressiveness_buy` / `aggressiveness_sell`) after every deal or quote improvement using a feedback rule
5. **Computes target prices** via closed-form equations (with Newton-Raphson for the intra-marginal case)

Key tunable parameters: `spin_up_time`, `eta`, `theta_max`, `theta_min`, `lambda_a`, `lambda_r`, `beta_1`, `beta_2`, `gamma`, `nLastTrades`.

---

## Experiment Setup

Two market conditions, 10 sessions each (20 sessions total):

| Condition | Base Price | Noise Amplitude | Sine Amplitude | Duration |
|---|---|---|---|---|
| Baseline Market | 150 | ±5 | 10 | 600 s |
| High Noise Market | 150 | ±25 | 10 | 600 s |

Each session: 35 buyers + 35 sellers, 5 agents per type × 7 types.

**Trader types benchmarked:**

| Type | Description |
|---|---|
| `GVWY` | Giveaway — trades immediately at limit price |
| `ZIC` | Zero Intelligence Constrained — random bids within limit |
| `ZIP` | Zero Intelligence Plus — learns margin via gradient descent |
| `SNPR` | Sniper — waits and strikes near deadline |
| `INSIDER` | Has informed equilibrium estimate (eq=150, margin=5) |
| `PT1` | Custom trader (aggressive variant) |
| `PT2` | Custom trader (conservative variant) |

Sessions used Poisson-drip order arrival (`timemode: drip-poisson`, `interval: 30 s`) with a dynamic fundamental price generator (sine wave + linear trend + noise).

---

## Key Results

### Mean Final Profit by Trader Type (averaged over both conditions, 10 sessions each)

| Trader | Mean Final Profit | Sharpe Ratio |
|---|---|---|
| **PT2** | **+336.57** | 4.26 |
| ZIP | +146.12 | 5.09 |
| GVWY | +121.23 | 4.51 |
| ZIC | +116.87 | 3.48 |
| INSIDER | +58.34 | 3.43 |
| SNPR | +33.90 | 3.67 |
| PT1 | **−415.95** | −7.87 |

### Condition Breakdown (mean final profit)

| Trader | Baseline | High Noise |
|---|---|---|
| PT2 | 343.25 | 329.89 |
| ZIP | 121.70 | 170.53 |
| ZIC | 86.74 | 146.99 |
| GVWY | 97.26 | 145.21 |
| INSIDER | 43.67 | 73.01 |
| SNPR | 26.88 | 40.92 |
| PT1 | −442.44 | −389.46 |

### Market Volatility

Price standard deviation rose from ~5.4–6.1 (Baseline) to ~6.8–9.2 (High Noise), confirming the experimental manipulation had the intended effect.

### Key Findings

- **PT2 dominated** both conditions with highest profit and positive Sharpe, suggesting its conservative strategy suits this supply/demand schedule well
- **ZIP improved significantly under high noise** (+40% profit: 121.70 → 170.53), consistent with its adaptive margin-learning mechanism exploiting wider bid-ask spreads
- **INSIDER underperformed** relative to its information advantage — the high-noise spread overwhelmed its point equilibrium estimate
- **PT1 lost consistently** in both conditions; its aggressiveness parameters were not tuned for this market configuration
- **ZIC and GVWY** benefited from high noise almost as much as ZIP, suggesting that simpler strategies can prosper when spreads widen

---

## Repository Structure

```
BSE.py                          — Bristol Stock Exchange simulator (Cliff, 2012)
Trader_AA.py                    — AA trader implementation (Booth, 2012; amended)
snashall2019.py                 — Sniper/PT trader implementations
Final_Experiments.ipynb         — Experiment runner, data collection, analysis, plots
csv/
  MASTER_all_conditions_avg_profits_by_type.csv
  MASTER_all_conditions_prices.csv
  MASTER_final_avg_profits_normalized.csv
  MASTER_overall_summary_by_type.csv
  MASTER_profit_correlation_matrix.csv
  MASTER_profit_matrix_mean.csv
  MASTER_session_winners.csv
  MASTER_sharpe_ratios.csv
  MASTER_volatility.csv
  MERGED_MASTER_multi_sheet.xlsx
plots/                          — PNG figures (price traces, boxplots, bar charts, summary)
offset-*.csv                    — Real market price feeds (IBM, Copper, BTC) for supply/demand offsets
COMP_4105_REPORT_*.pdf          — Written report
BSEguide1.2e.pdf                — BSE user guide (Cliff)
```

---

## How to Run

```bash
pip install pandas matplotlib seaborn numpy
jupyter notebook Final_Experiments.ipynb
```

> **Note:** `Final_Experiments.ipynb` has one hardcoded output path on cell 1 (`os.path.abspath(RESULTS_DIR)`). Results are written to `Project_Experiments_Result/csv/` and `Project_Experiments_Result/plots/` relative to the notebook's working directory.

---

## Attribution

- BSE simulator: Dave Cliff, University of Bristol (2012, open source)
- AA algorithm: Ash Booth (2012), based on Perukrishnen, Cliff & Jennings, *Artificial Intelligence Journal* 172(14), 2008
- Experiment design, `Final_Experiments.ipynb`, analysis: Anurag Chavan, COMP4105 coursework, University of Nottingham (2025)
