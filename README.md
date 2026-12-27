# Run Sheet Rescue — v2

**A run sheet that survives the delay.** A single-file browser tool for live event operators (conferences, festivals, MICE events) — now with a **slack-aware anchor engine**, **anchor rescue**, and an optional **AI recovery planner** whose answers must pass the app's own rule checker.

- **Live app (v1, submitted Dec 10, 2026):** https://hwj030917-dev.github.io/runsheet-rescue/
- **Source (v1):** https://github.com/hwj030917-dev/runsheet-rescue
- **v2 status:** built and verified locally in this folder (`index.html`) — ready to push over the existing repository before the deadline (2026-12-29 13:45 KST). Nothing is pushed or submitted from here.
- **Run offline:** open `index.html` in a browser, or `python3 -m http.server 8080`
- **Optional AI planner (local proxy → Adaption API):** `ADAPTION_API_KEY=… python3 tools/ai_server.py --port 8788`
- **Tests:** `python3 tools/check.py` (104 checks) · `python3 tools/check.py --ai --stills` (119 checks, incl. real Adaption calls + screenshots)
- **Stress:** `python3 tools/stress.py --n 400` (400 random live scenarios: JS engine vs Python mirror, 0 failures)
- **AI evaluation:** `python3 tools/ai_eval.py --models gemma-4-31b-it,deepseek-v4.1-flash-1017` → `docs/ai_eval.md`

![Run Sheet Rescue v2 — sample programme, before any delay](docs/01-hero-ko.png)

---

## The problem

When an event runs three minutes late, the printed run sheet is already wrong. Operators re-plan the rest of the programme in their head, on paper, or in a group chat — while the venue clock keeps moving, and the next booked anchor (a keynote, a live-stream window, a shuttle, an awards slot) quietly breaks.

Run Sheet Rescue takes the overrun as input and recomputes the whole sheet: what shifts, which fixed-time anchor is now short of time, and **exactly which flexible blocks give those minutes back** — with a host announcement the operator can read aloud.

## What v2 adds over v1 (submitted 2026-12-10)

| | v1 | v2 |
|---|---|---|
| Slack before an anchor | computed in the plan, but **not** applied to the live delay — a 5-min delay before a 10-min gap was still flagged as a collision | **slack absorbs the delay**; only the excess becomes a shortfall (`여유 흡수` tag, `waitLive`) |
| Recovery goal | only the on-time finish (`last plannedEnd`) | **first deadline ahead**: the next anchor collision, else the on-time finish — anchors are rescued first |
| Shortfall wording | "collision" | collision + **`N분 부족`** (how many minutes are missing) and a cut pool limited to blocks *after the last started block and before that deadline* |
| AI | none | **AI recovery planner (Adaption)**: the model picks cuts, writes reasons and the host announcement; the app's **rule checker** verifies or repairs the answer |
| Rule checker | none | `validatePlan()` — cuttable ids only, cap per block, no duplicates, feasible flag matching the budget, cuts summing to need, no overcut; violations shown to the operator |
| Refresh mid-event | lost everything | progress saved to `localStorage` and restored |
| Phone width | table squashed into columns | rows become stacked cards (CSS grid, ≤700px) |
| Tests / evidence | 3 screenshots, manual checks | 119 Playwright checks, 400-scenario stress vs Python mirror, 21-scenario AI eval on 2 models |

### Screenshots (15)

| | |
|---|---|
| ![hero](docs/01-hero-ko.png) **01 · The sheet** — paste a programme, get timed blocks; anchors pinned, flexible blocks marked. | ![delay](docs/02-delay-anchor.png) **02 · +5 min on the panel** — the 15:57 closing anchor is 5 min short; the rule plan names the move −4 and lunch −1. |
| ![impossible](docs/03-impossible-rescue.png) **03 · Festival, 6 min short, only 4 cuttable** — the app says so instead of inventing minutes. | ![ai](docs/04-ai-plan-ko.png) **04 · AI planner (Adaption, KO)** — cuts with reasons + a host announcement; verdict "passed rule check". |
| ![repaired](docs/05-ai-repaired.png) **05 · Rule checker catches a bad AI plan** — a stub that tries to cut the keynote is repaired; the violated rules are listed. | ![infeasible](docs/06-ai-infeasible.png) **06 · Honest impossible** — nothing cuttable before the 09:50 anchor; AI and rules agree: cannot recover. |
| ![slack](docs/07-slack-absorbed.png) **07 · Slack absorbs a delay** — 5 min late, 10 min slack → no collision, 5 min slack left. | ![multi](docs/08-multicut.png) **08 · +20 min** — move −4, lunch −16 (cap 24); recovered exactly. |
| ![monitor](docs/09-monitor.png) **09 · Stage monitor** — only the current and next segment. | ![editor](docs/10-editor.png) **10 · Programme editor** — one line per segment: `09:50 축사 (총장) 8 고정`. |
| ![english](docs/11-english.png) **11 · English UI** — same sheet, EN copy. | ![ai-en](docs/12-ai-en.png) **12 · AI planner (EN)** — English announcement, English operator note. |
| ![mobile](docs/13-mobile.png) **13 · Phone width** — rows become stacked cards. | ![about](docs/14-about.png) **14 · About window** — what it does and what changed from v1 to v2. |
| ![chart](docs/ai_eval_chart.png) **15 · AI evaluation** — 21 live scenarios × 2 models; ground truth = the app's rule engine. | |

Step-by-step walkthrough with captions: [`docs/WALKTHROUGH.md`](docs/WALKTHROUGH.md).

---

## How the engine works (`index.html`, `tools/planner.py` mirrors it)

**Planned timeline.** The programme is a cascade from the start time. A block marked `고정` / `anchor` is pinned to its booked time (`fixedAt`); arriving early is `wait` (slack).

**Live replay.** One pass with a running clock `cur`:

- a block whose start was recorded begins at its real time (`actualStart`) and ends at its real end (`actualDur`) or after `dur` while live;
- an **unstarted anchor always starts at its booked time**. If `cur` is already past it, that is a **collision** with `shortfall = cur − fixedAt`; because the anchor stays pinned, the schedule after it returns to plan — the operator must give back `shortfall` minutes before it (or accept the overlap);
- any other unstarted block starts at `cur`.

**Goal.** The first deadline ahead with a shortfall > 0: the next colliding anchor (and the flexible blocks that can still give minutes back are those *after the last started block and before that anchor*), else the end-of-programme overrun.

**Recovery.** Cuttable = unstarted, flexible, not fixed, after the last started block, before the goal. Each block may give back at most `maxCut = min(dur, max(3, round(dur × 0.4)))` minutes. The rule-based plan takes minutes from the block closest to the deadline first until `need` is covered; whatever cannot be covered is shown as `N분은 남은 유연 구간으로 못 메웁니다`.

**AI recovery planner (optional).** The operator presses *AI에게 회복안 묻기*. The browser POSTs the compact state (goal, `needMin`, every segment with `cuttable`/`maxCut`) to a **local proxy** (`tools/ai_server.py`, 127.0.0.1 only) which calls Adaption's OpenAI-compatible endpoint (`https://api.prod.adaptionlabs.ai/api/v1/chat/completions`, model `gemma-4-31b-it`, temperature 0, JSON-only prompt). The model returns:

```json
{"feasible": true,
 "cuts": [{"id": "b13", "minutes": 4, "reason": "…"}, {"id": "b10", "minutes": 1, "reason": "…"}],
 "announcement": "…one or two sentences the host reads aloud…",
 "note": "…≤25 words for the operator…"}
```

The browser then runs **`validatePlan()`** — the same rules the deterministic engine uses:

| rule | what it catches |
|---|---|
| `cuts_is_list`, `cut_is_object`, `minutes_within_cap` | malformed JSON, non-numeric or <1 or >cap minutes (clipped to the cap) |
| `only_cuttable_ids` | cutting an anchor, a standard block, a started block, or a block outside the window |
| `no_duplicate_ids` | the same block cut twice |
| `no_overcut` | cuts totalling more than `need` (trimmed) |
| `sum_equals_need_when_feasible` | cuts that leave a gap (topped up from the rule plan) |
| `feasible_flag_matches_budget` | claiming recovery when Σ caps < need (→ marked infeasible, cuts discarded), or refusing when the budget suffices (→ replaced by the rule plan) |

The card shows **✓ 규칙 검증 통과** or **규칙으로 보정됨 · 위반 N건** with each violated rule; a repaired plan is displayed as repaired. If the proxy is not running (e.g. static GitHub Pages) the app says so and the rule-based plan keeps working — **all clock maths is offline and AI-free**.

---

## Evidence

| check | result | file |
|---|---|---|
| End-to-end + AI + stub (Playwright, headless Chromium) | **119 passed, 0 failed** | `tools/check.py` |
| Core only (static server, no AI) | 104 passed | `tools/check.py` |
| JS engine == Python mirror (11 curated + 400 random scenarios) | 0 mismatches, 0 invariant failures | `docs/stress_results.json` |
| AI eval — `gemma-4-31b-it` (21 scenarios: 13 KO / 8 EN, 13 feasible / 8 infeasible) | feasible flag 21/21 · raw plan valid 21/21 · recovered after rules 21/21 · announcement states the minutes 13/13 · same allocation as rule plan 17/21 | `docs/ai_eval.md` |
| AI eval — `deepseek-v4.1-flash-1017` | raw valid 17/21 (4 truncated at the token cap → repaired by rules) · recovered after rules 21/21 | `docs/ai_eval.md` |
| Rule checker vs bad plans (9 crafted JS cases + 2 stub-proxy flows) | every violation caught and repaired/discarded | `tools/check.py` |

**Stress test.** `tools/stress.py --n 400` (seed 20261227) draws 0–4 recorded starts/ends at random offsets on five programmes: 165 scenarios need no recovery, 125 hit an anchor collision, 110 end late, 41 are recoverable, 194 not; the JS engine and the Python mirror agree on every goal, clash, candidate, pick and row time, and anchors never move.

**Reading the AI numbers honestly.** The ground truth is the app's own rule engine, not a human panel: the eval measures whether the model obeys the planner's constraints and writes a usable announcement, not whether its editorial choice is the best possible. The product never lets the AI move an anchor or exceed a cap.

### AI use, credits and data

- **Model:** `gemma-4-31b-it` via Adaption (`api.prod.adaptionlabs.ai`), OpenAI-compatible chat completions, temperature 0, max 700 output tokens. Second model `deepseek-v4.1-flash-1017` only in the offline evaluation.
- **Spend:** 118 logged calls in this repository — 206,631 prompt + 28,641 completion tokens ≈ **0.0598 credits** (gemma 0.0154 · deepseek 0.0444) out of the **1,500 free credits** from hackathon sponsor grants (`docs/ai_usage.jsonl`). Published per-1M-token rates: gemma 0.09 / 0.34 credits; deepseek 0.30 / 1.20.
- **No card, no payment method, no auto-recharge** was ever added; the key lives only in the `ADAPTION_API_KEY` environment variable and is never written to this repository.
- **What leaves the machine:** only when the operator presses the AI button, and only to `127.0.0.1` → Adaption: the event name, the current clock, the goal and the segment list (titles, times, flags). No audience or personal data exists in the app.
- **Credits for reused assets:** none reused — no libraries, no fonts, no images; all UI and the sample programme (a fictional "City Data Forum 2026" and a fictional regional festival) are original.

---

## Repository layout

```
index.html              v2 app — one page, vanilla JS, inline CSS, no build step, no network calls at runtime
LICENSE                 MIT
README.md               this file
docs/
  01–14 *.png           screenshot walkthrough (3:2, 1440×960; 13 is 390×844)
  ai_eval_chart.png     AI evaluation chart
  ai_eval.md            AI planner evaluation report (2 models, 21 scenarios)
  ai_eval_raw.jsonl     every raw model reply + validation + checks
  ai_eval_results.json  aggregates
  ai_usage.jsonl        one line per Adaption call (tokens, credits, latency)
  stress_results.json   400-scenario stress run
  WALKTHROUGH.md        screenshot captions + demo script
  ITERATIONS.md         v1 → v2 iteration log (what testing changed)
  devpost-submission.md     updated Devpost text (EN)
  devpost-submission-ko.md  updated Devpost text (KO)
raw/v1-upstream/        v1 snapshot exactly as submitted on 2026-12-10 (index.html, README, 3 images)
tools/
  planner.py            Python mirror of the engine + validate_plan() + goal payload
  ai_server.py          static server + /api/recovery-plan proxy to Adaption (127.0.0.1 only)
  ai_eval.py            model evaluation → docs/ai_eval.md / results / raw
  ai_eval_set.json      21 hand-built live scenarios (13 KO, 8 EN)
  check.py              119 Playwright checks + screenshot capture (+ stub proxy tests)
  stress.py             400 random scenarios, JS vs Python, invariants
  make_chart.py         docs/ai_eval_chart.png
```

## Tests

```bash
python3 tools/check.py                 # 104 checks — core app (no AI needed)
python3 tools/check.py --ai --stills   # 119 checks incl. real Adaption calls + writes docs/*.png
python3 tools/stress.py --n 400        # random scenarios, JS vs Python mirror + invariants
python3 tools/ai_eval.py --models gemma-4-31b-it,deepseek-v4.1-flash-1017   # re-runs the AI eval
```

`check.py` needs Playwright's Chromium (`LD_LIBRARY_PATH` is set to the workspace's shared libraries automatically). The AI checks need `ADAPTION_API_KEY` in the environment; with `--ai`, the script starts `tools/ai_server.py` on port 8793 and a stub proxy on 8794.

## Deploying v2 over the submitted project

1. Replace `index.html` and `README.md` in `hwj030917-dev/runsheet-rescue` with this folder's files, commit, push to `main` (GitHub Pages rebuilds `https://hwj030917-dev.github.io/runsheet-rescue/`).
2. On Devpost: *Edit project* → paste the texts from `docs/devpost-submission.md` (or `-ko.md`), add *Built with* `adaption`, `gemma-4-31b-it`, `python`, `playwright`, and add the walkthrough images (`docs/01…14`, `ai_eval_chart.png`) with the captions in `docs/WALKTHROUGH.md`.
3. Save before **2026-12-29 13:45 KST**.

## License

MIT
