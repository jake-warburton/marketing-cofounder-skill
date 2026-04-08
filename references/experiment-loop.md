# Experiment Loop

Read this reference when setting up or running a Karpathy-style experiment loop for marketing optimization. The loop is a systematic, evidence-driven approach: define what to move, change one lever at a time, measure, decide, and repeat — indefinitely.

## Table of Contents
1. [Loop Setup](#loop-setup)
2. [Loop Execution](#loop-execution)
3. [State Management](#state-management)
4. [Short-Cycle Experiments](#short-cycle-experiments)
5. [Long-Cycle Experiments](#long-cycle-experiments)
6. [Tool Priority](#tool-priority)
7. [Constraints and Safety](#constraints-and-safety)

---

## Loop Setup

Every experiment is defined by exactly five parameters. Establish all five before starting.

| Parameter | Description | Example |
|---|---|---|
| **metric** | What are you optimizing? | `keyword_ranking_position` |
| **lever** | What will you change? | `app_store_keywords` |
| **measurement_method** | How will you check the metric? | `aso_mcp_search_rankings` |
| **experiment_duration_hours** | How long between iterations? | `72` |
| **state_directory** | Where does state persist? | `experiments/aso-keywords-2025-04-08/` |

### Common Experiment Types

| Experiment Type | Metric | Direction | Iteration Cadence |
|---|---|---|---|
| ASO keywords | Keyword ranking position | minimize | 48–72 hours |
| Ad creatives | CPI (cost per install) | minimize | 24–48 hours |
| Ad targeting | ROAS (return on ad spend) | maximize | 48–72 hours |
| Content posts | Engagement rate | maximize | 6–24 hours |
| Landing page | Conversion rate | maximize | 48–72 hours |
| App store listing | Conversion rate | maximize | 72–168 hours |

### Levers

What can actually be changed for each experiment type:

| Experiment Type | Changeable Levers |
|---|---|
| ASO keywords | Keyword field, title, subtitle; add/remove/reorder keywords |
| Ad creatives | Ad image, video, headline, first-line copy, CTA text |
| Ad targeting | Age range, interests, lookalike source, placement, geo |
| Content posts | Hook (first 3 seconds), format (tutorial vs. story vs. trend-jack), posting time |
| Landing page | Hero headline, CTA copy, hero image, social proof placement, page length |
| App store listing | Screenshot order, screenshot captions, description first paragraph, preview video |

### Measurement Methods

**ASO MCP tools** — for keyword and search ranking data:
- `search_rankings` — check current ranking position for a keyword
- `get_app_keywords` — get the current keyword set for an app
- `add_keywords` — add new keywords to track
- `search_app_store` — find competitor apps and check their keyword positioning

**Computer-use MCP** — for platforms with no direct API:
- App Store Connect: conversion rate, impressions, units by source
- Ad platforms (Meta Ads Manager, TikTok Ads): CPI, ROAS, CTR by creative
- Analytics dashboards (Mixpanel, PostHog, etc.): retention, activation, engagement
- Social media: engagement counts, follower growth, link clicks

**Direct observation via computer-use** — when no API or dashboard export exists:
- Navigate to the post/listing and read engagement counts directly
- Take a screenshot and log the values manually
- Most reliable for social platforms with aggressive API restrictions

---

## Loop Execution

The loop has eight steps. Run them in order, every iteration.

```
READ → HYPOTHESIZE → EXECUTE → WAIT → MEASURE → DECIDE → LOG → REPEAT
```

### Step-by-step

**1. READ** — Load state from `state.json`. Know where you are: baseline, current best, history of all changes, consecutive failures.

**2. HYPOTHESIZE** — Form a specific, falsifiable hypothesis. Write it before making any change.

**3. EXECUTE** — Make exactly one change to the lever. Record the full before-state in the log.

**4. WAIT** — Let the metric stabilize. Do not measure early. For ASO this is 48–72 hours; for ads 24–48 hours; for content 6–24 hours.

**5. MEASURE** — Use the defined measurement method. Get the actual number.

**6. DECIDE** — Did the metric improve? Keep the change. Did it degrade? Revert immediately (see revert protocol below).

**7. LOG** — Write the result, delta, and learning to `log.md` and update `state.json`.

**8. REPEAT** — Form the next hypothesis informed by what you just learned.

---

### Hypothesis Quality

Each hypothesis should be informed by three things: what the previous iteration revealed, what competitor research shows is working, and what category benchmarks suggest is possible.

**Bad hypotheses** (too vague to learn from):
- "Change the keywords to better ones"
- "Try a different ad creative"
- "Post at a different time"

**Good hypotheses** (specific, testable, grounded):
- "Adding 'learn Persian' to the keyword field will improve ranking for that term from ~50 to <20, because it has high volume and our current title doesn't use it"
- "Replacing the current hero screenshot caption from 'Real conversations' to 'Speak Farsi in 30 days' will increase conversion rate, because the time-bound benefit is more motivating than a vague claim"
- "Shifting the ad target from 25–40 to 28–35 and excluding users with 'casual gaming' interest will lower CPI, because competitor ads that perform well on TikTok Creative Center target a narrower, more intentional learner"

---

### Revert Protocol

- **Revert immediately** on degradation — don't wait to "give it more time" unless the measurement was too early by design
- **Don't retry the same change** — if a hypothesis failed, log the learning and form a different one
- **Pause after 3 consecutive failures** — surface the situation to the user, ask whether to continue or reprioritize the lever entirely

---

## State Management

### Directory Structure

```
experiments/
  {type}-{date}/
    state.json    ← machine-readable state, updated every iteration
    log.md        ← human-readable history, append-only
```

Example: `experiments/aso-keywords-2025-04-08/`

### state.json Schema

```json
{
  "experiment_type": "aso-keywords",
  "metric": "keyword_ranking_position",
  "metric_target": "minimize",
  "lever": "app_store_keywords",
  "measurement_method": "aso_mcp_search_rankings",
  "experiment_duration_hours": 72,
  "status": "running",
  "baseline": {
    "metric_value": 45,
    "lever_state": "farsi learning, persian language, learn farsi",
    "measured_at": "2025-04-08T09:00:00Z"
  },
  "current": {
    "metric_value": 32,
    "lever_state": "learn persian, farsi for beginners, speak farsi, persian lessons",
    "measured_at": "2025-04-11T09:00:00Z"
  },
  "history": [
    {
      "iteration": 1,
      "hypothesis": "Adding 'learn persian' as first keyword will improve ranking from 45 to <35",
      "change": "Added 'learn persian' as leading keyword, removed 'farsi learning' (duplicate intent)",
      "change_diff": {
        "before": "farsi learning, persian language, learn farsi",
        "after": "learn persian, farsi for beginners, speak farsi, persian lessons"
      },
      "result": {
        "before": 45,
        "after": 32,
        "delta": -13,
        "kept": true
      },
      "learning": "High-volume 'learn persian' outperforms 'farsi learning' — persian variant has more English-speaker search volume",
      "measured_at": "2025-04-11T09:00:00Z"
    }
  ],
  "consecutive_failures": 0,
  "total_iterations": 1,
  "created_at": "2025-04-08T09:00:00Z",
  "last_updated": "2025-04-11T09:00:00Z"
}
```

**Status values:** `running` | `paused` | `completed` | `reverted`

### log.md Format

Append a new entry after every iteration. Never edit previous entries.

```markdown
## Iteration 1 — 2025-04-11

**Hypothesis:** Adding 'learn persian' as first keyword will improve ranking from 45 to <35

**Change:** Replaced keyword field with: `learn persian, farsi for beginners, speak farsi, persian lessons`

**Result:** Position 45 → 32 (delta: -13) ✓ KEPT

**Learning:** 'learn persian' has materially higher search volume among English speakers than 'farsi learning'. Persian-first framing outperforms Farsi-first for this audience.

---

## Iteration 2 — 2025-04-14

...
```

---

## Short-Cycle Experiments

For experiments where feedback arrives in hours: ad creatives, content posts, landing pages.

### Characteristics
- Run continuously within a session where possible
- Measurement intervals: 6–24 hours
- High iteration velocity — can complete 3–7 iterations in a week
- Use CronCreate to schedule measurement checks that resume automatically

### Setting Up Cron Checks

Use CronCreate for measurement intervals. Make each cron prompt fully self-contained — include the state file path and complete measurement instructions, because the cron runs in a fresh session with no context.

**Example cron patterns:**

| Use case | Cron pattern | Human timing |
|---|---|---|
| Ad performance check | `"0 */6 * * *"` | Every 6 hours |
| Content engagement check | `"17 * * * *"` | Every hour at :17 |
| Landing page conversion check | `"0 9 * * *"` | Daily at 9am |

**Example cron prompt (ad creative check):**

```
Read /Users/username/experiments/ad-creatives-2025-04-08/state.json.

This is an ongoing ad creative experiment. The metric is CPI (minimize). The current creative being tested is in state.json under current.lever_state.

Use computer-use to open Meta Ads Manager and check the CPI for the current ad creative. Record the CPI value.

Compare to the baseline CPI in state.json. If CPI has improved (gone down), update state.json current.metric_value and append a result entry to log.md. If CPI has degraded by more than 20% vs baseline, revert the creative to state.json baseline.lever_state and mark status as "reverted".

If the experiment has run for more than 72 hours with no improvement, mark status as "completed" and notify the user.
```

---

## Long-Cycle Experiments

For experiments where feedback arrives in days: ASO, organic content growth, referral loops.

### Characteristics
- One iteration per 48–168 hours
- Must persist state across sessions (cron runs in fresh context each time)
- Lower iteration velocity — plan for 4–8 weeks to move a metric meaningfully
- Cross-session resume requires explicit state detection

### Daily ASO Check Example

**Cron pattern:** `"23 9 * * *"` (9:23am daily)

**Example self-contained cron prompt:**

```
Read /Users/username/experiments/aso-keywords-2025-04-08/state.json.

This is an ongoing ASO keyword experiment. experiment_duration_hours is 72. Check the last_updated timestamp — if fewer than 72 hours have passed since the last iteration, do nothing and exit.

If 72+ hours have passed:
1. Use search_rankings MCP tool to check current ranking position for the primary keyword in current.lever_state
2. Record the position
3. Compare to current.metric_value in state.json
4. If position improved (number went down): update state.json current.metric_value and measured_at, increment total_iterations, reset consecutive_failures to 0, append result to log.md, then form a new hypothesis for the next change and execute it
5. If position degraded: revert lever to baseline.lever_state, increment consecutive_failures, append result to log.md
6. If consecutive_failures >= 3: set status to "paused", notify user that the experiment needs review

Update last_updated in state.json after every run.
```

### Cross-Session Resume

When entering a new session, detect and surface any active experiments:

1. Check for any `experiments/*/state.json` files with `"status": "running"` or `"status": "paused"`
2. If found, read the state and report to the user: experiment type, current metric vs baseline, number of iterations, last updated
3. Ask whether to continue, pause, or complete each active experiment before starting new work

**Example detection prompt** (add to session start or SKILL.md onboarding step):

```
Check if any files match experiments/*/state.json. For each one with status "running" or "paused", read it and summarize: experiment type, baseline metric, current metric, delta, total iterations, last updated, consecutive failures. Present these to the user before proceeding.
```

### 7-Day Cron Limit Warning

CronCreate jobs expire after 7 days. For long ASO experiments (4–8 weeks), the cron will expire before the experiment completes.

When creating a long-cycle cron:
- Note the expiry date in `state.json` under a `cron_expires_at` field
- Add a reminder in `log.md` to manually re-run the cron before that date
- The cron prompt itself should include: "If this is the final cron run before expiry, notify the user to recreate the cron to continue the experiment"

**Manual resume after cron expiry:**

```
Read experiments/{type}-{date}/state.json. The scheduled cron has expired. Resume the experiment: check the metric using the defined measurement_method, run one full loop iteration (MEASURE → DECIDE → LOG), then create a new cron with CronCreate using the same prompt pattern.
```

---

## Tool Priority

Use tools in this order. Go to the next level only if the preferred tool is unavailable.

| Priority | Tool | When to Use |
|---|---|---|
| 1st | **Direct MCP tools** | ASO data, any domain with a dedicated MCP server |
| 2nd | **Computer-use MCP** | App Store Connect, ad platforms, analytics dashboards, social media |
| 3rd | **File edits** | Updating state.json, log.md, any text-based lever |

### Specific Tools by Task

| Task | Tool |
|---|---|
| Check keyword ranking | `mcp__app-sprint-aso__search_rankings` |
| Get current keywords | `mcp__app-sprint-aso__get_app_keywords` |
| Add tracked keyword | `mcp__app-sprint-aso__add_keywords` |
| Research competitor keywords | `mcp__app-sprint-aso__search_app_store` |
| Update ad creative | Computer-use → Meta Ads Manager / TikTok Ads |
| Check CPI / ROAS | Computer-use → Ad platform dashboard |
| Check app store conversion rate | Computer-use → App Store Connect Analytics |
| Check social engagement | Computer-use → direct platform observation |
| Update landing page copy | File edit (HTML/MDX) or computer-use (CMS) |
| Update app store listing copy | Computer-use → App Store Connect |

---

## Constraints and Safety

### Budget Protection
- Never spend money (launch new ads, increase budgets, add spend) without explicit user approval
- Changes to creatives and targeting on existing campaigns are fine without approval
- If an experiment requires new budget to run, pause and ask first

### Revert Safety
- Before making any lever change, record the full current state in `state.json baseline` (first iteration) or `history[n].change_diff.before` (subsequent iterations)
- The before-state must be complete enough to restore exactly — not a summary, the actual value

### Auditability
- All computer-use actions that change live settings (ad creatives, app store listing, targeting) must be logged in `log.md` with: what was changed, what it was changed from, what it was changed to, and when
- Never make silent changes — if a revert happens automatically, log it

### Stopping Conditions

Stop the experiment and surface to user when any of these occur:

| Condition | Action |
|---|---|
| 3 consecutive failures | Set status `"paused"`, notify user, ask to continue or close |
| Diminishing returns | If last 3 iterations improved by <5% each, flag for review |
| User stop | Set status `"completed"`, write final summary to `log.md` |
| Cron expiry (no resume) | Set status `"paused"`, flag in next session via cross-session resume |
| Metric reaches target | Celebrate, set status `"completed"`, recommend next experiment to run |
