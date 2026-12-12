# Competition Scorecard (`SCORECARD.md`)

> **规则**：由 `gate1-scout.mjs <slug> --out SCORECARD.md` 自动生成。禁止篡改 Gate 0/1 锁死字段与 `gate1_fingerprint`。

## Gate 0: 选场 EV 与预算帽
- **slug**: `u-ishowspeed-the-funniest-one-line-excuse-your-wi-fi-b3f110ef`
- **category**: `Growth`
- **track_type**: `OTHER`
- **assigned_model_tier**: `STRONG`
- **required_track_skill**: `N/A (general-bounty)`
- **override_strong_proof**: `false`
- **prize_total_usd**: `2.00`
- **paid_places**: `10`
- **min_prize_at_paid_line_usd**: `0.11`
- **entry_fee_usd**: `0.00`
- **current_submissions**: `3429`
- **deadline_cst**: `2026-12-13 09:45 CST`
- **budget_cap_usd**: `0.03`

## Gate 1: 评分函数与 SOTA 摸底（目标 = `Rank #paidPlaces`，非 baseline）
- **scoring_formula**: `judge blind_swiss pairwise win-rate, top 10 paid; one line <=200 chars English`
- **tie_break**: `bytes (lower)`
- **judge_visibility**: `blind_swiss`
- **leader_1_score**: `BLIND_WITHHELD`
- **leader_1_detail**: `BLIND_WITHHELD (check prior series finals)`
- **paid_line_score**: `BLIND_WITHHELD`
- **paid_line_detail**: `BLIND_WITHHELD (check prior series finals)`
- **house_baseline_score**: `not in top 0`
- **gate1_verdict**: `NO_GO_DROP`
- **gate1_fingerprint**: `ee4faba325396e7c`

## Gate 2: 本地评测与消融记录
- **local_eval_cmd**: `MAKEFUN_OUTPUT_DIR=/tmp/wifi-out python3 main.py`
- **our_local_score**: `107 chars, 1 line, entry.txt written (measured)`
- **gap_to_paid_line**: `BLIND_WITHHELD, no public leader to compare`
- **token_cost_usd**: `0.00`

| Round | Hypothesis / Change | Local Score | Gap to `#paidPlaces` | Token Cost ($) | Keep? |
|---|---|---:|---:|---:|---|
| v1 | `microwave screams in my frequency + 47 devices call me Mom` | `107 chars` | `blind` | `0.00` | `yes` |

## Gate 3: 终审签批（pre-review → 总包 → final preflight）
- **submission_commit**: `TODO`
- **review_round**: `1`
- **dead_ui_and_exploit_tested**: `N/A one-line program; length/newline asserted in code`
- **manager_verdict**: `PENDING`
- **manager_notes**: `TODO`
