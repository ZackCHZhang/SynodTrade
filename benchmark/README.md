# Paper-trading benchmark

**English** | [简体中文](README.zh-CN.md)

> [!IMPORTANT]
> These are **paper-trading** results from IBKR paper accounts, not real money. Fills are real paper fills, but paper trading ignores market impact and can fill orders a live account would not. Past results say nothing about future ones. Not investment advice.

<sub>Updated 2026-12-06 · data through 2026-12-04</sub>

<p align="center"><img src="equity.svg" alt="Cumulative paper-trading return of each pipeline against its benchmark" width="880"></p>

## Summary

| Pipeline | Model | Since | Return | Benchmark | Excess | Max drawdown | Sharpe | LLM cost |
|:--|:--|--:|--:|--:|--:|--:|--:|--:|
| **arena_claude** | claude-haiku-5.5 | 2026-10-16 | -5.68% | SPY -4.72% | -0.95% | -6.81% | -3.75 | $3.83 |
| **arena_deepseek** | deepseek-v4.1-flash | 2026-10-16 | -3.55% | SPY -4.72% | +1.17% | -6.92% | -2.13 | $6.68 |
| **arena_glm** | glm-5.3-flashx | 2026-10-16 | -1.69% | SPY -4.72% | +3.03% | -6.45% | -0.93 | $20.11 |
| **arena_gpt** | gpt-6-luna | 2026-10-16 | -3.39% | SPY -4.72% | +1.33% | -4.15% | -3.00 | — |
| **arena_qwen** | qwen3.8-omni-flash | 2026-10-16 | -4.67% | SPY -4.72% | +0.06% | -5.07% | -3.89 | $8.04 |
| **arena_solo_claude** | claude-haiku-5.5 | 2026-10-16 | -2.09% | SPY -4.72% | +2.63% | -7.00% | -0.97 | $1.17 |
| **arena_solo_deepseek** | deepseek-v4.1-flash | 2026-10-16 | -2.47% | SPY -4.72% | +2.25% | -5.09% | -1.53 | $1.72 |
| **arena_solo_glm** | glm-5.3-flashx | 2026-10-16 | -2.09% | SPY -4.72% | +2.64% | -6.72% | -1.00 | $6.17 |
| **arena_solo_gpt** | gpt-6-luna | 2026-10-16 | -0.35% | SPY -4.72% | +4.37% | -3.62% | -0.33 | — |
| **arena_solo_qwen** | qwen3.8-omni-flash | 2026-10-16 | +0.21% | SPY -4.72% | +4.93% | -1.74% | 0.36 | $1.45 |
| **demo_all_modules** | deepseek-chat | 2026-10-07 | -7.49% | SPY -6.44% | -1.05% | -10.08% | -4.33 | — |

## Pipelines

### arena_claude

| | |
|:--|--:|
| Models | `anthropic/claude-haiku-5.5` |
| Mode | paper |
| Sessions | 34 |
| Starting capital | 100,000.00 |
| First paper/live run | 2026-10-19 15:10 UTC |
| Net asset value | 94,324.59 (-5.68%) |
| Fills (buys / sells) | 27 (10 / 17) |
| Sells at a profit | 0.00% |
| Realised P&L | -5,846.10 |
| Commissions | 27.50 |
| Open positions | 2 |
| Invested | 13.66% |
| Volatility (annualised) | 11.36% |
| CAGR | — |
| Benchmark max drawdown | -10.77% |
| LLM calls | 4077 |
| LLM tokens (in / out / cache read) | 22.51M / 3.16M / 0 |
| LLM cost (total / last 7 days) | $3.83 / $0.45 |

### arena_deepseek

| | |
|:--|--:|
| Models | `deepseek/deepseek-v4.1-flash` |
| Mode | paper |
| Sessions | 34 |
| Starting capital | 100,000.00 |
| First paper/live run | 2026-10-19 13:50 UTC |
| Net asset value | 96,445.11 (-3.55%) |
| Fills (buys / sells) | 78 (40 / 38) |
| Sells at a profit | 10.53% |
| Realised P&L | -4,854.51 |
| Commissions | 79.50 |
| Open positions | 8 |
| Invested | 87.98% |
| Volatility (annualised) | 12.26% |
| CAGR | — |
| Benchmark max drawdown | -10.77% |
| LLM calls | 5576 |
| LLM tokens (in / out / cache read) | 22.48M / 5.65M / 548.2k |
| LLM cost (total / last 7 days) | $6.68 / $0.97 |

### arena_glm

| | |
|:--|--:|
| Models | `z-ai/glm-5.3-flashx` |
| Mode | paper |
| Sessions | 34 |
| Starting capital | 100,000.00 |
| First paper/live run | 2026-10-19 14:30 UTC |
| Net asset value | 98,305.65 (-1.69%) |
| Fills (buys / sells) | 74 (37 / 37) |
| Sells at a profit | 0.00% |
| Realised P&L | -5,764.37 |
| Commissions | 75.82 |
| Open positions | 8 |
| Invested | 87.01% |
| Volatility (annualised) | 12.77% |
| CAGR | — |
| Benchmark max drawdown | -10.77% |
| LLM calls | 5815 |
| LLM tokens (in / out / cache read) | 23.98M / 9.54M / 2.45M |
| LLM cost (total / last 7 days) | $20.11 / $3.50 |

### arena_gpt

| | |
|:--|--:|
| Models | `openai/gpt-6-luna` |
| Mode | paper |
| Sessions | 34 |
| Starting capital | 100,000.00 |
| First paper/live run | 2026-10-19 14:50 UTC |
| Net asset value | 96,608.87 (-3.39%) |
| Fills (buys / sells) | 27 (8 / 19) |
| Sells at a profit | 10.53% |
| Realised P&L | -3,438.49 |
| Commissions | 27.12 |
| Open positions | 1 |
| Invested | 11.06% |
| Volatility (annualised) | 8.40% |
| CAGR | — |
| Benchmark max drawdown | -10.77% |
| LLM calls | 4400 |
| LLM tokens (in / out / cache read) | 16.36M / 1.88M / 17.2k |
| LLM cost (total / last 7 days) | — / $0.35 |

### arena_qwen

| | |
|:--|--:|
| Models | `qwen/qwen3.8-omni-flash` |
| Mode | paper |
| Sessions | 34 |
| Starting capital | 100,000.00 |
| First paper/live run | 2026-10-19 14:10 UTC |
| Net asset value | 95,334.55 (-4.67%) |
| Fills (buys / sells) | 41 (15 / 26) |
| Sells at a profit | 7.69% |
| Realised P&L | -4,792.36 |
| Commissions | 42.83 |
| Open positions | 5 |
| Invested | 53.20% |
| Volatility (annualised) | 8.99% |
| CAGR | — |
| Benchmark max drawdown | -10.77% |
| LLM calls | 4846 |
| LLM tokens (in / out / cache read) | 22.06M / 10.22M / 553.7k |
| LLM cost (total / last 7 days) | $8.04 / $1.04 |

### arena_solo_claude

| | |
|:--|--:|
| Models | `anthropic/claude-haiku-5.5` |
| Mode | paper |
| Sessions | 34 |
| Starting capital | 100,000.00 |
| First paper/live run | 2026-10-19 15:20 UTC |
| Net asset value | 97,905.58 (-2.09%) |
| Fills (buys / sells) | 46 (31 / 15) |
| Sells at a profit | 0.00% |
| Realised P&L | -4,156.54 |
| Commissions | 45.75 |
| Open positions | 8 |
| Invested | 88.22% |
| Volatility (annualised) | 14.99% |
| CAGR | — |
| Benchmark max drawdown | -10.77% |
| LLM calls | 1516 |
| LLM tokens (in / out / cache read) | 6.31M / 1.07M / 0 |
| LLM cost (total / last 7 days) | $1.17 / $0.19 |

### arena_solo_deepseek

| | |
|:--|--:|
| Models | `deepseek/deepseek-v4.1-flash` |
| Mode | paper |
| Sessions | 34 |
| Starting capital | 100,000.00 |
| First paper/live run | 2026-10-19 14:00 UTC |
| Net asset value | 97,525.89 (-2.47%) |
| Fills (buys / sells) | 48 (28 / 20) |
| Sells at a profit | 15.00% |
| Realised P&L | -4,110.49 |
| Commissions | 47.17 |
| Open positions | 8 |
| Invested | 88.90% |
| Volatility (annualised) | 11.68% |
| CAGR | — |
| Benchmark max drawdown | -10.77% |
| LLM calls | 1598 |
| LLM tokens (in / out / cache read) | 4.92M / 1.68M / 160.3k |
| LLM cost (total / last 7 days) | $1.72 / $0.31 |

### arena_solo_glm

| | |
|:--|--:|
| Models | `z-ai/glm-5.3-flashx` |
| Mode | paper |
| Sessions | 34 |
| Starting capital | 100,000.00 |
| First paper/live run | 2026-10-19 14:40 UTC |
| Net asset value | 97,914.94 (-2.09%) |
| Fills (buys / sells) | 59 (37 / 22) |
| Sells at a profit | 0.00% |
| Realised P&L | -4,338.98 |
| Commissions | 55.59 |
| Open positions | 11 |
| Invested | 90.10% |
| Volatility (annualised) | 14.58% |
| CAGR | — |
| Benchmark max drawdown | -10.77% |
| LLM calls | 2133 |
| LLM tokens (in / out / cache read) | 6.66M / 3.13M / 741.8k |
| LLM cost (total / last 7 days) | $6.17 / $0.95 |

### arena_solo_gpt

| | |
|:--|--:|
| Models | `openai/gpt-6-luna` |
| Mode | paper |
| Sessions | 34 |
| Starting capital | 100,000.00 |
| First paper/live run | 2026-10-19 15:00 UTC |
| Net asset value | 99,649.63 (-0.35%) |
| Fills (buys / sells) | 22 (11 / 11) |
| Sells at a profit | 0.00% |
| Realised P&L | -923.33 |
| Commissions | 22.29 |
| Open positions | 8 |
| Invested | 77.65% |
| Volatility (annualised) | 7.05% |
| CAGR | — |
| Benchmark max drawdown | -10.77% |
| LLM calls | 1549 |
| LLM tokens (in / out / cache read) | 4.55M / 613.6k / 0 |
| LLM cost (total / last 7 days) | — / $0.11 |

### arena_solo_qwen

| | |
|:--|--:|
| Models | `qwen/qwen3.8-omni-flash` |
| Mode | paper |
| Sessions | 34 |
| Starting capital | 100,000.00 |
| First paper/live run | 2026-10-19 14:20 UTC |
| Net asset value | 100,207.30 (+0.21%) |
| Fills (buys / sells) | 14 (7 / 7) |
| Sells at a profit | 14.29% |
| Realised P&L | -313.06 |
| Commissions | 14.54 |
| Open positions | 6 |
| Invested | 48.34% |
| Volatility (annualised) | 4.51% |
| CAGR | — |
| Benchmark max drawdown | -10.77% |
| LLM calls | 1105 |
| LLM tokens (in / out / cache read) | 3.93M / 1.85M / 44.8k |
| LLM cost (total / last 7 days) | $1.45 / $0.30 |

### demo_all_modules

| | |
|:--|--:|
| Models | `deepseek-chat` |
| Mode | paper |
| Sessions | 41 |
| Starting capital | 10,000.00 |
| First paper/live run | 2026-10-08 13:40 UTC |
| Net asset value | 9,251.18 (-7.49%) |
| Fills (buys / sells) | 54 (24 / 30) |
| Sells at a profit | 0.00% |
| Realised P&L | -899.07 |
| Commissions | 50.55 |
| Open positions | 5 |
| Invested | 64.15% |
| Volatility (annualised) | 10.90% |
| CAGR | — |
| Benchmark max drawdown | -11.40% |
| LLM calls | 8232 |
| LLM tokens (in / out / cache read) | 31.95M / 2.55M / 2.03M |
| LLM cost (total / last 7 days) | — / — |

## Methodology

- Each pipeline trades a virtual sub-account that starts at its `budget.max_capital` on the day of its first paper or live run; the base day (0%) is the last session before it.
- Every session, the pipeline's fills up to that day are booked with the same arithmetic as the trading ledger (commissions included) and open positions are valued at that day's close (the last known close when a symbol has no bar).
- The benchmark is the pipeline's `benchmark` symbol (SPY by default), indexed to the same base day. Excess = return − benchmark return.
- Sharpe and volatility are annualised from daily returns (252 sessions, risk-free rate 0) and need at least 20 sessions; CAGR needs at least 60. A dash means not enough data.
- LLM cost is the pipeline's recorded token usage (every attempt, including retries) priced at the list prices in `configs/llm_providers.yaml`; a dash means a model has no price. It is an estimate: providers may bill differently (routing, discounts, time of day).
- Dry-run and offline runs are never included.

## Reproduce

Generated from the trading database with the command below. The daily series of every pipeline is in [`data.json`](data.json).

```bash
poetry run synodtrade benchmark
```
