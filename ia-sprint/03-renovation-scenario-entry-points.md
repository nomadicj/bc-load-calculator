# Task #3 — Renovation Scenario Entry Points & Framing

**Sprint:** IA design sprint, BC Residential Electrical Load Calculator (2024 BCEC)
**Owner:** service-designer
**Audience:** ia-architect / interaction designer, content designer, engineering
**Status:** Foundation document — feeds Tasks #4, #5, #6
**Builds on:** `01-user-journey-maps.md`, `02-mental-models-and-vocabulary.md`

---

## 0. Framing — what this document is

This is the **front door** of the tool: the architecture of "what's your renovation?" — the screen the user lands on, the scenarios they can pick, the questions each scenario triggers, and how those questions feel like a conversation rather than a code-form.

Two architectural principles, restated from the foundation docs and load-bearing for everything below:

1. **Scenario tiles are entry points, not separate calculators.** Every tile feeds the same Section 8 engine; the tile pre-configures defaults, picks a calculation flavour (Rule 8-200(1) vs. 8-200(2) vs. 8-106(8)), and chooses the question sequence — but the math underneath is one engine.
2. **The user never needs to know a CEC rule number to use the front door.** Rule numbers live in the worksheet PDF and the electrician-mode tooltips. They are receipts, not labels.

A third principle, specific to this layer:

3. **The scenario picker is the only place in the tool where the user is allowed to be wrong about their project.** Every other screen is a precise input; this one is a forgiving guess. The branching logic is responsible for correcting that guess silently (or with an explicit transition announcement when the calc type changes).

---

## 1. Renovation scenario taxonomy

### 1.1 Cluster diagram

Scenarios fall into **five clusters** based on *what the user is actually trying to decide*:

```
  ┌──────────────────────────────────────────────────────────────────────┐
  │                                                                      │
  │   A. Adding a single new load                                        │
  │      A1. EV charger                                                  │
  │      A2. Hot tub / pool / spa                                        │
  │      A3. Heat pump / mini-split                                      │
  │      A4. Electric range / induction cooktop conversion               │
  │      A5. Tankless / on-demand water heater conversion                │
  │      A6. Workshop subpanel / detached garage feed                    │
  │                                                                      │
  ├──────────────────────────────────────────────────────────────────────┤
  │                                                                      │
  │   B. Adding a dwelling unit (calc-type changes silently)             │
  │      B1. Secondary suite / basement suite / "mortgage helper"        │
  │      B2. Garden suite / laneway house / ADU                          │
  │      B3. Lock-off / lock-out unit within existing house              │
  │                                                                      │
  ├──────────────────────────────────────────────────────────────────────┤
  │                                                                      │
  │   C. Resizing the service itself                                     │
  │      C1. 100 A → 200 A upgrade (the canonical one)                   │
  │      C2. 200 A → 320 A / 400 A upgrade                               │
  │      C3. 60 A → 100 A or 200 A (old housing stock)                   │
  │      C4. Right-sizing for a planned future (EV + heat pump + suite)  │
  │                                                                      │
  ├──────────────────────────────────────────────────────────────────────┤
  │                                                                      │
  │   D. Whole-project / unknown scope                                   │
  │      D1. Major renovation / addition / kitchen-down-to-studs         │
  │      D2. New build (single-family detached)                          │
  │      D3. New build (duplex / row housing / multi-unit)               │
  │      D4. "The city told me I need a load calc" (no scope known yet)  │
  │                                                                      │
  ├──────────────────────────────────────────────────────────────────────┤
  │                                                                      │
  │   E. Professional / fast-path                                        │
  │      E1. FSR / contractor doing a permit submission                  │
  │      E2. FSR re-opening / amending a saved calc                      │
  │      E3. FSR doing a blank Section 8 from scratch                    │
  │                                                                      │
  └──────────────────────────────────────────────────────────────────────┘
```

### 1.2 The scenario picker (landing-page IA)

The homeowner sees **six visual tiles** plus a **textual fast-path**:

```
   ┌────────────────────────────┐  ┌────────────────────────────┐
   │  🔌 Add an EV charger      │  │  🛁 Add a hot tub or pool  │
   │  (Cluster A1)              │  │  (Cluster A2)              │
   └────────────────────────────┘  └────────────────────────────┘
   ┌────────────────────────────┐  ┌────────────────────────────┐
   │  🏠 Add a basement suite   │  │  ⚡ Upgrade my panel       │
   │  (Cluster B1)              │  │  (Cluster C1)              │
   └────────────────────────────┘  └────────────────────────────┘
   ┌────────────────────────────┐  ┌────────────────────────────┐
   │  🧱 Big renovation / new   │  │  📄 City asked for a load  │
   │     build                  │  │     calc — not sure why    │
   │  (Cluster D1/D2)           │  │  (Cluster D4)              │
   └────────────────────────────┘  └────────────────────────────┘

   ──────────────────────────────────────────────────────────────
   I'm a licensed electrician  →  Start a blank Section 8 calc
   ──────────────────────────────────────────────────────────────
```

Tiles do **not** advertise rule numbers, calculation types, or jargon. They advertise *outcomes the user is shopping for*.

### 1.3 Why this taxonomy, in one paragraph

Most public load-calc tools organize by **calculation type** (single-dwelling, row-housing, demonstrated load), which forces the user to translate their renovation into the code's ontology before they're allowed in the door. This taxonomy inverts that: it organizes by **what the user thinks they're doing**, and the tool quietly handles the translation. Cluster B is the dangerous cluster — adding a dwelling unit *silently* shifts the calculation type — and the IA's job at the front door is to make that shift feel like a feature, not a gotcha.

---

## 2. Scenario-to-calculation mapping

This is the **routing logic**. Each scenario tile sets a `calc_type` plus a set of pre-filled defaults and a question-flow profile. The user never sees `calc_type` as a primary label; it appears only in the worksheet header and the electrician-mode receipt.

### 2.1 Routing table

| Cluster | Scenario | Primary calc type | Why | Other paths it may trigger |
|---|---|---|---|---|
| **A1** | EV charger | **Single dwelling standard** — Rule 8-200(1) | Adding one load to an existing single dwelling | If suite exists → reroute to Rule 8-200(2). If user has 12 mo BC Hydro history *and* no suite → offer **demonstrated load** (Rule 8-106(8)) as a second column. |
| **A2** | Hot tub / pool | **Single dwelling standard** — Rule 8-200(1) | Same as A1 | Same demonstrated-load offer as A1. |
| **A3** | Heat pump / mini-split | **Single dwelling standard** — Rule 8-200(1) | Same as A1 | Heating-vs-AC larger-of rule needs explicit handling (see §3.6). |
| **A4** | Electric range conversion | **Single dwelling standard** — Rule 8-200(1) | Same as A1 | n/a |
| **A5** | Tankless water heater | **Single dwelling standard** — Rule 8-200(1) | Same as A1 | Often surfaces a service-upgrade question downstream. |
| **A6** | Workshop subpanel | **Single dwelling standard** — Rule 8-200(1) | A subpanel is not a calc type — it's a routing decision *after* the calc | n/a |
| **B1** | Secondary suite | **Single dwelling + suite → Rule 8-200(2)** (row-housing math, 2 units) | Adding a second self-contained dwelling unit | This is a **calc-type transition** moment — see §3.2 and §4.2. |
| **B2** | Garden suite / laneway | **Single dwelling + suite → Rule 8-200(2)** | Even if detached, it's still a 2-unit calc on one service | Some municipalities require separate metering → out of scope for the calc but flag a "talk to BC Hydro" sidebar. |
| **B3** | Lock-off unit | **Rule 8-200(1) or 8-200(2)** — *contextual* | Depends on whether the lock-off has its own kitchen + bath (i.e. is a "dwelling unit" per code) | Branching question decides which. |
| **C1** | 100 A → 200 A upgrade | **Single dwelling standard** — Rule 8-200(1), full re-calc *plus* optional **demonstrated load** (Rule 8-106(8)) as parallel column | The user wants a sizing recommendation, not just a verdict | If suite exists → demonstrated load is **not available** (rule restricts to detached SFD without suite). Route to Rule 8-200(2). |
| **C2** | 200 A → 320/400 A | **Single dwelling standard** — Rule 8-200(1) | Same as C1 | Flag BC Hydro service-availability caveat (400 A is restricted in some areas). |
| **C3** | 60 A → 100/200 A | **Single dwelling standard** — Rule 8-200(1) | Old housing stock; usually triggered by an insurance request as much as code | Often paired with knob-and-tube remediation — flag as out of scope. |
| **C4** | Right-size for future | **Single dwelling standard** — Rule 8-200(1) with optional **future-loads** section | Forward-looking sizing | If user adds a suite to the future plan → calc-type transition. |
| **D1** | Major renovation | **Single dwelling standard** — Rule 8-200(1) (full Section 8) | Whole-home recalc | If renovation includes a suite → Rule 8-200(2). |
| **D2** | New build SFD | **Single dwelling standard** — Rule 8-200(1) | Same as D1, but no existing service constraint | Demonstrated load is *not available* (no history). |
| **D3** | New build row / multi-unit | **Row housing** — Rule 8-200(2) | Multi-unit by definition | n/a |
| **D4** | "City asked for a load calc" | **Diagnostic flow → routes to A/B/C/D1** | User doesn't yet know their scenario — tool helps them find it | See §3.5. |
| **E1** | FSR permit submission | **Whatever the FSR picks** — full Section 8 control | FSR overrides the wizard | The tool exposes calc_type as a first-class selector here. |
| **E2** | FSR amending saved calc | **Inherited from saved record** | n/a | n/a |
| **E3** | FSR blank Section 8 | **Whatever the FSR picks** | n/a | n/a |

### 2.2 The two routing rules that matter most

> **Routing Rule R1 — "Suite ⇒ row housing."**
> Any scenario that introduces a second dwelling unit (kitchen + bath + dedicated entry) on the same service routes to **Rule 8-200(2)**, period. This includes B1, B2, B3 (when the lock-off qualifies), and any A/C/D scenario where a "yes, I have a suite" answer surfaces during branching.

> **Routing Rule R2 — "Demonstrated load is only available to detached SFD without a suite."**
> Rule 8-106(8) is offered as a parallel column on the verdict screen *only* when: (a) the dwelling is detached, (b) no suite exists, and (c) 12 months of BC Hydro history is available. In every other case, the demonstrated-load tile is suppressed (not shown disabled — *suppressed*) to avoid offering a path the user can't take.

### 2.3 Routing logic diagram

```
                    ┌────────────────────────────────┐
                    │   Scenario picker (landing)    │
                    └────────────────┬───────────────┘
                                     │
              ┌──────────────────────┼──────────────────────┐
              │                      │                      │
              ▼                      ▼                      ▼
       ┌────────────┐         ┌────────────┐         ┌────────────┐
       │ Cluster A  │         │ Cluster B  │         │ Cluster C  │
       │ Single new │         │ Adding a   │         │ Resizing   │
       │ load       │         │ dwelling   │         │ service    │
       └─────┬──────┘         │ unit       │         └─────┬──────┘
             │                └─────┬──────┘               │
             │                      │                      │
             │  "do you have        │                      │  "do you have
             │   a basement         │                      │   12 mo BC
             │   suite?"            │                      │   Hydro data?"
             │     │                │                      │     │
             │     ├── yes ────────►┤                      │     │
             │     └── no           ▼                      │     │
             │           ┌────────────────────┐            │     │
             ▼           │  Rule 8-200(2)     │◄───────────┘     │
       ┌────────────┐    │  Row-housing tiers │                  │
       │ Rule 8-    │    └────────────────────┘                  │
       │ 200(1)     │                                            │
       │ Single     │◄───────────────────────────────────────────┘
       │ dwelling   │
       │ standard   │           (demonstrated-load column added
       └─────┬──────┘            on verdict if eligible per R2)
             │
             ▼
        Section 8
        engine
             │
             ▼
        Verdict + worksheet PDF
```

---

## 3. Branching question flow — top 5 scenarios

The top 5 by combined volume + architectural-criticality are:

1. **EV charger** (A1) — highest volume
2. **Secondary suite** (B1) — most architecturally consequential (calc-type transition)
3. **Hot tub / pool** (A2) — high volume, simple
4. **Service upgrade 100 A → 200 A** (C1) — highest-stakes verdict
5. **"City asked for a load calc"** (D4) — most ambiguous, most homeowner-anxious

For each, the question flow is shown as a **conversational sequence** with:

- **What the tool asks** (in homeowner voice; electrician-mode label noted where it differs)
- **Why it asks** (the IA rationale — *do not show this to the user*)
- **"I don't know" branch** (the escape hatch)
- **What it triggers** (any conditional sub-flow)

The cadence target is **5–9 questions** to a verdict for a homeowner; **3–5 questions** for an electrician in fast-path mode (most fields pre-collapsed because the FSR fills them all anyway).

### 3.1 Scenario A1 — Adding an EV charger

```
Q1.  "Where do you live in BC?"
       (Postal code FSA — first 3 chars)
     Why: BC Hydro vs FortisBC service territory; 400 A availability flag.
     I-don't-know: skip; assume Lower Mainland defaults.

Q2.  "What kind of home is this?"
       ◯ Detached house — just my home
       ◯ Detached house — with a basement suite or in-law suite
       ◯ Townhouse, duplex, or row housing
       ◯ Other / not sure
     Why: ROUTING — this is the suite-vs-no-suite triage that decides
          Rule 8-200(1) vs 8-200(2). Asked early, in everyday words.
     I-don't-know: "Other / not sure" → ask one follow-up:
          "Is there a second kitchen and bathroom anywhere in the building?"
          → yes = suite; no = detached.

Q3.  "What size is your electrical panel right now?"
       ◯ 100 A  (common in homes built before 2000)
       ◯ 200 A  (most common today)
       ◯ 60 A   (rare — small or older home)
       ◯ 400 A  (large homes)
       ◯ I'm not sure
     Why: The headroom calculation.
     I-don't-know: → "Help me figure this out" → modal with three options:
          (a) Photo guide: "Look at the main breaker on your panel —
                what number is on it?"  + photo of typical labels.
          (b) BC Assessment / hydro bill lookup tip.
          (c) Conservative-default fallback: "We'll assume 100 A and
                tell you if your renovation needs more — you can update
                this later." (Conservative because 100 A returns the
                tightest verdict, surfacing the upgrade question rather
                than hiding it.)

Q4.  "Roughly how big is your home?"
       (Heated floor area)
       [ slider: 600 sq ft ─────●──────── 5000 sq ft ]
       or: ◯ Look it up on BC Assessment for me  (deep link)
     Why: Rule 8-200(1)(a)(i) — basic load per m².
     I-don't-know: → slider defaults to median BC SFD (~1,800 sq ft) and
          a small note: "Approximate is fine — the calculation rounds
          this anyway."

Q5.  "How do you heat your home?"
       ◯ Electric baseboards
       ◯ Heat pump (with or without electric backup)
       ◯ Gas furnace
       ◯ Oil / wood / other non-electric
       ◯ I'm not sure
     Why: Heating is the single largest demand factor in BC homes.
          Determines whether to include heating in the calc.
     I-don't-know: → "Pick the option that matches what was in the
          house when you bought it" + photo guide of baseboard vs.
          ductwork vs. heat-pump head.

Q6.  "Do you have any of these in your home today?"
       (checkboxes, pre-checked based on "typical BC home" profile)
       ☑ Electric range / cooktop
       ☑ Electric clothes dryer
       ☑ Electric water heater
       ☐ Hot tub or pool
       ☐ Second EV charger (already installed)
       ☐ Workshop / detached garage with its own panel
       ☐ Air conditioning
     Why: Existing connected loads. Defaults are based on
          BC housing stock norms; user removes what doesn't apply.
     I-don't-know: Each row has a tooltip with "what this looks like."

Q7.  "Tell us about the EV charger you're adding."
       ◯ Pick from common models  (Tesla Wall Connector, Wallbox Pulsar,
                                   Grizzl-E, ChargePoint Home Flex)
       ◯ Enter the amps / kW manually
       ◯ I haven't picked one yet — use a typical Level 2 (48 A, 11.5 kW)
     Why: EVSE load, counted at 100% per BC enforcement.
     I-don't-know: Option C is the explicit "I don't know" path.

  → Inline explainer (appears once, here): "EV chargers in BC count at
    100% — they don't get the diversity discount most other appliances
    get, because they run for hours at a time. This is a BC-specific
    rule."

Q8.  (Conditional — only if Q2 = detached without suite, and Q3 ≠ "I'm
      not sure", and panel age is plausible) —
     "Do you happen to have a year of BC Hydro bills handy?"
       ◯ Yes — I can enter my peak month
       ◯ No / skip
     Why: Offers Rule 8-106(8) demonstrated-load path. Hidden behind
          "if you happen to" because most homeowners don't have it
          organized.
     I-don't-know: → skip; verdict uses Rule 8-200(1) calc only.

→ VERDICT.
```

**Cadence:** 7–8 questions to verdict (Q8 is conditional). Most are 1-tap.

**Calc-type transition trigger:** If Q2 = "detached with suite," at the end of Q2 the tool shows a **gentle transition banner**:

> *Got it — because there's a suite, we'll use BC's calculation method for homes with two units. Same tool, slightly different math under the hood. We'll explain anything that changes.*

The remaining questions adjust: Q6 splits into "what's in the main home" and "what's in the suite"; the verdict shows per-unit breakdown.

---

### 3.2 Scenario B1 — Adding a secondary suite

This scenario is **structurally different** from A1: the user is not adding *a load* — they're adding *a dwelling unit*, which means the existing main home becomes "Unit 1" and the new suite becomes "Unit 2." The tool has to mentally restructure the home for the user.

```
Q1.  "Where do you live in BC?"
       (Same as A1.Q1)

Q2.  "Is this a brand-new suite, or making an existing space legal?"
       ◯ Brand new — basement build-out / addition
       ◯ Existing suite getting legalized for a permit
       ◯ Not sure — talk to the city first?
     Why: Affects defaults (existing suites already have loads installed).
     I-don't-know: "Not sure" → small explainer: "It's okay — answer
          'brand new' if you're still planning, or 'existing' if the
          suite is already lived in. You can change this later."

Q3.  "Where will the suite live in your home?"
       ◯ Basement of an existing house
       ◯ Garden / laneway / detached (own structure)
       ◯ Floor or wing of an existing house (above-grade)
       ◯ Lock-off unit (part of the main home, separate entry)
     Why: Sub-routes B1 / B2 / B3. For B3 (lock-off), a follow-up
          decides whether it qualifies as a dwelling unit.
     I-don't-know: Each option has a one-line description below it.

  → If B3 (lock-off): "Does the lock-off have its own kitchen AND
    bathroom?"  yes = treat as dwelling unit (row-housing math);
    no = stay on single-dwelling math, treat as a load addition.

Q4.  "What size is your panel right now?"
       (Same as A1.Q3, with the same "I'm not sure" helper.)

Q5.  "How big is the MAIN home — not counting the suite?"
       (Slider, same as A1.Q4)
     Why: Per-unit area for Rule 8-200(2).
     I-don't-know: same BC Assessment helper as A1.

Q6.  "How big is the suite?"
       ◯ Studio / one-room (~ 300–500 sq ft)
       ◯ One bedroom (~ 500–700 sq ft)
       ◯ Two bedroom (~ 700–1,000 sq ft)
       ◯ Larger (enter manually)
       ◯ I don't know yet — give me a typical 1-bedroom suite
     Why: Per-unit area. Categorical because most homeowners don't
          measure their suite in sq ft.
     I-don't-know: Default to "one bedroom (600 sq ft)."

Q7.  "What's in the MAIN home?"
       (Same checklist as A1.Q6, pre-populated with detached SFD
        defaults: range, dryer, water heater, baseboard heat.)

Q8.  "What's in the SUITE?"
       (Same checklist, pre-populated with BC suite defaults: small
        range OR microwave, stacked washer/dryer OR shared laundry,
        baseboard heat, on-demand or shared water heater.)
       ☑ Electric range / cooktop
       ☑ Electric stacked washer/dryer  (☐ shared with main home)
       ☑ Electric baseboard heat
       ☐ Hot water tank dedicated to the suite (vs. shared)
       ☐ EV charger (rare for a suite, but possible)
     Why: Per-unit loads for tiered demand factor math.
     I-don't-know: Each row has a "typical suite" default; user removes
          what doesn't apply.

Q9.  "Are you also adding an EV charger, hot tub, or anything else
      as part of this project?"
       ◯ No, just the suite
       ◯ Yes  →  reveal the A1 / A2 question modules inline
     Why: It's common to combine suite work with a service upgrade,
          and an EV charger that "comes with" the suite changes the
          numbers materially.
     I-don't-know: default to no.

→ VERDICT  (with explicit Unit 1 / Unit 2 breakdown labelled
            "Main home" / "Suite," and tiered demand factor shown
            in plain language: "first unit counts fully, second unit
            at 65%.")
```

**Cadence:** 8–9 questions. Slightly longer than A1 because the per-unit split adds two questions, not because the user is doing more work.

**Calc-type transition:** Because the user picked the "suite" tile, they already implicitly consented to the calc-type. No transition banner needed — but the verdict screen should *explain* the tier math in plain words, because this is the moment the homeowner suddenly cares about it.

**The single most dangerous moment** noted in the foundation docs (`01-user-journey-maps.md`, §2 IA implications) is when a suite is added from a *different* scenario — e.g. the user picks "EV charger" and then says "yes, with a suite" in Q2. That's where the explicit transition banner from §3.1 fires.

---

### 3.3 Scenario A2 — Adding a hot tub or pool

Structurally identical to A1, with a single-load substitution. Most of the flow is shared (Q1–Q6 reuse the A1 modules verbatim, which is an IA simplification we should preserve in implementation).

```
Q1–Q6.  Same as A1.Q1–Q6 (location, dwelling type, panel size,
        floor area, heating, existing loads).

Q7.  "Tell us about the hot tub or pool equipment you're adding."
       ◯ Pick from common sizes:
            • Small plug-in spa (110 V, ~ 15 A)
            • Standard hot tub (240 V, 30 A)
            • Standard hot tub (240 V, 40 A)
            • Large hot tub / swim spa (240 V, 50–60 A)
            • Pool heater / heat pump (varies)
       ◯ Enter the amps / kW manually  (preferred for FSRs)
       ◯ I haven't picked one yet — assume a typical 40 A hot tub

  → Inline explainer (appears once, here): "Most hot tubs in BC are
    treated as a continuous load — meaning the calculation uses 125%
    of the nameplate, since the heater runs for hours."

Q8.  (Conditional) "Do you happen to have a year of BC Hydro bills
      handy?"  (Same demonstrated-load offer as A1.Q8.)

→ VERDICT.
```

**Cadence:** 7–8 questions, exactly mirroring A1.

**Re-use note:** Q1–Q6 should be a shared component module. Any change to the home-profile question set propagates to all single-load scenarios at once.

---

### 3.4 Scenario C1 — Service upgrade (100 A → 200 A)

This scenario *inverts* the usual flow. The user isn't asking "is my service big enough?" — they're asking **"what size should I upgrade to?"** The output is a recommended service size, not a yes/no.

```
Q0.  Up-front framing (intro card before Q1, see §5.4 for copy):
     "Looks like you're sizing a service upgrade. We'll help you
      figure out the smallest service size that fits your home —
      now and in the next few years."

Q1.  "Where do you live in BC?"  (same as A1.Q1, but flagged: BC
      Hydro 400 A restrictions matter more here.)

Q2.  "What kind of home is this?"  (same as A1.Q2 — suite triage.)

Q3.  "What's your current panel size?"
       ◯ 60 A
       ◯ 100 A
       ◯ 200 A
       ◯ Other — I want to upgrade for headroom
     Why: We need this to phrase the verdict ("you'd be going from
          X to Y").
     I-don't-know: Same A1.Q3 helper.

Q4.  "Why are you upgrading?"  (multi-select)
       ☐ My electrician recommended it
       ☐ I'm adding an EV charger
       ☐ I'm adding a heat pump / electric heating
       ☐ I'm adding a suite
       ☐ I'm adding a hot tub or pool
       ☐ I'm planning future renovations and want headroom
       ☐ My insurance / mortgage broker asked
       ☐ I just want to know
     Why: This is the conversation reframe. The reason matters because
          a "my electrician recommended it" path branches into a
          second-opinion mode (per journey map §4 IA implications).
          Multi-select because most upgrades are triggered by 2–3 things.
     I-don't-know: "I just want to know" is the catch-all.

Q5.  "Roughly how big is your home?"  (same as A1.Q4.)

Q6.  "How do you heat your home today?"  (same as A1.Q5.)

Q7.  "What's already in your home?"  (same checklist as A1.Q6.)

Q8.  "What are you adding now — or planning to add in the next
      5 years?"
       Two-column UI:
         ┌─ Adding now ─────────────┐  ┌─ Maybe in 5 years ───────┐
         │ ☐ EV charger             │  │ ☐ Second EV charger      │
         │ ☐ Hot tub / pool         │  │ ☐ Heat pump              │
         │ ☐ Heat pump              │  │ ☐ Suite                  │
         │ ☐ Suite                  │  │ ☐ Workshop / garage      │
         │ ☐ Electric range upgrade │  │ ☐ Solar / battery        │
         │ ☐ Tankless water heater  │  │                          │
         └──────────────────────────┘  └──────────────────────────┘
     Why: The whole-home recalc + future-loads section that's unique
          to this scenario (per journey map §4 IA implications).
     I-don't-know: Both columns can be left empty — the verdict will
          size to current home only and note "no future loads added."

Q9.  "Do you happen to have a year of BC Hydro bills handy?"
       ◯ Yes — I can enter my peak month
       ◯ No / skip
     Why: Rule 8-106(8) demonstrated-load path is highest-value here
          because the user is sizing, not verifying. Promote it.
     I-don't-know: skip — proceed with Rule 8-200(1) calc only.

→ VERDICT  (multi-tier comparison: "Your home needs at least X amps.
            Here's how each common service size compares.")

           ┌──────────────────────────────────────────┐
           │  100 A  ✗  exceeds capacity by 32 A      │
           │  200 A  ✓  comfortable (29% headroom)    │
           │  320 A  ✓  lots of headroom (56%)        │
           │  400 A  ✓  available in your area? check │
           └──────────────────────────────────────────┘
```

**Cadence:** 8–9 questions plus optional Q9. Longer than A1 because the user is doing a whole-home recalc, but each question is short.

---

### 3.5 Scenario D4 — "The city asked me for a load calc"

This scenario is **a diagnostic, not a calculator**. The user doesn't know which calculation they need, only that someone told them to do one. The flow's job is to **route them to the right scenario** — quickly, gently, without making them feel dumb for not knowing.

```
Intro card: see §5.5 for copy.

Q1.  "What's the renovation about?"
       ◯ I'm adding an EV charger          →  reroute to A1
       ◯ I'm adding a hot tub or pool      →  reroute to A2
       ◯ I'm adding a basement / garden
            suite (or making one legal)    →  reroute to B1
       ◯ I'm upgrading my panel /
            electrical service             →  reroute to C1
       ◯ Major renovation — kitchen, full
            addition, gut job              →  reroute to D1
       ◯ Building new                       →  reroute to D2/D3
       ◯ Honestly, I don't know — the city just told me

Q2.  (Only if "honestly, I don't know")
     "Okay — let's narrow it down. What did the city or your contractor
      mention?"
       ◯ "Panel upgrade" / "service upgrade"   →  C1
       ◯ "Secondary suite" / "ADU"             →  B1
       ◯ "EV" / "Level 2 charger"              →  A1
       ◯ "Permit application" / "plan review"  →  ask Q3
       ◯ I don't remember

Q3.  (Only if "permit application" or "I don't remember")
     "Do you have the permit application in front of you?"
       ◯ Yes — I'll find the line about electrical
              [text input: paste it here, we'll parse keywords]
       ◯ No — skip
       ◯ I can call the city later

  → If still no scenario identified after Q3, route to the default
    full Section 8 wizard (Cluster D1 — major renovation flow), with
    a gentle note: "We'll walk you through a full home calculation —
    this works for most permit requests, and you can always change
    direction later."
```

**Cadence:** 1–3 questions before hand-off to a real scenario flow. The whole point of this scenario is to be **fast** and **forgiving**.

**Why include this as a top-5:** Per the journey maps, the *trigger* for many homeowners is "the city told me." This is the most ambiguous front door — and if it doesn't exist, those users bounce. It's load-bearing for trust ("the tool understood my situation even though I didn't").

---

### 3.6 Cross-cutting branching primitives

These appear inside multiple flows and should be implemented as **shared modules**:

1. **Postal-FSA capture** (always Q1, all flows).
2. **Dwelling-type triage** (Q2 in A1/A2/A3/C1; Q3 in B1) — the suite-vs-no-suite question, in plain language.
3. **Existing-panel-size question with helper** (Q3 in A1; Q4 in B1; Q3 in C1).
4. **Floor-area question with slider + BC Assessment lookup** (Q4 in A1; Q5 in B1; Q5 in C1).
5. **Heating-type question** (Q5 in A1; Q6 in C1). Note: triggers the "heating vs AC, the larger of" rule downstream — but never surfaces that phrase.
6. **Existing-loads checklist with BC-defaults pre-population** (Q6 in A1; Q7 in B1; Q7 in C1).
7. **Demonstrated-load offer** (Q8 in A1; Q9 in C1; suppressed in B1, B2, D2). Phrased as "do you happen to have…" not "do you want to use Rule 8-106(8)."
8. **Calc-type transition banner** (fires whenever a suite answer pushes the calculation from Rule 8-200(1) to 8-200(2) inside a non-suite scenario).

---

## 4. Graceful "I don't know" handling

The single most important UX commitment in this tool is that **"I don't know" is a legitimate answer to every question**. The branching flows above already embed this; this section catalogues the input-level details.

### 4.1 The "I don't know" pattern library

Every input that a homeowner might not know gets **one of three fallback patterns**. The pattern is determined by the question's risk profile.

| Pattern | When to use | What it does |
|---|---|---|
| **P1 — Sensible default with notice** | Question has a defensible BC-typical default value and the math is forgiving | Pre-fill the default, mark the field with a small "estimated" badge, surface the assumption on the verdict screen |
| **P2 — "Help me figure this out" modal** | Question has a knowable answer the user can find with help (panel size, floor area) | Inline modal with photo guide, deep links to BC Assessment, plain-text instructions |
| **P3 — Conservative-direction default** | Question has no good default and getting it wrong is expensive | Pick the value that produces the *most cautious* verdict (i.e. smallest claimed capacity, largest claimed load), tag the verdict with a "we made a conservative assumption — confirm with your electrician" note |

### 4.2 Catalogue — per critical input

| Input | Pattern | The "I don't know" behaviour |
|---|---|---|
| **Postal code / FSA** | P1 | Default to Lower Mainland BC Hydro defaults. Surface: "We assumed Lower Mainland — change if you're elsewhere in BC." |
| **Dwelling type (suite or no suite)** | P2 → P3 | If the user clicks "Other / not sure," ask the one-question follow-up: *"Is there a second kitchen and bathroom anywhere in the building?"* If they still don't know, default to "no suite" (P3, less conservative — but the alternative would silently change the calc type, which is worse than missing it). Note this assumption prominently on the verdict and offer a "I have a suite — recalculate" button. |
| **Existing panel size** | P2 → P3 | P2 first: open the photo-guide modal showing where the main breaker label is, with three example photos (100 A label, 200 A label, 60 A label) and a "what to look for on your hydro bill." If they still don't know, P3: assume **100 A** (the conservative direction — returns the tightest verdict and surfaces the upgrade question rather than hiding it). The verdict ribbon includes: "We assumed a 100 A service — confirm by checking your main breaker." |
| **Floor area (m² / sq ft)** | P1 (with P2 escape) | Slider defaults to BC median single-family (~ 1,800 sq ft for SFD; ~ 600 sq ft for suite). P2 escape: "Look it up on BC Assessment" deep link with the user's postal code pre-filled. The basic load is per-m² — getting this wrong by ±20% moves the verdict only marginally, so P1 is safe. |
| **Heating type** | P3 | If unknown, assume **electric baseboard** (the conservative direction — highest demand factor). Verdict ribbon: "We assumed electric baseboard heating — if you have gas, your verdict will be even more comfortable." This *under-promises and over-delivers* on the verdict, which is the right asymmetry. |
| **Heating load (kW)** | P1 | Don't ask. Derive from floor area + heating type using BC-typical defaults (e.g., 60 W/m² for baseboard-heated homes). Expose the derived value in the electrician-mode worksheet; hide it in homeowner mode. |
| **Range / cooktop wattage** | P1 | Pre-fill 12 kW (code default per Rule 8-200(1)(a)(iii)). Only ask for nameplate if the user explicitly toggles "use actual nameplate." |
| **Dryer load** | P1 | Pre-fill 5.5 kW (BC-typical electric dryer). Toggle to override. |
| **Water heater type** | P3 | If unknown, assume **electric tank** (the conservative direction). Verdict ribbon notes the assumption. |
| **Suite presence / size** | P2 → conservative default | P2: short follow-up "is there a second kitchen + bathroom in the building?" If the user says "I'm not sure if it counts," default to **suite present** and use **600 sq ft 1-bedroom suite defaults** (this is the conservative direction — adds a unit to the calc rather than missing one, and the verdict explains: "We treated the lower level as a suite — if it isn't, your headroom is greater than shown."). |
| **EV charger model / amperage** | P1 | "Use a typical Level 2 (48 A, 11.5 kW)" is the default choice in the product picker. Conservative because 48 A is the high end of common BC installs. |
| **Hot tub spec** | P1 | "Standard 40 A hot tub" is the default. |
| **BC Hydro 12-month peak** | Suppressed (not solicited) | Only offered as "do you happen to have a year of BC Hydro bills handy?" — opt-in. If "no," the demonstrated-load column is silently omitted from the verdict. No penalty for not having it. |
| **Future loads (Q8 in C1)** | P1 | Both columns can be empty. Verdict notes "no future loads added — verdict reflects current and immediate-renovation loads only." |
| **Existing connected loads checklist** | P1 | Pre-populated with BC-typical defaults based on dwelling type + heating type. User unchecks what they don't have, rather than building the list from scratch. |
| **Permit purpose (D4 routing)** | P2 → conservative fallback | If the user cannot identify their scenario after Q3 of the D4 flow, route to the full Section 8 wizard (the most generally-applicable path). |

### 4.3 The verdict-screen "assumptions ribbon"

Every conservative-direction P3 assumption made silently during the flow is surfaced on the verdict screen in a single **assumptions ribbon**, e.g.:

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

Each `[confirm]` link takes the user back to the question with the answer pre-selected, ready to change. Confirming or changing an assumption re-runs the verdict in-place — no full reload.

This is the **trust contract**: the tool will guess on your behalf when you don't know, it will always guess in the conservative direction (toward making your service look smaller, not larger), and it will tell you exactly which guesses it made.

---

## 5. Scenario framing copy

The copy that appears at the top of the tool when a scenario is selected. Each one follows the **acknowledge → set expectations → reassure** structure, in 1–2 sentences.

### 5.1 EV charger (A1)

> **Adding an EV charger.**
> We'll ask a few quick things about your home and the charger you're adding, then tell you whether your existing electrical service can handle it — or how much bigger a service you'd need. No electrical knowledge required; just answer what you know and we'll handle the rest.

**Voice notes for content:**
- "Existing electrical service" not "service ampacity."
- "How much bigger a service you'd need" sets the expectation that an upgrade is a possible outcome, without making it sound inevitable.
- "Just answer what you know" is the trust signal that "I don't know" is allowed.

### 5.2 Secondary suite (B1)

> **Adding a basement or secondary suite.**
> Because a suite counts as a second home for electrical purposes, we'll ask about both your main home and the suite separately — and tell you whether your existing electrical service can support both. You don't need to know any code rules; just tell us what's already in the home and what's going in the suite.

**Voice notes:**
- "Counts as a second home for electrical purposes" pre-announces the calc-type structure (two units) without saying "row housing" or "Rule 8-200(2)."
- The two-column structure of the questions is foreshadowed: "main home and the suite separately."
- Explicit "you don't need to know any code rules" — the homeowner has just selected the scariest scenario tile and needs the most reassurance.

### 5.3 Hot tub or pool (A2)

> **Adding a hot tub, spa, or pool.**
> We'll ask about your home and the hot tub or pool equipment you're adding, then tell you whether your existing electrical service has room for it. If you don't have the hot tub picked out yet, that's fine — we can use a typical size and you can come back later.

**Voice notes:**
- "Hot tub, spa, or pool" — three vocabulary entry points, because users describe the same thing three different ways.
- "Don't have the hot tub picked out yet, that's fine" — explicit permission to use the tool *before* purchase, which is when this audience actually opens it.

### 5.4 Service upgrade — 100 A → 200 A (C1)

> **Sizing a service upgrade.**
> Instead of just asking "is your panel big enough," we'll figure out the *smallest* service size that fits your home — including any new loads you're planning now or in the next few years. This works as a second opinion if an electrician has already quoted you, or as a starting point if you haven't called one yet.

**Voice notes:**
- The flip in framing — "the smallest service size that fits your home" — names the verdict structure explicitly (sizing, not yes/no).
- "Second opinion" addresses the journey-map finding that homeowners often arrive defensively, already quoted an upgrade.
- "Starting point if you haven't called one yet" makes the tool useful at *both* ends of the homeowner's journey.

### 5.5 "City asked for a load calc" (D4)

> **The city asked for a load calculation? Let's figure out what you actually need.**
> A "load calculation" is just a document showing the city that your electrical service is big enough for your renovation. We'll ask a couple of quick questions to figure out what kind of project you have, then walk you through the right version of the calculation. You don't need to know any electrical code — that's our job.

**Voice notes:**
- The opening sentence acknowledges the user's actual mental state ("the city asked for X, what is X?").
- A one-line definition of "load calculation" — first time the user encounters the term as a *concept* rather than a label. Defines it by **purpose** ("a document showing the city…"), not by **method**.
- "A couple of quick questions to figure out what kind of project you have" sets the expectation that the flow is short and diagnostic, not yet a real calculation.

---

## 6. IA handoff — what Tasks #4, #5, and #6 inherit from this

To make the picker / branching / framing system live, the downstream tasks need:

1. **A scenario state object** that persists through the flow:
   ```
   {
     scenario_id:        "ev_charger" | "secondary_suite" | …,
     calc_type:          "single_dwelling_8_200_1" | "row_housing_8_200_2" | "demonstrated_load_8_106_8",
     mode:               "homeowner" | "electrician",
     dwelling_subtype:   "detached_no_suite" | "detached_with_suite" | "row_housing" | "lock_off",
     assumptions:        [ { field, value, source: "default" | "user" | "conservative", visible_on_verdict } ],
     answers:            { …raw user inputs… }
   }
   ```
   Mode flips never touch `answers` or `calc_type` — only labels. Calc-type transitions are explicit, announced, and recorded in `assumptions`.

2. **A shared question-module catalogue.** The eight cross-cutting modules in §3.6 are reusable React (or equivalent) components with consistent "I don't know" handling, photo-guide helpers, and conservative-default behaviour. Tasks #4 and #5 should treat them as primitives, not reimplement them per scenario.

3. **An assumptions surface contract.** Anywhere the tool assumes a value on the user's behalf, that assumption is (a) tagged in `assumptions[]`, (b) surfaced on the verdict in the assumptions ribbon (§4.3), and (c) one-click reversible from the verdict screen. This is the trust contract.

4. **A calc-type transition primitive.** When a non-suite scenario reveals a suite mid-flow, the same banner UI (copy + animation + math-impact summary) fires in all scenarios. Treat this as a shared component — it's the single highest-stakes UI moment in the tool.

5. **A scenario-router for D4.** The "city asked me" diagnostic flow is the only one whose terminal state is *another scenario flow*, not a verdict. Its router needs a graceful "I still don't know" fallback that lands on the major-renovation full-Section 8 path.

---

## 7. Open questions for the team

Surfacing these for sprint-synthesizer consolidation, not for resolution in this doc:

1. **Lock-off units (B3) vs. legal suite.** Should the tool make this determination, or always defer to "ask your municipality"? The CEC definition of "dwelling unit" hinges on independent kitchen + bath, but municipalities have stricter zoning definitions. Recommendation: tool handles the *electrical* classification (kitchen + bath = treat as 2-unit calc); copy makes clear the municipality is the final authority on whether it's a *legal* suite.
2. **"I haven't picked a hot tub yet" (or EV charger).** Should this scenario *block* a permit-ready verdict, or produce one with a "based on a typical model" caveat? Recommendation: produce the verdict with the caveat. The PDF clearly states "calculation assumes a typical 40 A hot tub — recalculate if your actual hot tub differs."
3. **D4's terminal fallback.** Today we route to "major renovation full Section 8." Should we instead route to "service upgrade sizing (C1)" since the city's most common ask is around panel capacity? Recommendation: full Section 8 is safer (it captures both cases), but C1's framing is more accurate for the most common reason a city asks. Test both with users in the next round.
4. **Mode toggle position.** Per `02-mental-models-and-vocabulary.md` IA implications, mode is a top-level toggle. Where does it live relative to the scenario picker — *before* (homeowner picks a tile in their mode) or *above* (always visible, can flip mid-flow)? Recommendation: above and persistent; mode flips never lose data.
5. **Should "I'm an electrician" be a tile or a textual fast-path?** The current design puts it as a textual link below the tiles (a tile would feel cluttered and tilt the visual hierarchy toward FSRs, which is the wrong default). But this is testable. Recommendation: textual fast-path; revisit if FSR adoption is low.

---

*— end of Task #3 deliverable —*
