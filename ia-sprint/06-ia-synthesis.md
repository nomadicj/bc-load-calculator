# Unified Information Architecture
## BC Residential Electrical Load Calculator (2024 BCEC, CSA C22.1-26)

**Sprint deliverable — Task #6**
**Owner:** sprint-synthesizer
**Status:** Final hand-off artifact for visual design + engineering
**Synthesizes:** `01-user-journey-maps.md` · `02-mental-models-and-vocabulary.md` · `03-renovation-scenario-entry-points.md` · `04-information-hierarchy-and-content-structure.md` · `05-progressive-disclosure-architecture.md`

> This document supersedes the individual sprint deliverables for hand-off purposes. Where this document differs from an upstream deliverable, **this document is the source of truth.** The upstream documents are preserved as the rationale and detail layer.

---

## 1. IA Thesis

> **One calculation engine, two front doors, four disclosure layers, one verdict.**
> Every architectural decision in this tool resolves the electrician/homeowner tension the same way: by treating audience as a *render concern*, never a data concern. A single Section 8 calculation engine produces a single persisted record; that record is surfaced through two paired modes — **Guided** (for the homeowner who needs a verdict) and **Expert** (for the electrician who needs a stamped worksheet) — which differ only in *language, density, and what is collapsed by default*. The PDF export is identical regardless of which mode authored it. This makes the homeowner's confidence and the electrician's defensibility two views of the same truth, and lets a homeowner walk into an electrician's office with a permit-ready document the electrician will recognize immediately.

The four corollaries that fall out of this thesis and bind every section below:

1. **The verdict is the product.** Every screen exists to feed a trustworthy verdict. The verdict's line 1 answers the homeowner's literal question ("can I do my renovation?") in plain language; the electrician's defensible math is one tap below it.
2. **Mode is a single switch, not two.** Audience language and interaction density flip together. There is no "Guided + technical labels" or "Expert + plain language" — those are configuration noise we explicitly reject.
3. **All persisted data is mode-agnostic.** A user can flip modes mid-flow without losing a value. Only labels and density change.
4. **Defaults show their work.** Every code-default value is expandable to its source; every conservative assumption made on the user's behalf is surfaced on the verdict screen and is one tap to revise.

---

## 2. The Two Front Doors

The tool has two parallel ingress paths. Both lead to the same calculation engine, the same persisted record, and the same exportable PDF. They differ only in what the user sees from the moment they arrive.

### 2.1 At-a-glance

| | **Guided (Homeowner door)** | **Expert (Electrician door)** |
|---|---|---|
| **First screen** | Six scenario tiles ("What are you renovating?") + textual fast-path for electricians | "Start a blank Section 8 calc" CTA + scenario tag (optional) |
| **Interaction pattern** | Wizard, one section per screen, numbered progress, plain-language headlines | Single scrollable page, all sections inline, real-time recalculation, sticky live-verdict panel |
| **Labels** | Bridge labels per Task #2 — homeowner-readable noun phrases; rule numbers hidden | Technical labels with rule citations inline |
| **Defaults** | Pre-filled from BC-typical profile; "I don't know" is a first-class answer on every input | Code-default values cited inline; per-row toggle between "code default" and "measured/nameplate" |
| **What's open by default** | Layer 0 only (verdict + non-suppressible notices); L1/L2 collapsed under labeled affordances | Layer 0 + L1 + L2 visible; L3 one click per row, or via "Show all citations" toggle |
| **Help affordances** | Inline tooltips, "where to find this" photo guides, plain-language modals on tap of "?" | Citation chips that open rule excerpts in a drawer; audit trail of overrides |
| **Verdict framing** | Sentence form: "✅ Your 200 A service can handle this renovation." | Numeric headline: "Calculated 142.3 A → recommended 200 A. Single dwelling — 8-200(1)." |
| **Export CTAs** | "Download a summary you can send to your electrician" + "Find a licensed contractor" (when ⚠/❌) | "Export Section 8 worksheet" + JSON export + "Export client summary" |

### 2.2 What each user *never* sees in their default mode

| **Guided users never see (in Guided mode)** | **Expert users never see (in Expert mode)** |
|---|---|
| Rule numbers as labels (only as receipt-style chips inside expand-on-demand help) | The scenario-tile picker (electricians enter via the blank-Section-8 fast-path; scenario is an optional tag) |
| "Ampacity", "demand factor", "connected load", "calculated load", "kVA", "single line diagram" (forbidden-list per Task #2 §4.3 — enforced as a build-time check on Guided-mode copy) | "I don't know" wrappers and photo-guide helpers (these only appear on Guided fields) |
| The technical worksheet table inline — it's collapsed under "See the breakdown" | The bathtub metaphor and other plain-language analogies — Expert help uses code-clause language |
| Override controls for code defaults — these are Expert-only | Conservative-direction P3 defaults — Expert users enter the values themselves |
| Conductor sizing details (only a summary line — "your electrician will run 2/0 copper") | Wizard step-gating — every section is reachable at all times |

### 2.3 Where the two paths converge

There are exactly four convergence points. These are the elements that look identical in both modes (modulo label vocabulary):

1. **The mode toggle** — top-right on every screen, non-destructive, sticky-remembers user preference per device.
2. **The verdict line** — same status (✅/⚠/❌), same calculated number, same recommended service size. Only the framing prose differs.
3. **The PDF export** — always renders L0+L1+L2+L3 at full Expert density, regardless of authoring mode. This is the trust contract that lets a Guided-mode homeowner walk into an electrician's office with a permit-ready document.
4. **The mandatory regulatory notice block** — EVSE TSBC enforcement, AHJ variation, professional responsibility, code edition, and (when triggered) the 400 A restriction. Non-suppressible in both modes and in the PDF.

### 2.4 Mode-toggle rules (source of truth for engineering)

- **Single switch, both axes.** Toggling mode flips language *and* interaction density simultaneously. No partial flips.
- **Sticky per device, never per project.** A returning electrician lands in Expert; a returning homeowner lands in Guided. A saved project re-opens in its last-used mode but the toggle is one tap away and non-destructive.
- **Always visible.** Top-right on desktop, in the hamburger header on mobile. Layer 0 element.
- **Cursor-preserving.** Switching modes mid-flow lands the user at the closest equivalent section in the other mode. No re-entry, no data loss, no recalculation.
- **First-flip explainer.** The first time a user toggles from Guided to Expert in a session, a one-time hint surfaces: "What changes in Expert mode" (1 sentence, dismissible).

---

## 3. Renovation Scenario Architecture

The scenario picker is the only screen in the tool where the user is allowed to be approximately right. Every other input is precise; this one is forgiving, because the branching logic and the calc-type transition system correct the guess.

### 3.1 Scenario taxonomy (condensed)

Twenty scenarios in five clusters. The picker surfaces six tiles + an electrician fast-path; the remaining fourteen are reached through "Something else" or through the diagnostic D4 flow.

| Cluster | What the user is deciding | Scenarios (canonical IDs) | Primary calc type |
|---|---|---|---|
| **A — Single new load** | "Will my service take *this one thing*?" | A1 EV charger · A2 Hot tub/pool · A3 Heat pump · A4 Range conversion · A5 Tankless water heater · A6 Workshop subpanel | Rule 8-200(1) |
| **B — Adding a dwelling unit** | "I'm splitting/expanding the home" | B1 Secondary suite · B2 Garden/laneway suite · B3 Lock-off unit | Rule 8-200(2) — row housing |
| **C — Resizing the service** | "What size service do I need?" | C1 100→200 A · C2 200→320/400 A · C3 60→100/200 A · C4 Right-size for future | Rule 8-200(1) full recalc, optional 8-106(8) parallel |
| **D — Whole-project / unknown** | "I don't know what calc I need" | D1 Major renovation · D2 New SFD · D3 New row/multi-unit · D4 "City told me" diagnostic | Routed via diagnostic |
| **E — Professional fast-path** | "I know exactly what I'm doing" | E1 FSR permit submission · E2 FSR amend saved · E3 FSR blank Section 8 | FSR-selected |

### 3.2 Landing-page tile inventory

Six homeowner tiles (visual, equal weight, with icons) + one textual electrician fast-path:

```
┌──────────────────────────┐ ┌──────────────────────────┐
│ 🔌 Add an EV charger     │ │ 🛁 Add a hot tub or pool │
└──────────────────────────┘ └──────────────────────────┘
┌──────────────────────────┐ ┌──────────────────────────┐
│ 🏠 Add a basement suite  │ │ ⚡ Upgrade my panel      │
└──────────────────────────┘ └──────────────────────────┘
┌──────────────────────────┐ ┌──────────────────────────┐
│ 🧱 Big reno / new build  │ │ 📄 City asked for a load │
│                          │ │    calc — not sure why   │
└──────────────────────────┘ └──────────────────────────┘
─────────────────────────────────────────────────────────
  I'm a licensed electrician → Start a blank Section 8
─────────────────────────────────────────────────────────
```

**IA decisions on the picker (resolved during synthesis):**

- **Equal visual weight across the four homeowner-volume scenarios.** EV charger, hot tub, suite, panel upgrade are treated as peer tiles. The journey maps showed hot-tub buyers feeling marginalized when EVs dominate the framing; the IA refuses that hierarchy.
- **The diagnostic D4 tile ("City told me") is first-class, not a fallback link.** It is the most ambiguous front door and the highest-volume "I don't know what I'm doing" entry point. Hiding it behind "Something else" would lose those users.
- **The electrician path is a textual fast-path, not a seventh tile.** A tile would tilt the visual hierarchy toward FSRs (the wrong default — Guided is the default mode) and dilute the homeowner-facing scenarios. Flagged as testable; see §10 OQ-5.

### 3.3 Routing logic — decision tree

The picker selects a `scenario_id`, which the router maps to a `calc_type`, a defaults profile, and a question-flow profile. The user never sees `calc_type` as a primary label.

```
                  ┌────────────────────────────────────────┐
                  │  USER PICKS A TILE                     │
                  └─────────────────────┬──────────────────┘
                                        │
        ┌───────────────────────────────┼───────────────────────────────┐
        │                               │                               │
        ▼                               ▼                               ▼
  ┌───────────┐                  ┌──────────────┐                ┌─────────────┐
  │ Cluster A │                  │  Cluster B   │                │  Cluster C  │
  │ (single   │                  │  (dwelling   │                │  (service   │
  │  load)    │                  │   unit)      │                │   resize)   │
  └─────┬─────┘                  └──────┬───────┘                └──────┬──────┘
        │                               │                               │
        │ Q: "Detached, or               │                               │ Q: "Detached
        │  with a suite?"                │                               │  + suite?"
        │  │                             │                               │  │
        │  ├── no suite                  │                               │  ├── no suite
        │  │   ▼                         │                               │  │   ▼
        │  │  ┌──────────────┐           │                               │  │  Offer R2
        │  │  │ Rule 8-200(1)│◄──────────┼───────────────────────────────┼──┘  demonstrated
        │  │  │ Single dwelling          │                               │     load (if
        │  │  └──────────────┘           │                               │     12 mo BCH)
        │  │                             │                               │
        │  └── suite present             │                               │
        │      ▼                         ▼                               │
        │   ┌──────────────────────────────┐                             │
        │   │  R1: Suite ⇒ row housing     │                             │
        │   │  CALC-TYPE TRANSITION BANNER │◄────────────────────────────┘
        │   │  Rule 8-200(2)               │   (also fires if Q reveals
        │   │  Tiered demand factors       │    suite mid-flow in C)
        │   └──────────────────────────────┘
        │
        ▼
  ┌──────────────────────────────────────────────────────────┐
  │  CLUSTER D — diagnostic                                  │
  │  D4 "City told me":                                      │
  │   Q: "What's the renovation about?"                      │
  │    → EV charger ────────────────────► A1                 │
  │    → Hot tub ───────────────────────► A2                 │
  │    → Suite ─────────────────────────► B1                 │
  │    → Panel upgrade ─────────────────► C1                 │
  │    → Big reno ──────────────────────► D1                 │
  │    → New build ─────────────────────► D2/D3              │
  │    → Honestly don't know            → Follow-up Q × 2,   │
  │                                       then default to D1 │
  │                                       full Section 8     │
  └──────────────────────────────────────────────────────────┘
```

### 3.4 The two routing rules (load-bearing)

> **R1 — Suite ⇒ row housing.**
> Any scenario that introduces a second dwelling unit (kitchen + bath + dedicated entry) on the same service routes to **Rule 8-200(2)**. This includes B1, B2, B3 (when the lock-off qualifies), and any A/C/D scenario where a "yes, I have a suite" answer surfaces during branching. When R1 fires from a non-suite scenario, the **calc-type transition banner** (see §3.6) is mandatory.

> **R2 — Demonstrated load is only available to detached SFD without a suite.**
> Rule 8-106(8) is offered as a parallel column on the verdict screen *only* when: (a) the dwelling is detached, (b) no suite exists, and (c) the user opts in by indicating they have 12 months of BC Hydro history. In every other case, the demonstrated-load offer is **suppressed** — not shown disabled. Showing a path the user cannot take is worse than hiding it.

### 3.5 Top-5 scenarios — key branching questions

The branching for each scenario is a 7–9 question conversation in Guided mode (3–5 in Expert with most fields pre-collapsed). The full sequences live in Task #3 §3.1–3.5; here are the load-bearing questions that drive routing.

| Scenario | Critical routing question | Why it matters | "I don't know" path |
|---|---|---|---|
| **A1 — EV charger** | Q2: "What kind of home is this?" — detached / detached-with-suite / row housing / not sure | Suite-vs-no-suite triage drives Rule 8-200(1) vs (2) | "Other / not sure" → follow-up: "Is there a second kitchen and bathroom anywhere in the building?" |
| **A1 — EV charger** | Q8 (conditional): "Do you happen to have a year of BC Hydro bills handy?" | Offers Rule 8-106(8) parallel column. Phrased "do you happen to" so absence is unembarrassing | Skip → demonstrated-load column omitted silently |
| **B1 — Secondary suite** | Q3: "Where will the suite live?" — basement / garden-laneway / floor of existing / lock-off | Sub-routes B1/B2/B3. Lock-off (B3) gets a follow-up "Does it have its own kitchen AND bathroom?" to decide whether it's a dwelling unit | Each option has a one-line description; lock-off follow-up has its own helper |
| **A2 — Hot tub/pool** | Q7: "Tell us about the hot tub" — picker / manual / "haven't picked one — use typical 40 A" | Without this the EVSE-style continuous-load uplift can't be applied | Default to typical 40 A spa; PDF caveats the assumption |
| **C1 — Service upgrade** | Q4: "Why are you upgrading?" (multi-select) — electrician recommended / EV / heat pump / suite / hot tub / future / insurance / just want to know | "Electrician recommended" branches into second-opinion framing; multi-select reflects reality that most upgrades have 2–3 drivers | "I just want to know" is the catch-all; verdict shows multi-tier comparison regardless |
| **C1 — Service upgrade** | Q8: Two-column "Adding now / Maybe in 5 years" | Future-loads section is unique to C1; the user is sizing, not verifying | Both columns can be empty; verdict notes "no future loads added" |
| **D4 — City told me** | Q1: "What's the renovation about?" — six scenario re-routes + "Honestly don't know" | The diagnostic's whole job is to route. Most users self-classify in Q1 | "Honestly don't know" → up to 2 follow-ups, then default to D1 full Section 8 wizard |

### 3.6 The calc-type transition banner — the single most dangerous moment in the IA

When a non-suite scenario (A1, A2, A3, A4, A5, A6, C1, C2, C3, C4, D1) reveals a suite mid-flow, the calculation type silently shifts from Rule 8-200(1) to Rule 8-200(2). Per Task #1 §E commitment 3 and Task #4 §4.4, this is the highest-stakes UI moment in the tool. The IA enforces three behaviours:

1. **Visible.** Banner that the user must acknowledge before continuing (Guided mode); inline non-modal in Expert mode (Dave doesn't need a forced acknowledgement).
2. **Reversible.** One-tap "Revert" undoes the input that triggered the transition.
3. **Auditable.** Recorded in the `assumptions[]` state and surfaces as a note in PDF Section A so the AHJ reviewer sees the transition was deliberate.

Same component, two renderings:

```
┌─────────────────────────────────────────────────────────────────────┐
│  ⓘ  Your calculation just changed.                                  │
│                                                                     │
│  GUIDED (homeowner):                                                │
│    "Because you added a basement suite, your home is now treated    │
│     as a multi-unit building. The math discounts things             │
│     differently. We've adjusted automatically."                     │
│                                                                     │
│  EXPERT (electrician):                                              │
│    "Calc type switched: single dwelling → row-housing tiers per     │
│     Rule 8-202(2). Tiered demand factors active."                   │
│                                                                     │
│  [ What changed? ]   [ Revert ]                                     │
└─────────────────────────────────────────────────────────────────────┘
```

The other two transition triggers — demonstrated-load eligibility detected, and existing service determined inadequate — use the same component shape with mode-appropriate copy (see Task #4 §3.5 transition labels).

---

## 4. Mental Model + Vocabulary Guide

### 4.1 The mental model gap, summarized

**The electrician's model — "a regulated arithmetic exercise that produces a defensible number I can stamp."** A licensed FSR already knows the answer within ±20 A before they walk into the home; the calculation exists to *justify* that intuition to Technical Safety BC and the AHJ, *document* the assumptions in audit-survivable form, and *discharge their liability* with their FSR number on the line. Mentally they model the home as a stack of code-defined load buckets (basic load, range, heating with demand factor, water heating, other ≥1500 W, EVSE at 100%), summed to a calculated load in kW and compared to service ampacity. Their trust signals are rule citations, transparent intermediate math, defaults that can be overridden, and predictable round-tripping when a saved calc is re-opened.

**The homeowner's model — "I want to do this renovation. Tell me if my house can handle it, and if not, what it costs to make it handle it."** The homeowner does not conceptualize a load calculation as a calculation. They conceptualize it as a **gatekeeping verdict**: yes / no / yes-with-an-upgrade. The number itself is opaque; what they want is a *decision*. The unconscious metaphor is a bathtub — panel size is the tub, appliances are taps, headroom is the room before overflow, the new EV is another tap. They think in rooms and things ("electric stove, dryer, gas furnace, want to add a hot tub"), and they usually arrive having already made the purchase decision their electrician told them needed a load calc.

### 4.2 The dual-label rule

> **Plain language is the headline. Code language is the receipt.**

Every input, output, and section heading carries the same `field_key` but renders one of two labels at a time based on mode. The render rules are:

1. **Guided labels** lead with the plain-language form (Task #2 column 4), avoid jargon, prefer second-person framing ("your", "you") on inputs, and never include rule citations as labels.
2. **Expert labels** lead with the technical form, always include the rule citation when one applies, may include units inline.
3. **No Guided label exceeds 40 characters** (mobile-first PWA constraint).
4. **Mode flip is a render concern, never a data concern.** The persisted record is mode-agnostic.
5. **Forbidden in Guided mode** (enforced as a build-time check): "ampacity", "demand factor", "connected load", "calculated load", "service entrance conductors", "Rule 8-XXX" as a label, "kVA", "single line diagram".

### 4.3 Top-10 label pairs (the load-bearing ones)

Distilled from Task #2's 30-entry vocabulary table. These are the labels that appear most frequently and carry the most user-comprehension weight.

| # | Field key | Guided (Homeowner) | Expert (Electrician) | Notes |
|---|---|---|---|---|
| 1 | `dwelling.existing_service.A` | What's your panel size? | Existing service ampacity (A) | Most-touched routing input |
| 2 | `calc.subtotal.a` | Total amps your home would draw at peak | Calculated load (A) | The "answer" number |
| 3 | `calc.requiredAmpacity` | Smallest panel that's safe | Minimum required ampacity (A) | The pass/fail driver |
| 4 | `calc.headroom_a` | Capacity remaining on your service | Available service capacity (A) | The reassurance number |
| 5 | `calc.demandFactor.heating` | Heating discount applied | Heating demand factor (Rule 62-118) | Most-asked-about demand factor |
| 6 | `loads.evse` | EV charger | EVSE — Rule 8-202(3)(d) [TSBC] | The most pedagogically loaded label in the tool |
| 7 | `loads.spaceHeat.connected_kw` | All your electric heat added up | Total connected heating (kW) | High-magnitude line on most BC calcs |
| 8 | `result.serviceSize` | Panel size we recommend | Recommended service size | Layer 1 of the verdict cake |
| 9 | `demonstrated.history_kwh` | Last year's electricity use (from BC Hydro bills) | 12-month utility history (kWh) — Rule 8-106(11) | Gate for the demonstrated-load parallel column |
| 10 | `transition.suite` | Adding a suite changes how we count things — your home is now treated as a multi-unit building | Calc type switched: single dwelling → row-housing tiers per Rule 8-202(2) | The single most dangerous label in the tool |

### 4.4 The rule for "when to show which label"

Three render contexts; each picks the label using the same rule:

1. **In Guided mode**: render `primary_label_guided`. If the homeowner needs a foothold to the technical term (e.g., on the verdict's secondary panel headings on a shared screen), use Pattern A from Task #2 §4.2 — homeowner-first noun phrase with the electrician term in parentheses. Field-level labels never get the parenthetical; that's reserved for section headings.
2. **In Expert mode**: render `primary_label_expert`. Always include the rule citation chip when one applies. Plain forms are never shown.
3. **In the PDF**: always render the Expert label set. The PDF is the audit-bearing artifact; it speaks the regulator's language.

There is **no third mode** for "plain language with rule numbers" or "technical labels in plain prose". Those configurations were considered and rejected as noise.

---

## 5. Full Sitemap

Marker key: **[G]** Guided only · **[E]** Expert only · **[B]** Both.

```
ROOT
├── 0. Splash / Offline status [B]
│       PWA boot, offline indicator, last-sync time, "open last project"
│
├── 1. Landing / Home [B]
│     ├── 1.1 Homeowner hero — "Find out if your home can handle [renovation]" [G]
│     ├── 1.2 Electrician shortcut — "Start a blank Section 8 calc" [E]
│     ├── 1.3 Mode toggle (Guided ⇄ Expert) [B]
│     ├── 1.4 Resume saved project [B]
│     └── 1.5 First-run welcome / one-time mode picker [B]
│
├── 2. Scenario selection — "What are you renovating?" [G primary, E optional]
│     ├── 2.1 Six scenario tiles [G]
│     │     • Add an EV charger        (A1)
│     │     • Add a hot tub or pool    (A2)
│     │     • Add a basement suite     (B1)
│     │     • Upgrade my panel         (C1)
│     │     • Big reno / new build     (D1/D2)
│     │     • City asked for a load    (D4 diagnostic)
│     ├── 2.2 "Something else" — exposes the long-tail scenarios [G]
│     ├── 2.3 Blank Section 8 / new project [E]
│     └── 2.4 Switch into / out of scenario after start [E]
│
├── 3. Project setup [B]
│     ├── 3.1 Project nickname (Guided) / Project name (Expert)
│     ├── 3.2 Site address (postcode autofill, offline cache)
│     ├── 3.3 Applicant & permit block [G collapsed, E expanded]
│     │       Name, FSR #, contractor, AHJ, permit #, calc date
│     ├── 3.4 Calculation type chip — auto-selected, editable
│     │       (Single dwelling / Single + suite / Row housing / Demonstrated load)
│     └── 3.5 Code edition footer (CSA C22.1-26, locked)
│
├── 4. Home profile / Dwelling configuration [B]
│     ├── 4.1 Dwelling type (detached / detached + suite / duplex / triplex / row / new build)
│     ├── 4.2 Heated floor area per unit (sq ft ↔ m² toggle)
│     ├── 4.3 Number of units (row housing only)
│     ├── 4.4 Existing service size (panel size today)
│     ├── 4.5 Demonstrated-load eligibility check [B] (suppressed when R2 not met)
│     └── 4.6 Calc-type transition banner (when suite revealed mid-flow) [B]
│
├── 5. Load entry [B]
│     │   Guided: 8 wizard steps, one section at a time.
│     │   Expert: single scroll, all sections visible.
│     ├── 5.1 Existing-loads block [B]
│     │     ├── 5.1.a Basic load (auto from floor area)
│     │     ├── 5.1.b Electric range / cooktop
│     │     ├── 5.1.c Clothes dryer
│     │     ├── 5.1.d Water heater
│     │     ├── 5.1.e Space heating + A/C interlock
│     │     ├── 5.1.f Cooling / A/C
│     │     └── 5.1.g Other large loads (>1500 W)
│     ├── 5.2 New (renovation) loads block [B]
│     │     ├── 5.2.a EVSE — with shared 100%-explainer module
│     │     ├── 5.2.b Hot tub / pool / spa — product picker [G] / numeric [E]
│     │     └── 5.2.c Other new loads
│     ├── 5.3 Per-unit load entry (when suite/row-housing) [B]
│     │       Labels: "Main home" / "Suite" [G]; "Unit 1" / "Unit 2" [E]
│     └── 5.4 Future / planning-ahead loads [B, scenario-gated to C1]
│
├── 6. Verdict / Results [B]    (see §7 for full layer cake)
│     ├── 6.1 Verdict line (✅ / ⚠ / ❌)
│     ├── 6.2 "What matters next" priority-queue slot
│     ├── 6.3 Key numbers (calculated load, service used %, headroom, recommended size)
│     ├── 6.4 Multi-tier service-size comparison [B; prominent in C1]
│     ├── 6.5 Assumptions ribbon (P3 conservative defaults made silently)
│     ├── 6.6 Warnings block (EVSE TSBC, 400A, AHJ, professional resp.)
│     ├── 6.7 "Show the math" entry point → 7. [G collapsed, E inline]
│     └── 6.8 Hand-off CTAs (Export / Save & share / Send to electrician)
│
├── 7. Detailed calculation breakdown [E inline, G expand-on-demand]
│     ├── 7.1 Load-by-load table with demand factors and rule citations
│     ├── 7.2 Per-unit subtotals (suite/row-housing)
│     ├── 7.3 Demand factor application steps
│     ├── 7.4 Conversion math (W → kW → A @ 240 V)
│     └── 7.5 Rule citation index (jump to text)
│
├── 8. Conductor sizing [G summary line, E full]
│     ├── 8.1 Recommended copper conductor
│     ├── 8.2 Recommended aluminum conductor
│     ├── 8.3 Ampacity table reference (Table 2 / Table 4) [E]
│     └── 8.4 Derating notes (insulation, raceway, temperature) [E]
│
├── 9. Hand-off / Export [B]
│     ├── 9.1 PDF preview — 8 required sections A–H
│     ├── 9.2 Sections A–H completeness checklist (mandatory)
│     ├── 9.3 Mandatory regulatory notices preview block
│     ├── 9.4 FSR identity & signature block [E primary]
│     ├── 9.5 Homeowner-friendly summary PDF (parallel export) [G]
│     ├── 9.6 "Send to your electrician" share link [G]
│     ├── 9.7 Find-an-electrician CTA (when verdict ⚠ or ❌) [G]
│     ├── 9.8 Download / Print / Email-to-AHJ (queues offline)
│     └── 9.9 JSON export (for reopening in other tools) [E]
│
├── 10. Saved projects [B]
│     ├── 10.1 Project list (nickname, address, date, status, mode last used)
│     ├── 10.2 Duplicate / rename / delete
│     └── 10.3 Filter by scenario / AHJ
│
├── 11. Account & settings [B]
│     ├── 11.1 Profile (FSR #, contractor info, default AHJ) [E primary]
│     ├── 11.2 Mode preference (default Guided / Expert)
│     ├── 11.3 Units (sq ft ↔ m², °C ↔ °F) [G]
│     ├── 11.4 Code edition (CSA C22.1-26, editable for legacy)
│     ├── 11.5 Offline sync / storage usage
│     └── 11.6 Sign out / Delete data
│
└── 12. Help & explain [B]    (delivered contextually; this is the index)
      ├── 12.1 Concept index (demand factor, ampacity, EVSE, etc.)
      ├── 12.2 Rule reference index — jump from any citation
      ├── 12.3 Glossary (bridge-label table from Task #2)
      ├── 12.4 BC-specific notices (EVSE TSBC, 400A, AHJ variation)
      ├── 12.5 "Where to find this" library — photos for nameplate locations [G]
      ├── 12.6 Common-product picker library (EVSE / hot tub / range) [G]
      └── 12.7 About / version / offline status
```

---

## 6. Content Hierarchy — Six Key Screens

Per-screen content priority. Levels are:

- **P1** — always visible above the fold, no interaction
- **P2** — visible without interaction but below the fold or in a side panel
- **P3** — one interaction away (expand, tap, hover)
- **P4** — hidden until requested (modal, drawer, help layer)

> The P1–P4 per-screen hierarchy maps onto the system-wide L0–L3 disclosure model from §7 — P1 ≈ L0, P2/P3 ≈ L1/L2, P4 ≈ L3. The two systems operate at different scales: P1–P4 governs *what's on this screen*; L0–L3 governs *how deep the user has drilled across the whole tool*. They are consistent, not redundant.

### 6.1 Scenario selection

| Level | Content |
|---|---|
| **P1** | Heading: "What are you renovating?" [G] / "New project — select calculation type" [E] · Six scenario tiles (EV charger · Hot tub/pool · Suite · Panel upgrade · Big reno/new build · City told me) · Mode toggle (top-right) |
| **P2** | "Something else" affordance · "Resume saved project" link · For Expert: prominent "Start a blank Section 8" card · Footer: code edition stamp |
| **P3** | Per-tile micro-framing on hover/tap: 1-sentence "what this means for you" copy from Task #3 §5 · D4 diagnostic preview |
| **P4** | Help modal: "Why does this matter?" — explains scenarios route to different CEC calculation paths and pre-configure smart defaults · Long-tail scenario list (A3–A6, B2/B3, C2/C3, etc.) reached via "Something else" |

### 6.2 Project setup

| Level | Content |
|---|---|
| **P1** | Site address (postcode autofill) · Project nickname/name · Calculation date (defaults today) |
| **P2** | AHJ (auto-suggested from postcode) · Permit # (optional) · Calculation type chip (auto-selected, editable, e.g., "Single dwelling — Rule 8-200") · Code edition footer |
| **P3** | Applicant block [G collapsed / E expanded]: name, FSR #, contractor · "Why we ask" inline link per field · Photo guide: "Where to find your FSR number" [E] |
| **P4** | AHJ picker modal · Code edition selector · Help: "What's an AHJ?" · Help: "Where do I find my FSR number?" [E] |

### 6.3 Load entry — pattern illustrated with Space Heating

| Level | Content |
|---|---|
| **P1** | Category title: "Heating" [G] / "Space heating — Rule 62-118" [E] · One-line plain summary · Primary input ("All your electric heat added up" [G] / "Total connected heating (kW)" [E]) · Live running-total chip ("Current total: 142 A of 200 A") |
| **P2** | Sub-inputs (kW per zone, control type, A/C interlock) · Heating-type picker (baseboard / forced air / heat pump / mixed) · Source toggle: "Code default" ↔ "Measured / nameplate" [E primary, hidden in G] |
| **P3** | Demand factor explainer expand ("First 10 kW at 100%, remainder at 75% — Rule 62-118") · "I don't know — estimate from floor area" helper [G] · Photo-of-nameplate camera capture (PWA) · "Where to find this" inline help with photos [G] |
| **P4** | Full Rule 62-118 modal · "Why heat pumps are different" explainer · Common-mistake warning ("Don't forget garage heater") · Override-default audit trail ("you set this manually") [E] |

### 6.4 Verdict / Results

| Level | Content |
|---|---|
| **P1** | **Verdict line** — sentence form ✅/⚠/❌ [G] / numeric headline + calc-type chip [E] · Status badge · Headroom/utilization in one phrase · Mode toggle |
| **P2** | "What matters next" priority-queue slot (blocking warning · EVSE TSBC notice · marginal-pass advisory · or next-step CTA — whichever the engine's `verdict_summary` ranks highest) · Key numbers tiles (calculated A, recommended A, headroom A, utilization %) · Multi-tier comparison [B; prominent in C1] · Assumptions ribbon · Active warnings count |
| **P3** | "Show the math" expand → §6.5 breakdown · Per-warning expand · "What changed?" link if user edited an input · Per-category contribution bars |
| **P4** | Full CEC rule citations · Conductor table reference · "Edit a load" deep-links · Sensitivity view ("what if I added a 48 A EV charger?") · Send-to-electrician link generation · Verdict-time recalculation when an assumption is confirmed/edited |

### 6.5 Detailed calculation breakdown

| Level | Content |
|---|---|
| **P1** | Calculation type banner ("Single dwelling — Rule 8-200(1)" or "Single + suite → row-housing tiers — Rule 8-202(2)") · Final calculated load · Final minimum ampacity |
| **P2** | Load table: Category / Connected load / Demand factor / Calculated load / Rule citation · Per-unit subtotals when suite/row-housing · Σ demand · ÷240 V conversion · Total A |
| **P3** | Per-row expand: input source ("you entered" vs "code default"), conversion math, edit-this-input deep-link · Rule citation tap → rule excerpt drawer |
| **P4** | Full rule text modals · Calculation-type comparison ("What if this were demonstrated load?") · Print-just-this-panel · Override-audit trail [E] · TSBC bulletin link for EVSE rule |

### 6.6 Hand-off / Export

| Level | Content |
|---|---|
| **P1** | PDF preview thumbnail · Sections A–H completeness checklist · Primary CTA: "Download PDF" [E] / "Send to your electrician" [G] |
| **P2** | Mandatory regulatory notices preview block (non-suppressible) · FSR signature panel [E] / Homeowner summary preview [G] · Share link button |
| **P3** | Per-section expand of PDF content · Email-to-AHJ form (queues if offline) · QR code for sharing · Find-an-electrician sidebar [G, when verdict ⚠/❌] |
| **P4** | PDF page-by-page preview modal · Legal disclaimers · "What goes in each section" help · JSON export [E] |

---

## 7. Progressive Disclosure Model

### 7.1 The four-layer system

The whole tool is organized into four disclosure layers. A given piece of information lives at exactly one layer. The mode toggle changes which layers are *open by default*, not which layers exist.

| Layer | What lives here | Who it's for | How to reach it | Density budget |
|---|---|---|---|---|
| **L0 — Always visible** | The verdict line · the renovation framing · the mode toggle · non-suppressible regulatory notices (EVSE TSBC, professional responsibility) · the CSA C22.1-26 (2024) edition stamp | Both audiences | Page load. Cannot be hidden, collapsed, dismissed, or suppressed. | ~1 verdict line + ~1 supporting line + 1 regulatory footer |
| **L1 — One interaction** | The key numbers behind the verdict — calculated load (A and kW), min required A, recommended size, headroom, utilization %. Plain-English causal sentence. The "what matters next" priority-queue slot. | Motivated homeowner; electrician confirming before drilling in | **Guided:** "See the numbers" accordion. **Expert:** open by default. | ~5 lines of structured key-value rows. No rule numbers. |
| **L2 — Two interactions / mode toggle** | The full load-by-load worksheet · demand-factor application steps with inputs and outputs · per-unit subtotals · conductor sizing options · inline rule citations as muted chips | Electrician (default); curious technically-literate homeowner; AHJ reviewer reading the PDF | **Guided:** "See the breakdown" expand. **Expert:** open by default. | Tables; rule chips not paragraphs. |
| **L3 — Expert / advanced** | Full rule citations rendered long-form · TSBC enforcement note in full · override controls (code default → measured value; copper/aluminum toggle) · audit log of overrides · single-line diagram (if requested) | FSR signing the permit; AHJ contesting a number; engineer reviewing an unusual install | **Guided:** unreachable in-screen — requires mode switch or PDF export. **Expert:** per-row expand or "Show all citations" master toggle. | Unbounded. This is the receipt. |

#### Layer-to-mode default map

| Layer | Guided default | Expert default |
|---|---|---|
| L0 | Visible | Visible |
| L1 | Collapsed under "See the numbers" | Visible |
| L2 | Collapsed under "See the breakdown" | Visible |
| L3 | Unreachable in-screen; requires mode switch or PDF export | One-click per row, or master toggle "Show all citations" |

> **Invariant: the PDF export always renders L0 + L1 + L2 + L3 in full Expert density, regardless of authoring mode.** This is the trust contract with the AHJ and with the contractor signing the permit.

### 7.2 The results layer cake

The verdict screen — the most-read screen in the tool — implements the disclosure model as six horizontal bands. The first is L0; bands 2–5 reveal progressively through L1→L3; the final band is the always-visible action bar.

```
┌──────────────────────────────────────────────────────────────────────┐
│ BAND 1 — VERDICT                                                  L0 │
│ ✅ Your 200 A service can handle this renovation.                    │
├──────────────────────────────────────────────────────────────────────┤
│ BAND 2 — WHAT MATTERS NEXT (priority-queued)                      L0 │
│ [Blocking warning | EVSE TSBC notice | Marginal-pass advisory |      │
│  Next-step CTA — whichever the engine ranks highest]                 │
├──────────────────────────────────────────────────────────────────────┤
│ BAND 3 — KEY NUMBERS                                              L1 │
│ [Calc load][Min required][Recommended size][Headroom][Util %]        │
│ Multi-tier service-size comparison (prominent in C1)                 │
├──────────────────────────────────────────────────────────────────────┤
│ BAND 4 — LOAD-BY-LOAD BREAKDOWN                                   L2 │
│ Category │ Connected │ Demand factor │ Calculated │ Rule             │
├──────────────────────────────────────────────────────────────────────┤
│ BAND 5 — DEMAND-FACTOR STEPS + RULE CITATIONS                     L3 │
│ Worked math; rule excerpts; TSBC bulletin link; AHJ variation note   │
├──────────────────────────────────────────────────────────────────────┤
│ BAND 6 — ACT ON IT                                                L0 │
│ [Download PDF] [Send to your electrician] [Save] [Find a contractor] │
└──────────────────────────────────────────────────────────────────────┘
```

**Band 2 is a priority queue, not a fixed slot.** The calc engine emits a `verdict_summary` ordered list; the UI binds Band 2 to its head. The priority order, highest first:

1. Blocking warnings (calc impossible, contradictory inputs, demonstrated-load ineligible, 400 A restriction).
2. Insufficient existing service ("your current 100 A panel isn't enough") — wins #2 even when other warnings are present because it's the homeowner's actual question.
3. Mandatory regulatory notices the user will visibly react to (EVSE TSBC when EVSE > 0; AHJ variation when scenario implies city-specific scrutiny).
4. Marginal-pass advisory (utilization ≥ 75% or headroom < 25 A).
5. The next-step CTA — default when no warnings.

This is the synthesis resolution between Task #4's 5-layer cake (which had "what matters next" as a distinct layer) and Task #5's 5-stratum cake (which had key numbers immediately under verdict, no priority slot). The unified model promotes "what matters next" to Band 2 because the journey maps showed it's the homeowner's gating concern; key numbers move to Band 3 because they only matter after the user is past the warning queue.

### 7.3 Guided vs Expert — the same results screen

Per the team-lead's brief, the wireframes from Task #5 §6.1 and §6.2 are the basis for this comparison.

**Guided mode (homeowner sees the answer):**

```
┌──────────────────────────────────────────────────────────────────────┐
│  ◀ Back to inputs                          Mode: [Guided ▾]   ⓘ Help│
├──────────────────────────────────────────────────────────────────────┤
│ ┃                                                                    │
│ ┃  ✅  Your home needs at least a 200-amp service.                   │
│ ┃                                                                    │
│ ┃  Your current 100 A panel isn't big enough for the EV charger      │
│ ┃  plus your existing heating, range, and dryer.                     │
│ ┃                                                                    │
│ ┃              [  See the numbers  ▾  ]                              │
│                                                                      │
│  ┌────────────────────────────────────────────────────────────────┐ │
│  │  ⚠️  Heads up: your EV charger is counted at full power.       │ │
│  │      In BC, EV chargers don't get the "they don't all run at   │ │
│  │      one time" discount. [ Why this matters → ]   [ collapse ] │ │
│  └────────────────────────────────────────────────────────────────┘ │
│                                                                      │
│  WHAT'S NEXT                                                         │
│  ┌────────────────────────────────────────────────────────────────┐ │
│  │  📄 Download a summary you can send to your electrician        │ │
│  │  🔎 Find a licensed electrical contractor near you             │ │
│  └────────────────────────────────────────────────────────────────┘ │
├──────────────────────────────────────────────────────────────────────┤
│  Local requirements may differ. Confirm with your municipality.      │
│  This tool helps you understand your home's needs — your electrician │
│  is responsible for the final calculation.                           │
│  BC Electrical Code 2024.                                            │
└──────────────────────────────────────────────────────────────────────┘
```

When the user taps **See the numbers ▾**, Band 3 expands inline:

```
              ┌──────────────────────────────────────────────┐
              │  Your home needs:        212 A               │
              │  Recommended service:    200 A (or larger)*  │
              │  Your current service:   100 A               │
              │  Shortfall:              112 A               │
              │  *Next standard size up.                     │
              │             [  See the full breakdown  ▾  ]  │
              └──────────────────────────────────────────────┘
```

**Expert mode (electrician sees the full breakdown):**

```
┌──────────────────────────────────────────────────────────────────────┐
│  ◀ Project       Mode: [Expert ▾]    [ Show all citations ⌃ ]  ⋯    │
├──────────────────────────────────────────────────────────────────────┤
│  VERDICT                                                             │
│  ❌ Service inadequate — calculated load 212 A on 100 A service.     │
│     Recommended upgrade: 200 A.                                      │
│                                                                      │
│  KEY NUMBERS                                  CSA C22.1-26 (2024)    │
│  ┌──────────────┬──────────────┬──────────────┬──────────────────┐  │
│  │ Calculated   │ Min required │ Recommended  │ Headroom @ 200 A │  │
│  │  212 A       │  212 A       │  200 A *next │  −12 A (overage) │  │
│  │  (50.9 kW)   │              │  standard up │  → bump to 200 A │  │
│  └──────────────┴──────────────┴──────────────┴──────────────────┘  │
│                                                                      │
│  LOAD-BY-LOAD BREAKDOWN                                              │
│  ┌────────────────────────────────────┬────────┬────────┬─────────┐ │
│  │ Load                                │ Conn.  │ Factor │  Demand │ │
│  ├────────────────────────────────────┼────────┼────────┼─────────┤ │
│  │ Basic load (185 m²)        [8-200(1)│ 7.7 kW │ —      │  7.7 kW │ │
│  │   (a)(i)]                           │        │        │         │ │
│  │ Range                      [(a)(iii)│ 12 kW  │ 6 kW + │  9 kW   │ │
│  │                                     │        │ 40 %   │         │ │
│  │ Space heating              [62-118] │ 14 kW  │ 100 %  │ 11.0 kW │ │
│  │                                     │        │ /75 %  │         │ │
│  │ Water heater                        │ 4.5 kW │ —      │  4.5 kW │ │
│  │ EVSE (1 × 11.5 kW)  ⚠ [8-202(3)(d)] │11.5 kW │ 100 %  │ 11.5 kW │ │
│  │   ⓘ TSBC enforcement — pending      │        │        │         │ │
│  │ Other loads ≥ 1500 W       [(a)(v)] │ 9.0 kW │ 25 %   │  2.3 kW │ │
│  └────────────────────────────────────┴────────┴────────┴─────────┘ │
│                                              Σ demand:    46.0 kW   │
│                                              ÷ 240 V  →   191.7 A   │
│                                              + EVSE 11.5 kW *       │
│                                              Total:       212 A     │
│                                                                      │
│  CONDUCTOR SIZING                                                    │
│  Service conductors:                                                 │
│    • 2/0 AWG Cu (95 mm²) @ 75 °C term.  [Table 2]                   │
│    • 4/0 AWG Al (120 mm²) @ 75 °C term. [Table 4]                   │
│    • Run length 30 m; voltage drop 1.8 % Cu / 2.4 % Al [Rule 4-004] │
│                                                                      │
│  REGULATORY NOTICES                                                  │
│  • EVSE @ 100 % per TSBC enforcement (8-202(3)(d) pending).          │
│  • 400 A services restricted in some BC Hydro service areas.         │
│  • Local AHJ requirements may differ.                                │
│  • Calculation per CSA C22.1-26 (2024), Section 8.                   │
│  • Signed by FSR on export: ____________________  #______            │
│                                                                      │
│  [  Export stamped PDF  ]   [  JSON  ]   [  Share read-only link  ] │
└──────────────────────────────────────────────────────────────────────┘
```

### 7.4 The 200 A → CEC rule trail (bidirectional)

The single most important navigation path in the tool. It must work in both modes:

```
Band 1: "200 A"
   └─ tap "Why 200 A?" [G] / inline "from 212 A calc" [E]
        └─ Band 4 row: "Space heating: 14 kW → demand-factored → 11 kW"
              └─ tap rule chip "[62-118]"
                   └─ Rule excerpt drawer (offline-cached)
                        └─ "View on TSBC" external link (online only)
                             └─ "Edit this input" deep-link back to load entry
```

Three IA requirements that flow from this trail:

1. **Every output number carries provenance metadata.** The calc engine emits, alongside each value, the rules and input fields that produced it. The UI uses this to render the trail without hard-coding.
2. **Rule citations are first-class objects** — tappable everywhere they appear, with a single rule-detail surface (excerpt + plain summary + "see this rule applied" backlink).
3. **The trail is bidirectional** — from result → rule, and from rule → "where is this applied in my calc". The latter matters for electricians double-checking the engine and for AHJ reviewers spot-checking the PDF.

### 7.5 "Explain this" — the help system

Four trigger types, mapped to four content types. Pick the trigger by the content's *form*, not by the audience.

| Trigger | When | Content type | Examples |
|---|---|---|---|
| **Hover / long-press** | 400 ms pointer rest; 500 ms mobile long-press | Tooltip (1–2 sentences, no nested links) | Field labels, table column headers, demand-factor percentages |
| **Tap "?" icon** | User explicitly requests richer explanation | Modal (1–3 short paragraphs, optional diagram, "Got it" CTA) | Concepts: "demand factor", "EVSE", "demonstrated load method" |
| **Contextual inline** | Triggered by an entered value or selected option | Inline callout (dismiss-to-collapse only, never destroy) | EVSE 100% notice, calc-type transition banner, 400 A restriction |
| **Citation chip** | User taps a rule chip like `[8-200(1)(a)(iv)]` | Side panel / drawer (full rule excerpt + edition stamp + TSBC link if relevant) | Any rule reference; TSBC bulletins; AHJ deviations |

**Help is asymmetric in entry, symmetric in substance.** Every concept has one shared body and two entry doors:

- **Guided door** — question form ("Why doesn't my EV charger get the discount?")
- **Expert door** — citation form ("Rule 8-202(3)(d) — pending correction")

The modal body, the rule citation footer, and the "Got it" CTA are identical. Only the headline and one framing sentence differ. This is enforced as the `explain.*` content module pattern in code; see Task #5 §7.4 for the canonical implementation note.

---

## 8. Warning + Regulatory Notice Architecture

### 8.1 The three-tier severity model

| Tier | Meaning | Visual | Behavior |
|---|---|---|---|
| **🛑 Blocking error** | User cannot proceed / cannot export until resolved | Red, full-width banner above verdict, icon + headline + remediation CTA | Disables the export button; focuses the offending input |
| **⚠️ Advisory warning** | Proceed with awareness; user is acknowledging a constraint | Amber callout, inline near the relevant content, dismiss-to-collapse only | Logged into the `assumptions[]` audit trail; appears in the PDF |
| **ℹ️ Informational notice** | Context the user should see at least once | Muted gray chip / footer line | Appears once near its trigger; persisted in the PDF footer |

The interaction language enforces the distinction:
- Blocking uses 🛑, red, and disables the primary CTA. The headline is **imperative** ("Resolve before exporting").
- Advisory uses ⚠️, amber, leaves the primary CTA *enabled*, and the headline is **declarative** ("Heads up:").
- Informational uses ℹ️ or no icon, gray, footer position, no CTA effect.

In Guided mode, attempting to dismiss an advisory collapses it to a one-line summary but never removes it. In Expert mode, advisories collapse to chip form but remain hit-targetable. All advisories appear on the PDF regardless of UI state.

### 8.2 Per-notice surfacing matrix

| Regulatory item | Severity | Always visible? | Guided treatment | Expert treatment |
|---|---|---|---|---|
| **EVSE @ 100% (TSBC enforcement)** | ⚠️ Advisory | Yes — non-suppressible whenever EVSE > 0 | Inline yellow callout under the EVSE row · footer chip on every results screen · line in PDF | Inline gray chip beside the EVSE line, full text on hover · expanded by default with "Show all" toggle · same PDF line |
| **400 A restriction (BC Hydro)** | ⚠️ Advisory, conditional | Only when recommended size hits 400 A | Inline callout under the recommended-size tile: "Your renovation may need a 400 A service. BC Hydro restricts these in some areas — talk to your electrician about confirmation." | Same callout + rule chip and BC Hydro tariff reference · option to mark "BC Hydro approval pending" in the export |
| **AHJ variation** | ℹ️ Informational | Yes — passive | One-line footer: "Local requirements may differ. Confirm with your municipality." | Same footer + "Add AHJ note" affordance to write a local deviation into the PDF |
| **Professional responsibility** | ℹ️ Informational | Yes — passive | Sentence on results screen: "This tool helps you understand your home's electrical needs. Your electrician is responsible for the final calculation submitted with the permit." | Sentence + signature block in the PDF: "Calculation reviewed and signed by [FSR name, #] under CSA C22.1-26 (2024)." |
| **Code edition** | ℹ️ Informational | Yes — passive | Footer stamp: "BC Electrical Code 2024" | Footer stamp: "CSA C22.1-26 (2024) — Section 8 applied" |
| **Calc-type transition (suite revealed mid-flow)** | ⚠️ Advisory, blocking-to-acknowledge in Guided | Yes, on trigger | Modal-blocking banner: "Because you added a basement suite, your home is now treated as a multi-unit building. The math discounts things differently. We've adjusted automatically." [What changed?] [Revert] | Inline non-modal banner: "Calc type switched: single dwelling → row-housing tiers per Rule 8-202(2). Tiered demand factors active." [What changed?] [Revert] |
| **Demonstrated-load ineligible (when user has suite + clicked the BCH-history offer)** | 🛑 Blocking, contextual | Only when triggered | Inline: "Because there's a suite in your home, BC's code doesn't allow the BC Hydro history shortcut. We'll use the full calculation instead." | Same callout + rule chip "Rule 8-106(8) requires detached SFD without secondary suite" |

### 8.3 The EVSE enforcement notice — both renderings

**Shared regulatory content (always appears in PDF):**

> EVSE loads calculated at 100% demand per TSBC active enforcement position (pending correction to Rule 8-202(3)(d)).

**Guided rendering** — inline under the EVSE row on the load-entry screen, and repeated above the verdict line on the results screen:

```
  ⚠️  Heads up: your EV charger is counted at full power.

      In BC, EV chargers don't get the usual "they don't all run at once"
      discount. The province's safety regulator currently requires the
      full power to be counted. The electrical code is being updated to
      fix this, but until then every load calc in BC uses the full number.

      [ Why this matters → ]      [ collapse ]
```

**Expert rendering** — inline chip beside the EVSE line:

```
  EVSE  ◽ 11 520 W @ 100 %  [TSBC enforcement — 8-202(3)(d) pending]
                              └─ tap to open the full clause + bulletin
```

Drawer on tap:

```
  Rule 8-202(3)(d) — EVSE demand factor

  Active enforcement (TSBC): EVSE loads shall be calculated at 100 %
  demand pending correction to Rule 8-202(3)(d). Continuous-load
  uplift (×125 %) applied at circuit-sizing only; not double-applied
  at service-load level.

  Edition: CSA C22.1-26 (2024).
  TSBC bulletin: [link]                            [ Copy citation ]
```

**Implementation note (carried forward from Task #5 §7.4):** This is implemented as a single content module — `explain.evse.100pct` — with two surfacing rules (Guided door is question-form, Expert door is citation-form). The modal body is identical for both audiences.

### 8.4 The assumptions ribbon (conservative-default audit trail)

Every conservative-direction P3 default the tool makes silently is surfaced on the verdict screen in a single ribbon. This is the **trust contract** — the tool will guess on the user's behalf when they don't know, it will always guess in the conservative direction (toward making the service look smaller, not larger), and it will tell the user exactly which guesses it made.

```
   ┌──────────────────────────────────────────────────────────────┐
   │  ⓘ  We made 3 assumptions while answering. They're all       │
   │     on the conservative side — confirming them can only      │
   │     give you more headroom, not less.                        │
   │                                                              │
   │  • Electric baseboard heating  [confirm]                     │
   │  • 100 A existing service       [confirm]                    │
   │  • Electric water heater        [confirm]                    │
   └──────────────────────────────────────────────────────────────┘
```

Each `[confirm]` link takes the user back to the question with the answer pre-selected, ready to change. Confirming or changing re-runs the verdict in-place; no full reload.

In Expert mode, the ribbon becomes a chip count ("3 assumptions") with the same drawer-expand. Expert users typically enter precise values and rarely see this ribbon populated.

---

## 9. Journey Implications

Five IA decisions that came directly out of the user journey maps (Task #1). Each is a specific architectural commitment that traces to a specific journey-map insight.

### 9.1 The verdict line is line 1, and it's framed in the user's question

> **Source:** Task #1 §1B-Q5 (homeowner: "Can my panel handle the EV charger or not?"); §1A-Q5 (FSR: "Calculated load? Headroom? Worksheet for the permit?").

The homeowner emotional arc peaks at the verdict screen — anxiety to relief. The electrician's emotional line is flat. **The IA's response is to give the homeowner a sentence-form verdict at the largest type size on the page**, and to give the electrician a numeric-headline verdict + calc-type chip at the same vertical position. Both audiences see "the answer" first; what differs is the *shape* of the answer.

This is the load-bearing reason Band 1 is sentence-form in Guided mode and numeric-form in Expert mode — it isn't stylistic, it's structural.

### 9.2 The D4 diagnostic exists because "the city told me" is a top-volume trigger

> **Source:** Task #1 §1B Trigger row across all four scenarios — homeowners frequently arrive having been told they need a load calc without knowing why or which one. Task #3 §3.5 surfaces this as a top-5 scenario despite low individual conversion intent.

If the picker only offered scenario-specific tiles, a sizeable cohort of homeowners (those arriving from a city permit office without a clear renovation scope) would bounce. The IA's response is to make **D4 a first-class tile, not a fallback link.** Its terminal state is *another scenario flow*, not a verdict — its router is responsible for landing the user in the right scenario within 3 questions, and gracefully defaulting to D1 full Section 8 if it can't.

### 9.3 Hand-off is integrated into the verdict screen, not a separate step

> **Source:** Task #1 §1B-Q6 and §1A-Q6 across all four scenarios — the hand-off stage is where the homeowner is most prone to "I have a PDF, now what?" failure mode, and where the electrician needs single-click access to a stamped export.

If hand-off lived on a separate screen, the homeowner would feel "done" at the verdict and skip the action they actually need to take (send to electrician / find one). The IA's response is to integrate hand-off into **Band 6 of the verdict screen as a persistent action bar**, not a separate hand-off page. The "Find a licensed contractor near you" CTA appears in Band 6 whenever the verdict is ⚠ or ❌; the "Send a summary to your electrician" CTA appears in Band 6 on every verdict.

### 9.4 Future-loads is a first-class scenario feature, gated to C1

> **Source:** Task #1 §4 IA implications #4 ("Future-loads / 'plan ahead' is unique to this scenario and is the only place where future-state inputs are a primary feature").

Showing a future-loads section on every scenario would clutter the EV / hot tub / suite flows with a "loads you might add" question that almost no one in those scenarios cares about. The IA's response is to **scope future-loads strictly to C1 (and C4)** — the service-upgrade scenarios where the user is sizing forward, not verifying current. The shared-module catalogue (Task #3 §3.6) tags future-loads as scenario-gated; it doesn't appear in A/B flows.

### 9.5 The calc-type transition gets its own banner component because silent math shifts are trust-killers for both audiences

> **Source:** Task #1 §2 IA implications #1 ("The calc-type transition is the single most dangerous moment in the entire IA — silently switching math is a trust-killer for the FSR and a confidence-killer for the homeowner.").

Both audiences need to know when the calculation has changed shape. The FSR needs it because the worksheet header changes and they're signing it; the homeowner needs it because they're about to feel like the tool moved the goalposts. The IA's response is the **calc-type transition banner** (§3.6, §8.2) — same component, two renderings, mandatory acknowledgement in Guided mode, inline non-modal in Expert, always reversible, always recorded in the PDF's Section A so the AHJ reviewer sees the transition was deliberate.

---

## 10. Open Design Questions

Genuine design decisions this IA document surfaces but does not resolve. These are for visual design and engineering to decide as they wireframe and build.

### OQ-1. PDF Sections A–H — on-screen-field → PDF-section mapping

**The gap:** Task #4 §6 explicitly flagged this as a hand-off; it crosses Task #3 scenario routing, Task #4's screen inventory, and Task #5's warning surfacing. The 8 required sections of the PDF (Sections A–H) need an explicit binding to the on-screen fields that populate them.

**The decision:** A field-by-field mapping table is needed before engineering can build the PDF generator. Recommended owner: a downstream content/engineering pairing session, with this IA doc as the input.

### OQ-2. Band 4 (load-by-load breakdown) in Guided mode — inline expand or dedicated screen?

**The gap:** Task #5 §7.6 surfaced this; the unified doc inherits it. On desktop the inline expand pattern fits in the existing column; on mobile, the same expand pushes Band 5 below 2–3 screens of scroll, which may break the "what matters next" priority hierarchy.

**Recommendation (testable):** Inline expand on desktop; dedicated breakdown screen on mobile, with a back-to-verdict header. Visual design and prototype testing should validate.

### OQ-3. Right-rail citations drawer (Expert) — per-screen or persistent across screens?

**The gap:** When an electrician taps a rule chip on the verdict screen, opens its drawer, then navigates to the load-entry screen to edit a value — does the drawer follow them, stay where it was, or close?

**Recommendation (testable):** Persistent, with a header chip showing the current screen's primary rule (e.g., "Current: 62-118" on the heating screen). But this is novel and warrants prototyping.

### OQ-4. Lock-off classification — tool determines or always defers?

**The gap:** Per Task #3 §7.1 (carried forward), the CEC definition of "dwelling unit" hinges on independent kitchen + bath, but municipalities have stricter zoning definitions. Should the tool make the call, or always defer?

**Recommendation:** The tool handles the *electrical* classification (kitchen + bath = treat as 2-unit calc), and the copy makes clear the municipality is the final authority on whether it's a *legal* suite. The verdict screen carries a note: "Whether this counts as a legal suite is up to your municipality — we treat it as a 2-unit calculation for electrical purposes."

### OQ-5. Electrician fast-path — textual link or seventh tile?

**The gap:** Task #3 §7.5 (carried forward). A tile would tilt the visual hierarchy toward FSRs (wrong default); a textual link may under-serve FSR adoption.

**Recommendation:** Ship with the textual fast-path. Instrument adoption (mode-switch frequency, time-to-first-export per mode). Revisit if FSR adoption is below threshold after 4 weeks of usage data.

### OQ-6. Mode toggle visibility on a sticky element

**The gap:** Task #4 specifies the mode toggle is always-visible in the header. On mobile, the header is competing for real estate with progress indicator, save status, and the help launcher. Visual design needs to decide priority order under width pressure.

**Recommendation (testable):** Header collapses in priority order: project name truncates first, save status moves into a status icon, help merges with overflow menu, mode toggle is the *last* element to collapse — it's load-bearing and the user must always have access to it.

### OQ-7. The "haven't picked a hot tub yet" verdict — produce or block?

**The gap:** Task #3 §7.2 (carried forward). Should the tool produce a permit-ready verdict based on a typical-spec assumption, or block until the user has actual specs?

**Recommendation:** Produce the verdict with the assumption surfaced in the ribbon and in the PDF caveat ("calculation assumes a typical 40 A hot tub — recalculate if your actual hot tub differs"). The PDF also flags this in a footnote on the load row. Rationale: the user often opens the tool *before* purchase to budget for the upgrade; blocking would defeat the workflow.

### OQ-8. Mandatory regulatory notice block — fixed position or floating?

**The gap:** Notices live in the verdict-screen footer in the wireframes, but on the load-entry screens they're inline near the relevant load (EVSE), with a footer-chip count. Visual design should validate that the footer-chip pattern is discoverable enough that a homeowner doesn't miss the EVSE TSBC notice if they never expand it.

**Recommendation (testable):** Track instrumentation on "EVSE explainer opened" vs "EVSE explainer ignored". If ignore rate exceeds 30%, escalate the chip to an inline callout on the verdict screen even in Expert mode.

---

## Appendix — Architectural commitments (one-page summary)

1. **One canonical wizard, two skins.** Single calc engine, single screen inventory, mode toggle as a single switch flipping both language and interaction density.
2. **The verdict is the product.** Six-band layered cake; Band 1 is the verdict, Band 2 is the priority-queued "what matters next" slot, Band 6 is the persistent action bar.
3. **Hand-off is integrated into the verdict screen** with both a stamped Expert PDF and a homeowner-friendly summary PDF, plus an explicit "send to your electrician" path and a "find an electrician" link when the verdict is ⚠ or ❌.
4. **Calc-type transitions are announced, reversible, and auditable** with the shared transition-banner component.
5. **EVSE @ 100% has a single shared explainer module** (`explain.evse.100pct`) that surfaces wherever EVSE is touched, in mode-appropriate density.
6. **Rule citations are first-class objects** — tappable everywhere, with a bidirectional result ↔ rule trail.
7. **Data is mode-agnostic; only labels and density flip** when the mode changes.
8. **Defaults show their work** — every code-default value can be expanded to its source; every conservative P3 assumption is surfaced on the verdict's assumptions ribbon and is one-tap revisable.
9. **Mandatory regulatory notices are non-suppressible** in both modes and in the PDF — only density and tone change.
10. **Saved-project state survives mode flips** and re-opens in the mode last used; the toggle is one tap away and never destroys data.
11. **The PDF export always renders L0+L1+L2+L3 at full Expert density**, regardless of authoring mode. This is the trust contract between the homeowner and the electrician who signs the permit.
12. **"I don't know" is a first-class answer** on every Guided-mode input. The conservative-direction default rule (P3) ensures every silent guess is in the safe direction; the assumptions ribbon surfaces every guess made.

---

*— end of unified IA document (Task #6) —*
