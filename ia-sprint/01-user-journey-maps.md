# Task #1 — User Journey Maps

**Sprint:** IA design sprint, BC Residential Electrical Load Calculator (2024 BCEC)
**Owner:** ux-researcher
**Audience:** service-designer, ia-architect / interaction designer, content designer
**Status:** Foundation document — feeds Tasks #3, #4, #5, #6
**Companion:** See `02-mental-models-and-vocabulary.md` for vocabulary and dual-label naming.

---

## How to read these maps

Each scenario is mapped through **6 canonical stages**:

1. **Trigger** — what made them realize a load calc is needed
2. **Pre-tool prep** — what they're collecting / worrying about
3. **First contact** — landing, framing, scenario selection
4. **Working through the tool** — inputs, demand-factor handling, edge cases
5. **Verdict** — reading and trusting the output
6. **Hand-off** — what they do with the printout

For each stage and persona we capture:

- **Goal** at this stage
- **Questions they're asking**
- **Emotional state** (mood + intensity)
- **Failure modes** (what could lose them here)
- **IA implication** (what the architecture must do)

A **"Divergence"** row at the end of each scenario calls out where the two personas need *different* things from the tool.

---

## Personas (one-line refresh)

- **FSR / contractor "Dave"** — Licensed electrical contractor, 15+ years field experience, holds a BC Field Safety Representative (FSR) endorsement. Bills time; needs defensible math; signs the permit.
- **Homeowner / renovator "Priya"** — Mid-renovation BC homeowner. Has hired or is about to hire an electrician. Wants a yes/no on whether the renovation she's already planning is going to blow up her panel and budget.

---

## Scenario 1 — Adding an EV charger

> The single most common reason a BC homeowner Googles "load calculation" in 2026.

### 1A. FSR / contractor journey

| Stage | Goal | Questions | Emotional state | Failure modes | IA implication |
|---|---|---|---|---|---|
| **1. Trigger** | Win the EVSE quote | "Is this a 30 A or 48 A install? Will the existing service hold it?" | Routine, transactional | Tool isn't on his short-list of trusted calcs | The tool must be discoverable via Tech Safety BC / TQ / EJTC channels |
| **2. Pre-tool prep** | Estimate site visit time | "What's the panel? What's the meter base? Any sub-panel space?" | Mild, planning mode | n/a (this happens in their head, not in the tool) | Allow a "site visit cheat sheet" print of required inputs *before* he leaves the truck |
| **3. First contact** | Skip onboarding | "Where's the blank Section 8 form?" | Mildly impatient | Forced wizard, no "advanced/blank start" path | Provide a one-click "Start a blank Section 8 calc" entry that bypasses homeowner framing |
| **4. Working through** | Enter measured loads + EVSE @ 100% | "Will it count the 48 A EVSE as 11.5 kW continuous × 100%? Will it apply 125% continuous?" | Focused | Tool defaults EVSE to 25% (wrong for BC), or doesn't expose the 100% rule | EVSE input must explicitly state "100% per BC enforcement" and lock against accidental discounting |
| **5. Verdict** | Confirm service is adequate (or quote upgrade) | "Calculated load? Headroom? Worksheet for the permit?" | Confident | Verdict in plain English only; no Rule citations | Worksheet view with rule numbers in the margin; intermediate totals visible |
| **6. Hand-off** | Attach to permit + send to client | "Can I export a stamped PDF and a copy for the homeowner?" | Done | No FSR field on the export; no shareable client link | FSR identity & contractor # fields on export; separate "homeowner-friendly summary" PDF |

### 1B. Homeowner journey

| Stage | Goal | Questions | Emotional state | Failure modes | IA implication |
|---|---|---|---|---|---|
| **1. Trigger** | Decide whether to buy the EV | "The dealer / install company said 'you might need a panel upgrade' — is that true for me?" | Anxious, project-conditional | Doesn't realize a load calc is even a thing | SEO landing for "do I need a panel upgrade for an EV charger BC" |
| **2. Pre-tool prep** | Find documents she doesn't know how to find | "What's my panel size? Where do I look? What's a 'service'?" | Confused, mildly defensive | Asks for nameplate she can't locate | "Where to find this" inline help on every panel/service field, with photos |
| **3. First contact** | Confirm she's in the right place | "Is this for BC? Is this for homeowners or just pros?" | Cautiously hopeful | Hero copy reads as code reference, not consumer | Plain-language hero: "Find out if your home can handle an EV charger — built for BC homeowners." |
| **4. Working through** | Get through the form | "Why does it want my heating type? Why does the dryer matter?" | Patient but vulnerable to drop-off | Asked for nameplate watts; jargon spike | Pre-filled typical-home defaults; "I don't know" is a legitimate answer |
| **5. Verdict** | Get a yes/no | "Can my panel handle the EV charger or not?" | Bracing for bad news | Verdict hedges with "may need to consult" | Bold ✅/⚠️/❌ verdict, one-line reason, plain-language headroom |
| **6. Hand-off** | Send to an electrician | "What do I do with this PDF?" | Relieved or motivated | No clear next step; no "find an electrician" path | Verdict screen includes "Next steps: send to your electrician" + contractor-finder link |

### Divergence — EV charger scenario

| What diverges | FSR needs… | Homeowner needs… |
|---|---|---|
| **Entry point** | Blank-form fast path | Scenario tile: "Adding an EV charger" with a picture |
| **EVSE explanation** | A one-line "100% per BC enforcement, Rule 8-200" justification | A paragraph: "EV chargers don't get the diversity discount in BC because they run for hours" |
| **Output** | Stamped Section 8 worksheet | Verdict card + a contractor-finder CTA |

### IA implications, EV scenario

1. The EV scenario is the **canonical "single new load on an existing service"** flow. It will be the most-used path; treat it as the gold-standard wizard.
2. The **EVSE-at-100% rule needs its own explainer block** that appears once, contextually, on the EV-load input.
3. The 48 A / 11.5 kW continuous load is a frequent stumbling block — provide a **product picker** ("Tesla Wall Connector, Wallbox Pulsar Plus, Grizzl-E, etc.") that pre-fills correct values for both audiences.

---

## Scenario 2 — Adding a secondary suite

> The most architecturally consequential scenario, because adding a suite secretly upgrades the *type* of calculation from single-dwelling to row-housing tiers.

### 2A. FSR / contractor journey

| Stage | Goal | Questions | Emotional state | Failure modes | IA implication |
|---|---|---|---|---|---|
| **1. Trigger** | Client retrofitting a basement suite | "Is this two dwelling units or one for code purposes?" | Routine | n/a | n/a |
| **2. Pre-tool prep** | Pull the suite plans | "What's the suite's separate range? Heating? Hot water?" | Focused | n/a | Mirror the loads-per-unit structure expected by Rule 8-202 |
| **3. First contact** | Pick the right starting template | "Where's the multi-dwelling / row-housing calc?" | Mildly impatient | Tool only offers single-dwelling on the landing page | Scenario tile and/or a "this becomes a multi-unit calculation" prompt when a suite is added |
| **4. Working through** | Enter two units, apply tiered demand factors | "Will it apply 100% / 65% / 40% / 25% tiers? Will it correctly sum across the two units?" | Concentrated | Tool silently keeps using single-dwelling math | Explicit, visible "switched to multi-unit calculation" indicator with a "why" link |
| **5. Verdict** | Defensible total with both units shown | "Can I see each unit's contribution? Combined load?" | Reviewing | Output collapses both units into a single number with no breakdown | Per-unit subtotals + tiered demand factor math shown |
| **6. Hand-off** | Stamped multi-dwelling worksheet | "Does this PDF make clear it's a two-unit calc?" | Done | Header says "single dwelling" | Worksheet header reflects the calculation type |

### 2B. Homeowner journey

| Stage | Goal | Questions | Emotional state | Failure modes | IA implication |
|---|---|---|---|---|---|
| **1. Trigger** | Legalize / build a basement suite | "Friend / city told me I need a load calc to get the suite permit." | Mildly stressed, money-aware | Doesn't know "secondary suite" is a code term | Scenario tile literally labeled "Adding a basement / secondary suite" |
| **2. Pre-tool prep** | List the suite's appliances | "Does the suite have a separate fridge / range / dryer? Does that matter?" | Confused | Asked to enter "row-housing tier factors" | Hide the tier math; ask only "what's in the suite?" |
| **3. First contact** | Confirm the tool handles suites | "Is this calc the right one if I have a suite?" | Hopeful | Tool framed only for "single homes" | Suite tile is prominent; copy reassures "yes, suites are handled" |
| **4. Working through** | Describe both units | "Why does it want separate loads for upstairs and downstairs?" | Patient, somewhat overwhelmed | Confused by "unit 1 / unit 2" terminology | Use "main home" / "suite" labels (not "Unit 1 / Unit 2") |
| **5. Verdict** | Yes/no on panel + cost ballpark | "Do I need a new panel because of the suite?" | Anxious — high stakes | Verdict doesn't address "because of the suite specifically" | Verdict explains *why* the suite did or didn't push it over |
| **6. Hand-off** | Show to electrician + city | "Is this what the city needs?" | Wants reassurance | No mention of "submit with suite permit" | Hand-off page calls out "give this to your electrician and include with your suite permit application" |

### Divergence — Secondary-suite scenario

| What diverges | FSR needs… | Homeowner needs… |
|---|---|---|
| **Terminology** | "Multi-unit dwelling," "row housing demand factors" | "Main home" and "basement suite" |
| **Transition awareness** | An info-bar acknowledging the calc-type switch | A reassuring "yes, your basement suite counts as a second unit — here's what that means" |
| **Output breakdown** | Per-unit math, tier-by-tier | A single "your home can / cannot support the suite" verdict, with the per-unit math available behind a disclosure |

### IA implications, suite scenario

1. **The calc-type transition is the single most dangerous moment** in the entire IA — silently switching math is a trust-killer for the FSR and a confidence-killer for the homeowner. Both need an explicit announcement, in their own vocabulary.
2. The suite scenario must support **asymmetric units**: a tiny suite + a large main home is the most common BC pattern.
3. **Suite-aware defaults**: the suite is typically (a) electric baseboard heat, (b) electric range, (c) shared laundry or in-suite stacker. Pre-fill these and let the user contradict.

---

## Scenario 3 — Adding a hot tub or pool

> A medium-load scenario that often surfaces unexpected issues — outdoor disconnects, GFCI, dedicated 240 V circuits — that the homeowner is rarely prepared for.

### 3A. FSR / contractor journey

| Stage | Goal | Questions | Emotional state | Failure modes | IA implication |
|---|---|---|---|---|---|
| **1. Trigger** | Quote a hot tub install | "Standard 40 A 240 V tub? Any heat-pump pool equipment?" | Routine | Hot-tub spec sheet missing nameplate | Allow free-form entry by amps OR by kW |
| **2. Pre-tool prep** | Site visit | "Existing service? Distance to panel? Subpanel needed?" | Routine | n/a | n/a (this is a layout issue, not a load-calc one) |
| **3. First contact** | Direct to the load calc | "Same form as EV — just a different new load." | Neutral | n/a | Hot tub / pool / spa is just a new-load row, not a fundamentally different calc |
| **4. Working through** | Enter spa load (often 9.6 kW / 40 A) | "Does it apply the 125% continuous? Does it count at 100% or get diversified into 'other loads'?" | Focused | Tool buries spa under "other loads 25%" without warning | Spa/pool gets its own dedicated row with a default 100% treatment and a "treat as 'other load' instead" toggle for edge cases |
| **5. Verdict** | Standard verdict + headroom | "Does this still fit on the existing 100 A service?" | Confident | n/a | n/a |
| **6. Hand-off** | Permit worksheet | "Hot tub install permit + load calc attached." | Done | n/a | n/a |

### 3B. Homeowner journey

| Stage | Goal | Questions | Emotional state | Failure modes | IA implication |
|---|---|---|---|---|---|
| **1. Trigger** | Bought / about to buy a hot tub | "Hot tub place said 'you need a dedicated 240 V circuit and an electrician.' Now what?" | Excited but nervous | Doesn't realize the install is more involved than they thought | Scenario tile: "Adding a hot tub, pool, or spa" |
| **2. Pre-tool prep** | Find the spa spec sheet | "What is '40 A 240 V'? Where do I find this?" | Frustrated | Asked for amps without explanation | "How to read your hot tub spec sheet" inline help with photo of a typical label |
| **3. First contact** | Confirm tool covers spas | "Is this only for EV chargers?" | Cautiously hopeful | Marketing skewed only toward EVs | Equal visual weight for EV / suite / spa / panel-upgrade tiles |
| **4. Working through** | Pick "hot tub" from a list | "Do I really know my hot tub's wattage?" | Vulnerable | Forced numeric entry only | Product picker for common hot-tub sizes (small 30 A, medium 40 A, large 60 A) |
| **5. Verdict** | Yes/no | "Can my house handle the tub?" | Bracing | Verdict says "depends" without a clear path | Strict ✅/⚠️/❌ verdict; if warning, explain *what* the conditional is |
| **6. Hand-off** | Take to electrician | "Now what?" | Relieved or motivated | n/a | Same hand-off CTA as EV scenario |

### Divergence — Hot-tub / pool scenario

| What diverges | FSR needs… | Homeowner needs… |
|---|---|---|
| **Input method** | Numeric A / kW entry, with continuous-load flag | Product picker by tub size class |
| **Edge-case awareness** | Toggle to recategorize a spa under "other 25%" if justified | Doesn't need to know this exists |

### IA implications, spa scenario

1. **Equal scenario weighting**: the IA cannot privilege EV chargers over spas / pools — homeowners arriving from a hot-tub purchase need to feel just as welcomed.
2. **Continuous-load uplift (125%)** appears here too and should be the *same* explainer module as in the EV scenario — write it once, reuse.
3. **Outdoor / GFCI / bonding** issues are out of scope for a load calc, but a small "you may also need…" sidebar protects the homeowner from a nasty surprise on quote day.

---

## Scenario 4 — Full service upgrade (100 A → 200 A)

> This is the "upstream" scenario — the user has already decided (or strongly suspects) the answer is "yes, upgrade." They use the tool to **size** the upgrade, not to ask whether one is needed.

### 4A. FSR / contractor journey

| Stage | Goal | Questions | Emotional state | Failure modes | IA implication |
|---|---|---|---|---|---|
| **1. Trigger** | Client requesting a service upgrade quote | "Are they upgrading to 200 A standard, or do they need 320/400 A for an EV fleet + heat pump?" | Planning | n/a | Allow proposed-service-size selection separately from current-service-size |
| **2. Pre-tool prep** | Full home assessment | "Every existing + planned load." | Methodical | n/a | Full Section 8 form, not a single-load wizard |
| **3. First contact** | Pick the "full recalc" or "demonstrated load" path | "Can I just use 12-month BC Hydro × 125% (Rule 8-106(11))?" | Calculating | Tool only offers full recalc | Two paths exposed: full recalc OR demonstrated load |
| **4. Working through** | Enter all loads + demand factors | "Will it cleanly compare 100 A vs 200 A vs 320 A against the calc?" | Focused | Tool only outputs one verdict | Output should show "your calculated load fits in: 100A ✗ / 200A ✓ / 320A ✓" |
| **5. Verdict** | Recommend service size + headroom | "What service size do I size the install to?" | Confident | Verdict only confirms "current too small," doesn't recommend new size | Output recommends *minimum* compliant new service size + warns if it's close to the next tier |
| **6. Hand-off** | Service upgrade permit | "Stamped Section 8 + single-line diagram?" | Done | Export missing SLD scaffolding | Provide an exportable Section 8 worksheet; SLD remains the FSR's responsibility but the export should include space for it |

### 4B. Homeowner journey

| Stage | Goal | Questions | Emotional state | Failure modes | IA implication |
|---|---|---|---|---|---|
| **1. Trigger** | Electrician quoted a service upgrade | "Why do I need this? Is it really necessary?" | Skeptical, cost-anxious | Hostile to "trust me, you need it" | Tool framed as "second opinion" — empowering, not overriding the electrician |
| **2. Pre-tool prep** | Gather the data | "What do I even need to know about my home?" | Overwhelmed | Asked for every load all at once | Sectioned form with progress; "save and come back" |
| **3. First contact** | Confirm it's the right tool | "Will this tell me if I really need the upgrade?" | Hopeful, defensive | Tool only asks about new loads | Explicit "I'm thinking about a service upgrade" scenario tile |
| **4. Working through** | Describe whole home + any planned additions | "Why is this asking about future EV chargers I don't have yet?" | Patient | Future-loads section unclear | "Planning ahead" section explicitly labeled "loads you might add in the next 5 years (optional)" |
| **5. Verdict** | Validate the electrician's recommendation | "Was the electrician right? Was 200 A enough or do I need 320 A?" | Anxious-to-relieved | Verdict feels like it's siding with the electrician without showing the math | Plain-English verdict + a "here's why" expandable breakdown |
| **6. Hand-off** | Make a decision | "Do I authorize the quote?" | Resolved | No "send to your electrician for review" path | Verdict screen offers "share this with your electrician" — same hand-off pattern as other scenarios |

### Divergence — Service-upgrade scenario

| What diverges | FSR needs… | Homeowner needs… |
|---|---|---|
| **Mode of use** | Sizing tool (which size?) | Verification tool (do I really need this?) |
| **Demonstrated-load path** | First-class option | Hidden behind "Are you working with a year of BC Hydro bills?" |
| **Output** | Multi-tier comparison + minimum compliant size | Single verdict + "here's what your electrician's quote means" |

### IA implications, service-upgrade scenario

1. **Tool must support sizing, not just verdict.** Output should answer "what size service does this home need?" not just "is the current service big enough?"
2. **Demonstrated-load path** (Rule 8-106(11)) is a real second flow with very different inputs (BC Hydro 12-month peak history) — must be a top-level branch, not a tucked-away option.
3. **"Second opinion" framing** for homeowners — they often arrive defensively, having been quoted an upgrade. The tool's stance should be neutral verification, not advocacy.
4. **Future-loads / "plan ahead"** is unique to this scenario and is the only place where future-state inputs are a primary feature.

---

## Cross-scenario synthesis

### A. Shared journey skeleton

Across all four scenarios both personas pass through the same 6 stages — what differs is the **density of inputs**, the **language**, and the **shape of the verdict**.

```
   ┌────────┐   ┌─────────┐   ┌──────────────┐   ┌──────────┐   ┌──────────┐   ┌──────────┐
   │Trigger │ → │  Prep   │ → │First contact │ → │ Working  │ → │ Verdict  │ → │ Hand-off │
   └────────┘   └─────────┘   └──────────────┘   └──────────┘   └──────────┘   └──────────┘
                                                       ↑
                                                       └── this is where the IA is most volatile
```

### B. The five high-leverage moments (where IA decisions will make or break the tool)

1. **The scenario picker on the landing page.** The first IA decision a user makes. Must support both "blank Section 8" (FSR) and four scenario tiles (homeowner).
2. **The mode toggle (homeowner / electrician).** Affects every label, every default, and every disclosure.
3. **The calc-type transition** when a suite is added — silently shifting math is unacceptable; both audiences need an explicit announcement.
4. **The EVSE 100% explainer** — one shared module that defuses confusion for both audiences for opposite reasons.
5. **The verdict screen.** The most-read screen in the tool. Must answer the homeowner's gating question in one bold line, with the electrician's defensible math one click away.

### C. Failure-mode patterns we observed across personas

| Failure pattern | Where it shows up | Mitigation |
|---|---|---|
| **Jargon spike** ("ampacity", "demand factor") | Anywhere in homeowner mode | Dual labels, tooltips, plain-language headlines |
| **Forced precision** (asking for nameplate when none is at hand) | Existing-loads section | "I don't know" defaults + typical-value pickers |
| **Silent math shift** (calc type changes without telling the user) | Suite & row-housing branches | Explicit transition announcement banner |
| **Hedged verdict** ("may need to consult an electrician") | Output | Categorical verdict + clear next step, not a hedge |
| **Lost work** (browser refresh) | Mid-form | Persistent draft + shareable URL |
| **No hand-off path** | Output | Always offer "share with your electrician" + a way to find one |

### D. Emotional arc (composite, by persona)

```
   FSR (Dave):       ───────────────── flat & competent ─────────────────
                     trigger ── working ── verdict ── handoff           (any spike = a tool defect)

   Homeowner (Priya):
                         anxiety ╲
                                  ╲ relief
                     trigger──prep─wizard──verdict──handoff
                                ╱         ▲
                           confusion peak │
                                   the verdict screen has to land it
```

The homeowner experiences a meaningful **emotional arc** — anxiety on entry, confusion in the middle, relief (or motivation) at the verdict. The electrician should experience a **flat** emotional line; any spike for them indicates the tool got in their way.

### E. Architectural commitments these journeys imply

1. **One canonical wizard, two skins** (homeowner / electrician). Not two separate tools.
2. **Scenario tiles are entry points, not separate calculators.** They configure defaults on the same underlying calc engine.
3. **Calc-type transitions** (single-dwelling → row-housing, single-load → service-upgrade) must be **announced, reversible, and explained**.
4. **The verdict is the product.** Every other screen exists to feed a trustworthy verdict.
5. **Hand-off is a first-class stage**, not a "thank you for using us" afterthought.

---

*— end of Task #1 deliverable —*
