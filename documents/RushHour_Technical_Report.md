## RushHour

Technical report · 1 Dec 2026\
Engine 1.0.3 · prototype

Technical report · evidence-led

# RushHour: a restaurant-management learning game

How the native iPhone app, the 3D scene and the teammate simulation engine fit together, what was tested, and what is still unverified.

Working prototypeNot a validated training productEngine 1.0.3 (default)Screens captured 1 Dec 2026

**63/63**engine checks in one final serial run (v1.0.3)

**1,350**simulated campaigns in the strategic audit

**15**situations, each with its own mission

**112**days per season, October to January

**How to read this report.** Every number is labelled with its source and denominator. Screens marked historical or fixture are not the current layout. Items the brief did not verify are marked **Not verified**. Click the numbered circles on any screenshot to see what each callout means.

## 01Executive summary

RushHour is a four-month restaurant simulation for iPhone. Players pick one of 15 situations, read a forecast, plan staffing, stock, pricing and promotion, watch a fixed-camera 3D restaurant, and answer decisions that pause service. The goal is to practise operational trade-offs, where helping one goal puts another under pressure.

The prototype has a real portrait SwiftUI interface, a RealityKit scene, local saves and two engines: the original scripted game and a teammate-built JavaScript engine (version 1.0.3, the default) that runs through JavaScriptCore.

### Strongest evidence

63/63 checks passed in one final serial run of engine 1.0.3, plus an audit of 1,350 simulated campaigns.

### Material limits

Targets were tuned on the same simulations. No human playtest, no physical-device profiling, no VoiceOver review, no cloud sync.

### Open licence question

The teammate engine has no open-source licence implied. Its terms are uncertain.

**Scope boundary.** This report covers the iOS app and engine as supplied in the brief and the evidence packaged with release 1.0.3. It does not report learning outcomes, market demand, commercial readiness, device performance or model accuracy, and it does not treat simulated campaigns as people. Anything proposed for the future is labelled as a proposal.

## 02Problem and goals

Audiences and benefits below are hypotheses. No market research or learner study exists.

### Restaurant trade-offs the game models

**Staffing vs cash**

More hands cut waits but raise wages and fatigue effects.

**Stock vs cash**

Extra stock protects service but ties up cash and can spoil.

**Price vs demand**

A price change moves demand and margin in different directions.

**Promotion vs reserve**

Spending to attract guests reduces the buffer for bills.

### Intended audiences (hypotheses)

| Audience | Intended use | Status |
| --- | --- | --- |
| Classroom | Short, low-stakes season that makes cause and effect visible | Intended, not validated |
| Early operators | Rehearse staffing, stock and pricing before real money is involved | Intended, not validated |
| Facilitated discussion | Pause at decisions, compare options, read immediate effects | Intended, not validated |

### Original requirements and later owner decisions

**Original documents**

Fixed-angle view with sprites, a scripted baseline. Source: `docs/GAME_PLAN.md`.

**Owner decisions made later**

Native Swift, real 3D, portrait only, local save, no voice. Source: `docs/STATUS.md`.

Check the latest app files against historical documents wherever statements differ.

## 03Requirements and evolution

1. **Initial scope** Fixed-angle, sprite-based restaurant; scripted baseline game. `docs/GAME_PLAN.md`
2. **Owner decisions** Native Swift app, real 3D (RealityKit), portrait layout, local save, no voice. `docs/STATUS.md`
3. **Teammate engine arrives** Packages `rushhour-engine` to `rushhour-engine 4`; versions 1.0.0 to 1.0.3. `rushhour-engine 4/RELEASE-NOTES.md`
4. **Scenario-first missions** Version 1.0.3 adds strategic scenario mode and 15 scenario-specific objectives; teammate engine becomes the default.

### Scripted baseline vs teammate scenario mode

|  | Scripted baseline | Teammate engine 1.0.3 (default) |
| --- | --- | --- |
| Role | Original game | Active scenario simulation |
| Selectable | Yes, in Settings | Default |
| Saves | Own local namespace | Own local namespace |
| Decisions interrupt service | Not documented in the brief | Yes, possibly more than once |
| Hosted by | Native Swift (`ScriptedEngine`) | JavaScriptCore + JSON (`JavaScriptEngine`) |

## 04Product and screen guide

Pick a screen. Each entry gives purpose, inputs, outputs, state changes, information controls, a capture and failure cases.

**Capture status.** Fresh teammate-engine captures are still needed for the signed-in account, change-situation confirmation and final results. Their layouts are not drawn here.

## 05Annotated interface figures

Figures A and B are current captures. C to E are dated historical captures used only to show how components evolved.

### Tapping information is not selecting a choice

1. **Tap the info button.** Opens a focused explanation. No state changes.
2. **Read the immediate effects.** The engine computes exact effects on a copy of the current state.
3. **Select an option.** A separate action.
4. **Confirm the reply.** Commits it and service resumes.

**One captured state.** Emergency stock costs $416 now (cash $11,642 to $11,226) and adds 85 servings (255 to 340). Later events remain uncertain; no numeric random choice-effect range is implemented.

### Previous-month results are read-only

Completed months open from the four-month progress grid and show recorded values only. Later months stay pending. Choices from a month are replaced only through the separate, confirmed restart flow (section 10).

## 06Application architecture

SwiftUI on top, a native engine protocol underneath, two engines behind it. Diagrams are conceptual and drawn from the brief; verify names against `docs/INTEGRATION.md`.

```mermaid
flowchart TD
  UI["SwiftUI AppShellscreens and navigation"] --> AM["AppModelowns state, sends commands"]
  AM --> P{{"RushHourEngine protocol"}}
  P --> JS["JavaScriptEngineJavaScriptCore + JSONteammate engine 1.0.3"]
  P --> SC["ScriptedEngineoriginal game"]
  AM --> AR[("Local archiveversioned envelope")]
  AM --> RK["RealityKit scenefixed camera, decorative clock"]
```

### Command and state sequence

```mermaid
sequenceDiagram
  participant P as Player
  participant UI as SwiftUI
  participant M as AppModel
  participant E as Engine (JS bridge)
  participant S as Local archive
  P->>UI: tap a choice
  UI->>M: intent
  M->>E: command as JSON
  alt valid in current phase
    E-->>M: new state
    M->>S: save envelope
    M-->>UI: publish state
  else wrong phase or bad input
    E-->>M: error, state unchanged
    M-->>UI: show error
  end
  UI-->>P: updated screen
```

### Boundaries and error handling

| Boundary | Rule | Evidence |
| --- | --- | --- |
| App to engine | Only the engine protocol; JSON across the JavaScriptCore bridge | `docs/INTEGRATION.md` |
| Invalid commands | Wrong-phase or invalid-input commands are rejected; state unchanged | T07, T08 |
| Corrupt or legacy saves | Handled without crashing the engine | T18, S10 |
| Rendering | RealityKit reads state and never decides results | T01 determinism; design rule |
| Network | None needed for play; optional sign-in only | `docs/STATUS.md` |

## 07Simulation state and lifecycle

Select a phase. The engine, not the animation, moves between phases.

**State**

Phase, calendar position, cash, stock, staff, rating, popularity, commitments and history.

**Seed and RNG streams**

A seed starts independent random streams so one domain's draws do not shift another's.

**Deterministic replay**

Same seed, same state and same ordered inputs give the same result (T01). Bounded replay: S08.

**Carryovers**

Cash, stock, rating, popularity and obligations pass into the next month.

**Render timing.** RealityKit animates on its own clock. Frame rate cannot change a simulation result.

Sources: `RELEASE-NOTES.md`, `TEST-REPORT.txt` (T01, T07, T08, S08). Command names are in `docs/INTEGRATION.md`; not reproduced.

## 08Operations and economics

### Fixed settings stated in the brief

| Control | Range or options | Cost or effect |
| --- | --- | --- |
| Staffing level | 1 to 5 | Wages scale with level; fatigue matters |
| Training | On or off | $300, delayed effect |
| Stock level | Lean 85%, Standard 105%, Extra 135% | Share of baseline weekly demand |
| Backup supplier | On or off | $250 per month; 4% ingredient unit-cost premium when active |
| Menu price | -10% to +15% | Moves demand |
| Promotion | None, weekday deal, loyalty stamps, local ads | Budget $0 to $2,000 in $100 steps; modelled lift capped at $1,000 |
| Cash reserve | Amount | Protects discretionary spending only, not mandatory bills |

### Try the stock policy

Baseline weekly demand (servings, your own example)

Plain multiplication of the stated percentages. Not an engine output.

### Who moves what: ledger explorer

**Cash is not profit.** A purchase lowers cash at once and raises inventory. Profit is recognized as stock is used and as catering is earned. Real example from capture B: $416 spent now, cash $11,642 to $11,226.

### Exact outputs vs estimates

Exact engine outputs

Ledger entries, immediate effects of a decision on a copy of state, plan costs, seeded results.

Estimates

Plan preview (delivery risk, projected demand and stock), forecast demand vs capacity, and any note about future events.

Other mechanisms: demand variance with volatility (T10), staffing fatigue and waits (T16), delayed training, deliveries and spoilage, queues, rating and popularity, commitments and catering (T14). The displayed wait is a **season average**; no monthly wait is a public result.

## 09Scenario, scoring and decision example

Each of the 15 situations has its own starting conditions, goal thresholds and scoring components. Business health (cash, profit, rating) is separate from whether the mission criteria were met. A cash crisis caps the score. Scores are not comparable across scenarios with different weights.

**Tuned targets.** Targets were tuned using simulation results. Exact weights and thresholds: `RELEASE-NOTES.md` (not reproduced here).

### Worked example: weekend staffing

Variable volatility, seed 42, packaged 1.0.3 audit. One simulated run, not a general finding. Profit and overload use separate scales.

| Policy | Season profit | Overloaded Fri-Sun days | Margin | Objective (65% or less) |
| --- | --- | --- | --- | --- |
| Margin | $15,425 | 81.25% | not stated | Missed |
| Service | $7,076 | 56.25% | 7.18% | Met (both criteria) |

Source: `rushhour-engine 4/RELEASE-NOTES.md`. Do not infer that every seed behaves this way, or any causal effect.

## 10Persistence, accounts and recovery

**Local saves**

Guest and local progress live on the iPhone. A versioned app envelope wraps the engine's own serialization; files are replaced with a backup kept. Each engine has its own namespace. `docs/LOCAL_SAVES.md`, T18

**Accounts are separate**

Optional email-link sign-in works when configured; the owner reported sign-in, restore and sign-out in the simulator. Google and Apple need provider setup. No cloud sync or email one-time code is claimed.

### Checkpoint-based restart

Restarting an earlier month needs confirmation, keeps earlier completed months and replaces choices from the selected month onward. Progress is retained for completed months.

## 113D scene and asset provenance

A fixed-camera RealityKit scene shows the restaurant. Animated Kenney characters and furniture are converted to USDZ. Choreography is decorative: the scene is representative, not a per-customer simulation, and it needs no live camera rotation, model service or language model.

| Part | Origin | Rights note |
| --- | --- | --- |
| Food, furniture, mini characters | Kenney, converted to USDZ derivatives | CC0; keep the exact notices from `docs/LICENSES.md` |
| Interface | Original app UI | Project-owned |
| System frameworks | Apple (SwiftUI, RealityKit, JavaScriptCore) | Apple resources |
| Teammate engine | Teammate-authored JavaScript | No open-source licence implied; terms uncertain |

## 12Version comparison

**1.0.2 caveat.** The full serial run was 52/53 because T23 measured 8.66 ms against a \<5 ms limit. T23 passed on an isolated rerun. There was no single all-green full run. Earlier results are not tests of 1.0.3 and no timing is a phone benchmark.

## 13Testing methodology

This report catalogs tests rather than quoting a pass count. For each family it records purpose, fixture, assertion, result, environment, source and limitation. Three kinds of evidence stay separate:

Source-reported

Engine results packaged in `TEST-REPORT.txt` and release notes. Not re-run for this report.

Agent-run iOS checks

Simulator journeys recorded in `docs/SIMULATOR_QA.md`. Dates and simulator model: see that file.

Owner-reported

Email-link sign-in, offline, contrast and Reduce Motion observations.

**Reproduction record.** For any reproduced test, record environment, commit or version, input seed, policy, expected result, observed result and artifacts. Copy commands exactly from current project documentation; none is invented here.

## 14Engine tests and audit

### Test catalog explorer

| ID | Family | What it checks | Source status |
| --- | --- | --- | --- |

### 1.0.3 strategic audit explorer

**Campaign level**

718 met

632 not

718 / 1,350 = 53.2% (derived). Condition: every scenario target, positive recognized season profit, no negative month-end cash.

**Case level (situation × volatility × seed)**

132 with a success

3

132 / 135 = 97.8% (derived). Three sampled cases had no successful strategy.

- All 45 situation-volatility combinations had a success across seeds.
- Eight strategies led score at least once; none led every case.
- Separate: the 1.0.2 mission audit of 2,025 campaigns is not merged into these counts.

**Limits.** Targets were tuned using simulation results. This is sampled internal evidence: not 1,350 people, not independent validation, not market traction, not proof of universal balance. No holdout set exists.

Also reported: purity lint over 33 source files and 25 schema fixtures. Omitted or failed checks: T23 timing failed once in the 1.0.2 full run. Sources: `STRATEGIC-AUDIT.json`, `scripts/strategic-audit.mjs`.

## 15Native UI and integration tests

| Check | Type | Engine mode | Evidence |
| --- | --- | --- | --- |
| Simulator navigation, welcome to results | Agent-run | Teammate | `docs/SIMULATOR_QA.md`; results screen needs a fresh capture |
| Draft planning and preview | Agent-run | Teammate | Captures 09, 10, 11 |
| Info button vs selection | Agent-run | Teammate | Capture 12 (B) |
| Prior-month results read-only | Agent-run | Scripted fixture | Captures 06, 14 |
| Save and restore, change situation, restart | Agent-run | Both | `docs/LOCAL_SAVES.md`, capture 15 |
| Email-link sign-in, restore, sign-out | Owner-reported | Simulator | Owner statement |
| Offline, contrast, Reduce Motion | Owner-reported | n/a | Owner statement |
| VoiceOver, iOS 18 minimum, physical device | Not verified | n/a | Open gaps |

Date, simulator model and iOS version for each agent-run check are in `docs/SIMULATOR_QA.md`; that file was not independently read for this report.

## 16Quality, security and limitations

**Sign-in and storage**

Optional Supabase email sign-in, session in the keychain, progress stored locally. Developer entitlements are required for provider sign-in. No cloud sync.

**Unresolved**

Physical-device performance, memory and storage; a documented intermittent blank first simulator frame (deferred); iOS 18 and VoiceOver not independently verified; engine licence uncertainty.

The risk register in Appendix G lists each item with status, consequence and next check.

## 17Future roadmap and experiments

**Proposals only.** None of these is built. Deterministic game rules stay unchanged unless explicitly redesigned.

## 18Conclusion

**Achieved:** a working portrait iPhone prototype with a real 3D scene, 15 situations, local saves, two engines, immediate decision previews, and a documented engine suite (63/63 in one final 1.0.3 run) with a 1,350-campaign simulated audit.

**Boundaries:** no human playtest or learning evidence, no physical-device profiling, no VoiceOver or minimum-iOS review, no cloud sync, Google and Apple sign-in not configured, and the teammate engine licence is unresolved. Everything marked proposed remains a proposal.

## Appendices

### A. Architecture at a glance

**UI**

SwiftUI AppShell

**State**

AppModel

**Engines**

JavaScriptEngine / ScriptedEngine

**Side**

RealityKit, local archive

### B. Glossary

| Term | Meaning |
| --- | --- |

### C. Version matrix

| Version | Full record | Feature | Caveat |
| --- | --- | --- | --- |
| 1.0.0 | 35/35 | Ledger, inventory, validated V1 | Pre-dates guidance and missions |
| 1.0.1 | 43/43 | Guidance, exact immediate previews | Not a test of 1.0.3 |
| 1.0.2 | 52/53; T23 passed alone | Mission assessment | 8.66 ms vs \<5 ms; no all-green run |
| 1.0.3 | 63/63 | Strategic scenario mode | Audit is simulation only |

### D. Test traceability

See the explorer in section 14: T01-T23, R01-R08, G01-G08, M01-M10, S01-S10 and four smoke checks (23 + 8 + 8 + 10 + 10 + 4 = 63).

### E. Source and asset register

| Item | Location (relative to APP) |
| --- | --- |
| Release notes, test report | `rushhour-engine 4/RELEASE-NOTES.md`, `TEST-REPORT.txt` |
| Strategic audit | `rushhour-engine 4/STRATEGIC-AUDIT.json`, `scripts/strategic-audit.mjs` |
| Status, integration, build | `docs/STATUS.md`, `INTEGRATION.md`, `NATIVE_BUILD.md` |
| Saves, QA | `docs/LOCAL_SAVES.md`, `SIMULATOR_QA.md` |
| Licences and notices | `docs/LICENSES.md` |
| Change records | `docs/changes/2026-12-01-004.json` to `-005.json` |
| Initial scope | `docs/GAME_PLAN.md` |
| Prior packages | `rushhour-engine`, `rushhour-engine 2`, `rushhour-engine 3` |
| Reference deck | `RushHour_Updated_Screenshots.pptx` (parent folder) |

These files were named in the brief; their contents were not re-read for this report.

### F. Scenario catalog

Fifteen situations in five categories. Only the entries visible in supplied captures are listed; the rest are **Not verified** here.

| Category (as shown) | Situation (as shown) |
| --- | --- |
| Supply and inventory | Your main supplier is unreliable · You have too much aging stock · You rely on one supplier |
| Promotion and demand | Weekdays are too quiet · Customers wait for discounts · Great food, but few people know you |
| Staffing and capacity | Your kitchen struggles at busy times · (more below the visible part of the list) |
| Two more categories, eight more situations | Not visible in supplied captures. The audit also covers a weekend-staffing scenario. |

### G. Risk register

| Risk | Status | Consequence | Next check |
| --- | --- | --- | --- |

### H. Reproducibility checklist

RushHour technical report · generated 1 Dec 2026 from the supplied brief and screenshots. Not a validation report.