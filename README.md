# ⚽ footy — automated football match-prediction framework

Predict any football match the way a quant desk would: a **deep-research step**
gathers the inputs, and a **transparent statistical engine** (bivariate Poisson with
the **Dixon-Coles** low-score correction + Monte Carlo) turns them into calibrated
probabilities. Built around the **2026 World Cup**, but the engine is general.

It started as a hand-built model for a single match, Brazil vs Morocco. `footy` turns
that one-off into a repeatable, automated, auditable pipeline that forecasted 94 matches
of the 2026 World Cup before kickoff ([results](#does-it-work)).

> ℹ️ **Informational model output — not betting advice.** No guarantees of accuracy.

## How it works

Two layers, coupled by a JSON contract (`params.json`):

```
            deep research (LLM)                  numeric engine (deterministic)
fixture ─► dossier.md + params.json ─► Dixon-Coles matrix ─► 1X2 / scores / markets
            (strengths, rho, injuries,            + Monte Carlo + market comparison
             anchored to a statistical prior,        + knockout advancement
             every number cited)                     + heatmap + report
```

- **Research layer** (`footy/research`): runs Claude Code headless (`claude -p`) with the
  `deep-research` skill to produce, per match, a sourced dossier and a `params.json`
  validated against `footy/schema.py`. The LLM only *sets parameters* — it never
  computes probabilities — and anchors team strengths to a statistical prior.
- **Numeric layer** (`footy/model`, `footy/simulate`, `footy/odds`): the transparent,
  fully-tested core. Faithful port of the original script, generalised.

### The model

For each side the expected goals (lambda) are

```
lambda_home = base · atk_home · adj_home_atk · def_away · adj_away_def · ha_home
lambda_away = base · atk_away · adj_away_atk · def_home · adj_home_def · ha_away
```

(`atk`/`def` are strength indices where 1.0 = average elite national side; `def < 1`
means an elite defence that suppresses the opponent's lambda). The joint scoreline
distribution is independent Poisson with the Dixon-Coles `tau` correction on the four
low-score cells (0-0, 1-0, 0-1, 1-1), governed by `rho < 0` — which fixes the well-known
under-counting of draws. Markets (1X2, BTTS, over/under, top scorelines) are read off
the matrix; Monte Carlo sampling validates the analytic numbers. Knockout ties add an
extra-time + penalty-shootout model to produce an **advancement** probability.

Why Dixon-Coles: it remains the gold standard for low-scoring football, and the value of
the framework is **calibration and transparency** (reported alongside the de-margined
market), not beating the market.

## Install

```bash
pip install -e .            # core engine + CLI
pip install -e ".[data]"    # + soccerdata (fixture / historical ingestion)
pip install -e ".[dashboard]"  # + streamlit dashboard
pip install -e ".[dev]"     # + pytest
```

## Quickstart

```bash
footy fixture                       # the 104-match World Cup schedule (live scores)
footy fit --asof today              # fit the data-driven prior from history
footy worldcup --date today         # research + predict the day's matches -> predictions/
footy tournament --sims 20000       # simulate the whole bracket -> champion odds
footy backtest --year 2022          # honesty check vs baselines (RPS)
streamlit run dashboard/app.py      # interactive scoreboard + what-if sliders

# single match from a params.json
footy predict --params examples/bra_mar/params.json --out out/bra_mar
# automated research for one match (uses claude -p; --no-llm for prior baseline)
footy research --home Brazil --away Morocco
```

The daily pipeline writes, per match, a sourced `dossier.md`, an auditable
`params.json`, a `report.md`, a `heatmap.png` and a frozen `prediction.json`,
plus an append-only `predictions/ledger.parquet` and a repo-root `REPORT.md`
scoreboard. A GitHub Actions cron (`.github/workflows/worldcup-daily.yml`) runs
the whole thing daily and commits the results (needs a `CLAUDE_CODE_OAUTH_TOKEN`
secret for the research step; it degrades gracefully to the prior baseline).

### Tournament odds

`footy tournament` Monte-Carlos the full event from the prior: it samples every
group match (already-played matches use their real score, so it also works
mid-tournament), ranks groups by the FIFA criteria (points → GD → GF →
head-to-head), advances the top two plus the eight best third-placed teams, then
runs a strength-seeded knockout bracket (each tie via 90′ → extra time →
shootout). Output is each team's probability of advancing and of reaching every
round up to the title. This is the run of June 14, 2026, early in the group stage
(full output in [`tournament/`](tournament/)):

| Team | Champion | Final | Semi |
|---|---|---|---|
| Argentina | 18.7% | 27.6% | 40.6% |
| Spain | 12.8% | 21.6% | 35.5% |
| England | 9.0% | 16.5% | 28.4% |
| Morocco | 6.0% | 11.6% | 21.9% |
| Brazil | 5.2% | 10.8% | 20.9% |

### Does it work?

**Live, 2026 World Cup.** 94 of the 104 matches were forecast before kickoff and graded
afterwards. The pipeline did not cover the other 10, all from the first days of the
group stage.

| Forecast (same 94 matches) | RPS ↓ | Hit rate |
|---|---|---|
| **footy** | **0.151** | **69%** |
| base rates of those same matches | 0.231 | 48% |
| uniform (1/3) | 0.242 | - |

Log-loss was 0.808 and the Brier score 0.470. The scoreboard is in
[`REPORT.md` on the deploy branch](https://github.com/adonai007/repo/blob/render-deploy-2026-06-22/REPORT.md),
and every forecast, with its timestamp and result, is in that branch's
`predictions/ledger.parquet`.

Two things to keep in mind when reading those numbers:

- **They measure the statistical engine, not the LLM layer.** 92 of the 94 forecasts used
  the statistical prior alone, and only 2 went through the deep-research step. That is
  too few to say whether the research layer improves the forecasts.
- **94 matches is a small sample.** The model had a higher error on the backtest below.

**Backtest, 2022.** The 164 FIFA World Cup matches played in 2022: 100 qualifiers and the
64 matches of the finals. The prior is fitted only on data from before the first of them.

| Forecast | RPS ↓ | Log-loss ↓ | Hit rate |
|---|---|---|---|
| **footy model** | **0.206** | **0.978** | **56%** |
| base-rate baseline | 0.232 | 1.030 | 49% |
| uniform (1/3) | 0.245 | 1.099 | 49% |

The model beats both simple baselines on every metric.

Reproduce the original Brazil vs Morocco forecast:

```
$ footy predict --params examples/bra_mar/params.json
Brazil vs Morocco  (group)
  lambda: 1.15 - 0.98   (total 2.14, rho -0.1)
  1X2:  Brazil 38.3%  |  Draw 32.2%  |  Morocco 29.6%
  most likely scoreline: 1-1 (14.7%)
```

## The `params.json` contract

Minimum required (reproduces the original engine exactly): `match`, `base_rate`,
`strength`, `rho`, `adjustments`, `home_advantage`. Everything else is optional with
sane defaults — `market_odds`/`blend_weight`, `knockout.penalty_strength`, `scenarios`
(ensemble), `evidence`/`prior_strength` (audit trail), `citations`, `rationale`. See
`examples/bra_mar/params.json` and `footy/schema.py`.

## Tests

```bash
pytest      # golden Bra-Mar reproduction + core property tests
```

## Project layout

```
footy/
  schema.py            params.json contract + validation guards
  model/               expected goals, Dixon-Coles matrix, markets, knockout
  simulate/            Monte Carlo: per-match validation + full-tournament sim
  odds/                de-margining (multiplicative + Shin) + model<->market blend
  predict.py           single-match orchestration
  data/                fixture ingestion, team-name aliases
  ratings/             data-driven attack/defence prior (Maher/Dixon-Coles MLE)
  research/            prior->params baseline, deep-research prompt + claude -p engine
  worldcup/            daily pipeline + durable results store (ledger, REPORT.md)
  eval/                RPS / log-loss / Brier / reliability + tournament backtest
  report/              Markdown report + scoreline heatmap
  cli.py               fixture | fit | research | predict | worldcup | tournament | backtest
dashboard/app.py       Streamlit: scoreboard + per-match + live what-if
.github/workflows/     daily cron
```

## Status

Implemented and tested end-to-end: core engine, params contract, data-driven prior,
research engine (with prior-anchored guards + graceful fallback), daily World Cup
pipeline, durable persistence + ledger, evaluation/backtest, full-tournament
simulation with FIFA tiebreakers (champion odds), reporting, dashboard, and the
GitHub Actions cron. Future extensions: official R32 third-place slotting table,
and player-level xG lineup contributions.
