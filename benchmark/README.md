# Paper-trading benchmark

**English** | [简体中文](README.zh-CN.md)

> [!IMPORTANT]
> These are **paper-trading** results from IBKR paper accounts, not real money. Fills are real paper fills, but paper trading ignores market impact and can fill orders a live account would not. Past results say nothing about future ones. Not investment advice.

<sub>Updated 2026-11-30 · data through 2026-11-27</sub>

<p align="center"><img src="equity.svg" alt="Cumulative paper-trading return of each pipeline against its benchmark" width="880"></p>

## Summary

| Pipeline | Model | Since | Return | Benchmark | Excess | Max drawdown | Sharpe | LLM cost |
|:--|:--|--:|--:|--:|--:|--:|--:|--:|
| **arena_claude** | claude-haiku-5.5 | 2026-10-16 | -5.68% | SPY -4.58% | -1.10% | -6.81% | -4.09 | $3.38 |
| **arena_deepseek** | deepseek-v4.1-flash | 2026-10-16 | -3.78% | SPY -4.58% | +0.80% | -6.92% | -2.61 | $5.71 |
| **arena_glm** | glm-5.3-flashx | 2026-10-16 | -2.26% | SPY -4.58% | +2.32% | -6.45% | -1.47 | $16.61 |
| **arena_gpt** | gpt-6-luna | 2026-10-16 | -2.96% | SPY -4.58% | +1.61% | -4.15% | -2.82 | — |
| **arena_qwen** | qwen3.8-omni-flash | 2026-10-16 | -4.70% | SPY -4.58% | -0.13% | -4.99% | -4.30 | $7.00 |
| **arena_solo_claude** | claude-haiku-5.5 | 2026-10-16 | -1.97% | SPY -4.58% | +2.61% | -7.00% | -1.07 | $0.98 |
| **arena_solo_deepseek** | deepseek-v4.1-flash | 2026-10-16 | -2.61% | SPY -4.58% | +1.97% | -5.09% | -1.90 | $1.41 |
| **arena_solo_glm** | glm-5.3-flashx | 2026-10-16 | -1.68% | SPY -4.58% | +2.90% | -6.72% | -0.91 | $5.22 |
| **arena_solo_gpt** | gpt-6-luna | 2026-10-16 | -0.60% | SPY -4.58% | +3.97% | -3.62% | -0.72 | — |
| **arena_solo_qwen** | qwen3.8-omni-flash | 2026-10-16 | -0.09% | SPY -4.58% | +4.49% | -1.33% | -0.22 | $1.15 |
| **demo_all_modules** | deepseek-chat | 2026-10-07 | -7.35% | SPY -6.29% | -1.06% | -10.08% | -4.71 | — |

## Pipelines

### arena_claude

| | |
|:--|--:|
| Models | `anthropic/claude-haiku-5.5` |
| Mode | paper |
| Sessions | 29 |
| Starting capital | 100,000.00 |
| First paper/live run | 2026-10-19 15:10 UTC |
| Net asset value | 94,320.03 (-5.68%) |
| Fills (buys / sells) | 27 (10 / 17) |
| Sells at a profit | 0.00% |
| Realised P&L | -5,846.10 |
| Commissions | 27.50 |
| Open positions | 2 |
| Invested | 13.65% |
| Volatility (annualised) | 12.25% |
| CAGR | — |
| Benchmark max drawdown | -10.77% |
| LLM calls | 3615 |
| LLM tokens (in / out / cache read) | 19.80M / 2.79M / 0 |
| LLM cost (total / last 7 days) | $3.38 / $0.39 |

### arena_deepseek

| | |
|:--|--:|
| Models | `deepseek/deepseek-v4.1-flash` |
| Mode | paper |
| Sessions | 29 |
| Starting capital | 100,000.00 |
| First paper/live run | 2026-10-19 13:50 UTC |
| Net asset value | 96,220.84 (-3.78%) |
| Fills (buys / sells) | 74 (36 / 38) |
| Sells at a profit | 10.53% |
| Realised P&L | -4,854.51 |
| Commissions | 75.50 |
| Open positions | 6 |
| Invested | 78.28% |
| Volatility (annualised) | 12.54% |
| CAGR | — |
| Benchmark max drawdown | -10.77% |
| LLM calls | 4762 |
| LLM tokens (in / out / cache read) | 19.15M / 4.85M / 492.8k |
| LLM cost (total / last 7 days) | $5.71 / $0.82 |

### arena_glm

| | |
|:--|--:|
| Models | `z-ai/glm-5.3-flashx` |
| Mode | paper |
| Sessions | 29 |
| Starting capital | 100,000.00 |
| First paper/live run | 2026-10-19 14:30 UTC |
| Net asset value | 97,739.21 (-2.26%) |
| Fills (buys / sells) | 70 (34 / 36) |
| Sells at a profit | 0.00% |
| Realised P&L | -5,499.25 |
| Commissions | 71.66 |
| Open positions | 8 |
| Invested | 88.49% |
| Volatility (annualised) | 12.97% |
| CAGR | — |
| Benchmark max drawdown | -10.77% |
| LLM calls | 4763 |
| LLM tokens (in / out / cache read) | 19.76M / 7.93M / 2.20M |
| LLM cost (total / last 7 days) | $16.61 / $3.00 |

### arena_gpt

| | |
|:--|--:|
| Models | `openai/gpt-6-luna` |
| Mode | paper |
| Sessions | 29 |
| Starting capital | 100,000.00 |
| First paper/live run | 2026-10-19 14:50 UTC |
| Net asset value | 97,035.12 (-2.96%) |
| Fills (buys / sells) | 27 (8 / 19) |
| Sells at a profit | 10.53% |
| Realised P&L | -3,438.49 |
| Commissions | 27.12 |
| Open positions | 1 |
| Invested | 11.45% |
| Volatility (annualised) | 9.11% |
| CAGR | — |
| Benchmark max drawdown | -10.77% |
| LLM calls | 3835 |
| LLM tokens (in / out / cache read) | 14.06M / 1.64M / 17.2k |
| LLM cost (total / last 7 days) | — / $0.23 |

### arena_qwen

| | |
|:--|--:|
| Models | `qwen/qwen3.8-omni-flash` |
| Mode | paper |
| Sessions | 29 |
| Starting capital | 100,000.00 |
| First paper/live run | 2026-10-19 14:10 UTC |
| Net asset value | 95,298.26 (-4.70%) |
| Fills (buys / sells) | 37 (11 / 26) |
| Sells at a profit | 7.69% |
| Realised P&L | -4,792.36 |
| Commissions | 38.83 |
| Open positions | 1 |
| Invested | 12.60% |
| Volatility (annualised) | 9.62% |
| CAGR | — |
| Benchmark max drawdown | -10.77% |
| LLM calls | 4080 |
| LLM tokens (in / out / cache read) | 18.42M / 9.16M / 553.7k |
| LLM cost (total / last 7 days) | $7.00 / $0.70 |

### arena_solo_claude

| | |
|:--|--:|
| Models | `anthropic/claude-haiku-5.5` |
| Mode | paper |
| Sessions | 29 |
| Starting capital | 100,000.00 |
| First paper/live run | 2026-10-19 15:20 UTC |
| Net asset value | 98,034.97 (-1.97%) |
| Fills (buys / sells) | 40 (27 / 13) |
| Sells at a profit | 0.00% |
| Realised P&L | -3,779.47 |
| Commissions | 40.70 |
| Open positions | 7 |
| Invested | 89.43% |
| Volatility (annualised) | 15.06% |
| CAGR | — |
| Benchmark max drawdown | -10.77% |
| LLM calls | 1270 |
| LLM tokens (in / out / cache read) | 5.27M / 902.0k / 0 |
| LLM cost (total / last 7 days) | $0.98 / $0.15 |

### arena_solo_deepseek

| | |
|:--|--:|
| Models | `deepseek/deepseek-v4.1-flash` |
| Mode | paper |
| Sessions | 29 |
| Starting capital | 100,000.00 |
| First paper/live run | 2026-10-19 14:00 UTC |
| Net asset value | 97,390.28 (-2.61%) |
| Fills (buys / sells) | 41 (21 / 20) |
| Sells at a profit | 15.00% |
| Realised P&L | -4,110.49 |
| Commissions | 40.17 |
| Open positions | 7 |
| Invested | 68.87% |
| Volatility (annualised) | 11.71% |
| CAGR | — |
| Benchmark max drawdown | -10.77% |
| LLM calls | 1300 |
| LLM tokens (in / out / cache read) | 4.00M / 1.39M / 130.3k |
| LLM cost (total / last 7 days) | $1.41 / $0.20 |

### arena_solo_glm

| | |
|:--|--:|
| Models | `z-ai/glm-5.3-flashx` |
| Mode | paper |
| Sessions | 29 |
| Starting capital | 100,000.00 |
| First paper/live run | 2026-10-19 14:40 UTC |
| Net asset value | 98,321.65 (-1.68%) |
| Fills (buys / sells) | 59 (37 / 22) |
| Sells at a profit | 0.00% |
| Realised P&L | -4,338.98 |
| Commissions | 55.59 |
| Open positions | 11 |
| Invested | 90.14% |
| Volatility (annualised) | 14.91% |
| CAGR | — |
| Benchmark max drawdown | -10.77% |
| LLM calls | 1781 |
| LLM tokens (in / out / cache read) | 5.57M / 2.66M / 619.7k |
| LLM cost (total / last 7 days) | $5.22 / $0.80 |

### arena_solo_gpt

| | |
|:--|--:|
| Models | `openai/gpt-6-luna` |
| Mode | paper |
| Sessions | 29 |
| Starting capital | 100,000.00 |
| First paper/live run | 2026-10-19 15:00 UTC |
| Net asset value | 99,396.15 (-0.60%) |
| Fills (buys / sells) | 17 (6 / 11) |
| Sells at a profit | 0.00% |
| Realised P&L | -923.33 |
| Commissions | 17.29 |
| Open positions | 5 |
| Invested | 52.20% |
| Volatility (annualised) | 6.95% |
| CAGR | — |
| Benchmark max drawdown | -10.77% |
| LLM calls | 1320 |
| LLM tokens (in / out / cache read) | 3.86M / 522.5k / 0 |
| LLM cost (total / last 7 days) | — / $0.06 |

### arena_solo_qwen

| | |
|:--|--:|
| Models | `qwen/qwen3.8-omni-flash` |
| Mode | paper |
| Sessions | 29 |
| Starting capital | 100,000.00 |
| First paper/live run | 2026-10-19 14:20 UTC |
| Net asset value | 99,911.42 (-0.09%) |
| Fills (buys / sells) | 12 (7 / 5) |
| Sells at a profit | 20.00% |
| Realised P&L | -168.92 |
| Commissions | 12.39 |
| Open positions | 6 |
| Invested | 55.34% |
| Volatility (annualised) | 3.32% |
| CAGR | — |
| Benchmark max drawdown | -10.77% |
| LLM calls | 836 |
| LLM tokens (in / out / cache read) | 2.98M / 1.52M / 44.8k |
| LLM cost (total / last 7 days) | $1.15 / $0.25 |

### demo_all_modules

| | |
|:--|--:|
| Models | `deepseek-chat` |
| Mode | paper |
| Sessions | 36 |
| Starting capital | 10,000.00 |
| First paper/live run | 2026-10-08 13:40 UTC |
| Net asset value | 9,264.61 (-7.35%) |
| Fills (buys / sells) | 52 (23 / 29) |
| Sells at a profit | 0.00% |
| Realised P&L | -884.99 |
| Commissions | 48.54 |
| Open positions | 5 |
| Invested | 61.13% |
| Volatility (annualised) | 11.21% |
| CAGR | — |
| Benchmark max drawdown | -11.40% |
| LLM calls | 7489 |
| LLM tokens (in / out / cache read) | 29.07M / 2.33M / 1.85M |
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
