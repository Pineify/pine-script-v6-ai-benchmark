# Pine Script v6 AI Compile Benchmark (2026)

Reproducible 30-task, 120-run TradingView Pine Script v6 compile benchmark comparing **Pineify (Pro Coding Agent)**, **ChatGPT (`openai/gpt-6.2-sol`)**, **Gemini (`google/gemini-3.1-pro-preview`)**, and **Claude (`anthropic/claude-sonnet-5.5`)**.

Every generated script in this repository was verified against TradingView's live Pine Script v6 compiler on **December 11, 2026** with zero runner timeouts, zero output truncations, and zero unverified runs.

- **Video Walkthrough (YouTube, 5m 41s)**: [2026 Pine Script v6 AI Benchmark: ChatGPT vs Claude vs Gemini vs Pineify](https://youtu.be/7_koi7xRg5E)
- **Full Interactive Benchmark Report & Analysis**: [Best AI for Pine Script in 2026: 30-Task v6 Compile Benchmark](https://pineify.app/resources/blog/best-ai-for-pine-script-an-in-depth-guide-to-the-top-tools)
- **Downloadable Datasets**: [`prompts.json`](./prompts.json) | [`results/benchmark-results-2026-12-11.csv`](./results/benchmark-results-2026-12-11.csv) | [`results/benchmark-results-2026-12-11.json`](./results/benchmark-results-2026-12-11.json)
- **All 150 Raw `.pine` Files**: [`scripts/pineify/`](./scripts/pineify/) (30 final) | [`scripts/pineify-draft1/`](./scripts/pineify-draft1/) (30 pre-repair Draft #1) | [`scripts/chatgpt/`](./scripts/chatgpt/) (30) | [`scripts/claude/`](./scripts/claude/) (30) | [`scripts/gemini/`](./scripts/gemini/) (30)
- **Per-Run Compiler Logs**: [`logs/`](./logs/) (120 JSON logs with line, column, severity, latency, and repair history)

*Disclosure: Pineify designed, ran, and published this dataset. OpenAI's `openai/gpt-6.2-sol` led raw unverified Draft #1 generation (90.0% clean vs Pineify Draft #1 at 56.7%). Every prompt, raw Draft #1 script, final script, and compiler log is included here so anyone can audit or re-run any task.*

---

![2026 Pine Script v6 Compile Rate Benchmark](./assets/compile-rates-2026.webp)

## 1. Headline Results (30 Tasks x 4 Systems = 120 Runs)

TradingView's Pine Script v6 compiler reports both **blocking compilation errors** (preventing a script from loading) and **non-blocking compiler warnings** (such as calling stateful `ta.*` functions inside short-circuited `and`/`or` expressions or `switch` branches, or using `barstate.islast` in a confirmed-bar strategy). We score every run on both metrics:

| Tool & Engine | Draft #1 Clean (0 err, 0 warn) | Draft #1 No Hard Error | Final Clean (0 err, 0 warn) | Final No Hard Error | Avg Fix Rounds | Avg Lines | Avg Latency |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Pineify Pro Coding Agent** (`glm-5.3-flash` + Pine v6 ref + `grammar_check` loop) | 56.7% (17/30) | 70.0% (21/30) | **96.7% (29/30)** | **100.0% (30/30)** | 0.63 | 110.9 | 53.2s (24.2s D1) |
| **ChatGPT** (`openai/gpt-6.2-sol`, single-shot) | **90.0% (27/30)** | **96.7% (29/30)** | 90.0% (27/30) | 96.7% (29/30) | 0 | 91.5 | 24.6s |
| **Gemini** (`google/gemini-3.1-pro-preview`, single-shot) | 60.0% (18/30) | 80.0% (24/30) | 60.0% (18/30) | 80.0% (24/30) | 0 | 90.5 | 70.2s |
| **Claude** (`anthropic/claude-sonnet-5.5`, single-shot) | 56.7% (17/30) | 80.0% (24/30) | 56.7% (17/30) | 80.0% (24/30) | 0 | 132.2 | 43.5s |

### Difficulty Tier Breakdown (`Clean Compile / No Hard Error`)

![Clean Compile Rate by Difficulty Tier](./assets/by-tier-2026.webp)

| Tier (10 tasks each) | Pineify Draft #1 | Pineify Final | ChatGPT (`gpt-6.2-sol`) | Gemini (`3.1-pro`) | Claude (`sonnet-5.5`) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Tier 1: Core Indicators & Strategies (`P01` to `P10`)** | 7/10 / 8/10 | **10/10 / 10/10** | 10/10 / 10/10 | 9/10 / 10/10 | 8/10 / 9/10 |
| **Tier 2: Pine v6 Semantics & Strict Typing (`P11` to `P20`)** | 7/10 / 8/10 | **9/10 / 10/10** | 9/10 / 10/10 | 6/10 / 8/10 | 5/10 / 7/10 |
| **Tier 3: Complex Production Systems (`P21` to `P30`)** | 3/10 / 5/10 | **10/10 / 10/10** | 8/10 / 9/10 | 3/10 / 6/10 | 4/10 / 8/10 |

The single remaining non-clean item in Pineify Final is `P11` (dynamic `request.security()` inside a `for` loop), which fixed its Draft #1 hard error in round 1 and finished with 0 hard errors and 1 non-blocking TradingView consistency warning.

---

## 2. Diagnostic & Hallucination Taxonomy (First-Pass Diagnostics Across 120 Runs)

All 120 scripts included `//@version=6` (100% header compliance). Remaining failures came from Pine v6 lazy `and`/`or` short-circuiting, strict `bool`/`na` typing, and invented APIs:

| Diagnostic Category | Severity | Pineify Draft #1 | ChatGPT | Claude | Gemini | Total |
| :--- | :---: | ---: | ---: | ---: | ---: | ---: |
| Stateful `ta.*` inside conditional or short-circuit scope | Warning | 7 | 1 | 16 | 13 | **37** |
| Undeclared identifier or hallucinated API/parameter | Hard error | 6 | 0 | 5 | 9 | **20** |
| Strict Pine v6 type, `bool`, or `na` error | Hard error | 6 | 1 | 6 | 2 | **15** |
| Strategy `barstate.islast` without `calc_on_every_tick` | Warning | 2 | 1 | 2 | 2 | **7** |
| Multi-title `input.*(..., inline = ...)` alignment notice | Warning | 5 | 0 | 0 | 0 | **5** |
| Syntax or invalid tuple assignment error | Hard error | 1 | 0 | 0 | 2 | **3** |
| `alertcondition()` placed inside `strategy()` | Warning | 0 | 0 | 2 | 0 | **2** |

### Selected Verbatim Failure Lines You Can Inspect Directly

| System | Task | Source File | Failing Line | Root Cause |
| :--- | :---: | :--- | :--- | :--- |
| ChatGPT | `P21` | [`scripts/chatgpt/P21.pine`](./scripts/chatgpt/P21.pine) | `plot upperPlot = plot(upper, ...)` | Invalid `plot` type keyword |
| Claude | `P10` | [`scripts/claude/P10.pine`](./scripts/claude/P10.pine) | `style=plot.style_linebreaks` | Hallucinated constant (valid: `plot.style_linebr`) |
| Claude | `P17` | [`scripts/claude/P17.pine`](./scripts/claude/P17.pine) | `not nz(longCond[1], false)` | Pine v6 breaking change: `nz()` rejects `series bool` |
| Claude | `P20` | [`scripts/claude/P20.pine`](./scripts/claude/P20.pine) | `float cumDelta = nz(cumDelta[1]) + delta` | Self-referencing undeclared variable |
| Claude | `P26` | [`scripts/claude/P26.pine`](./scripts/claude/P26.pine) | `position hudPos = switch hudPosIn` | Invalid `position` type keyword |
| Gemini | `P19` | [`scripts/gemini/P19.pine`](./scripts/gemini/P19.pine) | `plot(upper, ..., plot.style_dashed)` | Valid Pine v6 param is `linestyle = plot.linestyle_dashed` |
| Gemini | `P22` | [`scripts/gemini/P22.pine`](./scripts/gemini/P22.pine) | `table.cell(..., merge_width=2, text_weight=...)` | Two invented `table.cell()` parameters |
| Gemini | `P24` | [`scripts/gemini/P24.pine`](./scripts/gemini/P24.pine) | `cov_xy = ta.covariance(x, y, length)` | Hallucinated built-in `ta.covariance()` |
| Gemini | `P27` | [`scripts/gemini/P27.pine`](./scripts/gemini/P27.pine) | `boxes = box.new[0], lines = line.new[0]` | Invalid array literal syntax |
| Gemini | `P30` | [`scripts/gemini/P30.pine`](./scripts/gemini/P30.pine) | `req_tuple = [close[1], close[21], ...]` | Invalid tuple-to-single-variable assignment |

---

## 3. Auditing Pineify Auto-Fix Diffs Locally

Every Pineify Draft #1 script is stored beside its repaired final version so you can inspect exact compiler-driven diffs locally:

```bash
# P15: Strict Pine v6 na typing in multi-variable declaration
diff -u scripts/pineify-draft1/P15.pine scripts/pineify/P15.pine

# P25: Invalid C-style return-type prefix + barstate.islast warning cleanup
diff -u scripts/pineify-draft1/P25.pine scripts/pineify/P25.pine

# P26: Hoisting stateful ta.* calls out of an enum switch block
diff -u scripts/pineify-draft1/P26.pine scripts/pineify/P26.pine
```

---

## 4. Repository Layout

```text
.
├── prompts.json                              # All 30 Pine Script v6 task specifications (Tier 1 to Tier 3)
├── results/
│   ├── benchmark-results-2026-12-11.csv      # Flat 120-row dataset for spreadsheets / pandas
│   └── benchmark-results-2026-12-11.json     # Full structured summary, taxonomy, and diagnostics
├── scripts/
│   ├── pineify/                              # 30 final compiler-verified Pine Script v6 files
│   ├── pineify-draft1/                       # 30 pre-repair Draft #1 Pine Script v6 files
│   ├── chatgpt/                              # 30 single-shot GPT-6.2 Sol outputs
│   ├── claude/                               # 30 single-shot Claude Sonnet 5.5 outputs
│   └── gemini/                               # 30 single-shot Gemini 3.1 Pro outputs
├── logs/                                     # 120 sanitized per-run TradingView compiler logs
└── assets/                                   # Lossless benchmark summary charts (WebP)
```

## 5. Related Open-Source Trading Resources

- **Full Benchmark Article**: [2026 Pine Script v6 AI Compile Benchmark Report](https://pineify.app/resources/blog/best-ai-for-pine-script-an-in-depth-guide-to-the-top-tools)
- **Interactive Webhook Tool**: [TradingView Webhook JSON Generator & Validator](https://pineify.app/pine-script/guides/tradingview-webhook-alerts) (browser-local placeholder validation and Pine v6 alert generator)
- **Cross-Platform Templates**: [Pineify/pineify-trading-templates](https://github.com/Pineify/pineify-trading-templates) (compiler-verified templates for Pine Script v6, MQL5, MQL4, cTrader C#, and NinjaScript 8)
- **Pine Script v6 Coding Agent**: [Pineify AI Coding Agent](https://pineify.app/pine-script-ai-coding-agent)

## License

Benchmark prompts, scripts, diagnostic logs, and results are released under the [MIT License](./LICENSE).
