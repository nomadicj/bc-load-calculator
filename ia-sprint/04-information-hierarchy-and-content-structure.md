# Task #4 — Information Hierarchy and Content Structure

**Sprint:** IA design sprint, BC Residential Electrical Load Calculator (2024 BCEC)
**Owner:** ia-lead
**Status:** Final
**Companions:** `01-user-journey-maps.md`, `02-mental-models-and-vocabulary.md`

This document defines the complete information architecture for the calculator PWA. It builds directly on the journey maps (Task #1) and vocabulary system (Task #2). All naming follows Task #2's bridge-label patterns and forbidden list. All architectural commitments from Task #1 §E are honoured here.

---

## 0. Foundational decisions inherited from research

These are not re-litigated below; they are *premises* of the IA:

1. **One canonical wizard, two skins.** A single calculation engine + one screen inventory, presented as **Homeowner mode** (Guided wizard, plain language, scenario-led) or **Electrician mode** (Expert single-page, technical labels, blank-Section-8 fast path).
2. **The mode toggle flips both axes at once** — audience language *and* interaction pattern. There is no "Guided + technical labels" or "Expert + plain language" — those are configuration noise we explicitly reject. The toggle is a single switch.
3. **All persisted data is mode-agnostic.** The user can flip modes mid-flow without losing a value. Only labels and density change.
4. **The verdict is the product.** Every other screen exists to feed a trustworthy verdict.
5. **Scenario tiles configure defaults on the same engine** — they are not separate calculators.
6. **Calc-type transitions** (single → row-housing, single-load → service-upgrade) must be **announced, reversible, and explained** in both modes.
7. **EVSE-at-100% is a single shared explainer module** — same content, both modes, surfaced wherever EVSE is touched.

Throughout the document, **[H]** marks screens or content visible in Homeowner mode, **[E]** in Electrician mode, **[H+E]** in both.

---

## 1. Screen Inventory / Sitemap

```
ROOT
│
├── 0. Splash / Offline status [H+E]
│       PWA boot, offline indicator, last-sync time, "open last project" affordance
│
├── 1. Landing / Home [H+E]
│     ├── 1.1 Homeowner hero — "Find out if your home can handle [renovation]" [H]
│     ├── 1.2 Electrician shortcut — "Start a blank Section 8 calc" [E]
│     ├── 1.3 Mode toggle (Homeowner ⇄ Electrician) [H+E]
│     ├── 1.4 Resume saved project [H+E]
│     └── 1.5 First-run welcome / one-time mode picker [H+E]
│
├── 2. Scenario selection — "What are you renovating?" [H primary, E optional]
│     ├── 2.1 Scenario tiles [H]
│     │     • Adding an EV charger
│     │     • Adding a basement / secondary suite
│     │     • Adding a hot tub, pool, or spa
│     │     • Upgrading my panel (100A → 200A, etc.)
│     │     • New build
│     │     • Permit office told me I need a load calc
│     │     • Something else
│     ├── 2.2 Blank Section 8 / new project [E]
│     └── 2.3 Switch into scenario after start (Expert can tag a scenario) [E]
│
├── 3. Project setup [H+E]
│     ├── 3.1 Project nickname (Homeowner) / Project name (Electrician)
│     ├── 3.2 Site address (postcode autofill, offline cache)
│     ├── 3.3 Applicant & permit block [H collapsed, E expanded]
│     │       Name, FSR #, contractor, AHJ, permit #, calc date
│     ├── 3.4 Calculation type — auto-selected, editable
│     │       (Single dwelling / Single + suite / Row housing / Demonstrated load)
│     └── 3.5 Code edition footer (CSA C22.1-26, locked)
│
├── 4. Home profile / Dwelling configuration [H+E]
│     ├── 4.1 Dwelling type (detached / duplex / triplex / row / new build)
│     ├── 4.2 Heated floor area per unit (sq ft ↔ m² toggle)
│     ├── 4.3 Number of units (row housing only)
│     ├── 4.4 Existing service size (panel size today)
│     ├── 4.5 Demonstrated-load eligibility check [H+E]
│     │       Triggers an alternate path; gated to detached SFD without suite
│     └── 4.6 Calc-type transition banner (when suite added) [H+E] ← see §4
│
├── 5. Load entry [H+E]
│     │   In Electrician mode: one scroll, all visible.
│     │   In Homeowner mode: 8 wizard steps, one section at a time.
│     ├── 5.1 Existing-loads block [H+E]
│     │     ├── 5.1.a Basic load (auto from floor area)
│     │     ├── 5.1.b Electric range / cooktop
│     │     ├── 5.1.c Clothes dryer
│     │     ├── 5.1.d Water heater
│     │     ├── 5.1.e Space heating + A/C interlock
│     │     ├── 5.1.f Cooling / A/C
│     │     └── 5.1.g Other large loads (>1500 W) — pool/spa lives here OR §5.2
│     ├── 5.2 New (renovation) loads block [H+E]
│     │     ├── 5.2.a EVSE — with EVSE-at-100% explainer
│     │     ├── 5.2.b Hot tub / pool / spa — product picker [H] / numeric [E]
│     │     └── 5.2.c Other new loads
│     ├── 5.3 Per-unit load entry (when suite/row-housing) [H+E]
│     │       Labels: "Main home" / "Suite" in [H]; "Unit 1" / "Unit 2" in [E]
│     └── 5.4 Future / planning-ahead loads [H+E]
│             Only surfaced in service-upgrade scenario
│
├── 6. Verdict / Results [H+E]    ← see §5 for full hierarchy
│     ├── 6.1 Verdict line (✅ / ⚠ / ❌)
│     ├── 6.2 Key numbers (calculated load, service used %, headroom)
│     ├── 6.3 Multi-tier comparison [H+E, prominent in service-upgrade]
│     │       "Your load fits in:  100A ✗ / 125A ✗ / 200A ✓ / 320A ✓ / 400A ✓"
│     ├── 6.4 Warnings (EVSE TSBC, 400A restriction, AHJ, professional resp.)
│     ├── 6.5 "How we got there" entry point → §7
│     └── 6.6 Next-step CTA  (Export PDF / Save & share / Send to electrician)
│
├── 7. Detailed calculation breakdown [E inline, H expand-on-demand]
│     ├── 7.1 Load-by-load table with demand factors and rule citations
│     ├── 7.2 Per-unit subtotals (suite/row-housing)
│     ├── 7.3 Demand factor application steps
│     ├── 7.4 Conversion math (W → kW → A @ 240 V)
│     └── 7.5 Rule citation index (jump to text)
│
├── 8. Conductor sizing [H summary, E full]
│     ├── 8.1 Recommended copper conductor
│     ├── 8.2 Recommended aluminum conductor
│     ├── 8.3 Ampacity table reference (Table 2 / Table 4) [E]
│     └── 8.4 Derating notes (insulation, raceway, temperature) [E]
│
├── 9. Hand-off / Export [H+E]
│     ├── 9.1 PDF preview — 8 required sections A–H
│     ├── 9.2 Sections A–H completeness checklist (mandatory)
│     ├── 9.3 Mandatory regulatory notices preview
│     ├── 9.4 FSR identity & signature block [E primary]
│     ├── 9.5 Homeowner-friendly summary PDF (parallel export) [H]
│     ├── 9.6 "Send to your electrician" share link [H]
│     ├── 9.7 Find-an-electrician CTA (when verdict is ⚠ or ❌) [H]
│     ├── 9.8 Download / Print / Email-to-AHJ (queues offline)
│     └── 9.9 JSON export (for reopening in other tools) [E]
│
├── 10. Saved projects [H+E]
│     ├── 10.1 Project list (nickname, address, date, status, mode last used)
│     ├── 10.2 Duplicate / rename / delete
│     └── 10.3 Filter by scenario / AHJ
│
├── 11. Account & settings [H+E]
│     ├── 11.1 Profile (FSR #, contractor info, default AHJ) [E primary]
│     ├── 11.2 Mode preference (default Homeowner / Electrician)
│     ├── 11.3 Units (sq ft ↔ m², °C ↔ °F) [H]
│     ├── 11.4 Code edition (CSA C22.1-26, editable for legacy)
│     ├── 11.5 Offline sync / storage usage
│     └── 11.6 Sign out / Delete data
│
└── 12. Help & explain [H+E]    (delivered contextually; this is the index)
      ├── 12.1 Concept index (demand factor, ampacity, EVSE, etc.)
      ├── 12.2 Rule reference index — jump from any citation
      ├── 12.3 Glossary (bridge-label table from Task #2)
      ├── 12.4 BC-specific notices (EVSE TSBC, 400A, AHJ variation)
      ├── 12.5 "Where to find this" library — photos for nameplate locations [H]
      ├── 12.6 Common-product picker library (EVSE / hot tub / range) [H]
      └── 12.7 About / version / offline status
```

### Mode availability delta (only where modes differ meaningfully)

| Screen | Homeowner mode | Electrician mode | Notes |
|---|---|---|---|
| 1.1 / 1.2 Landing CTA | Hero with scenario tiles | "Start blank Section 8" prominent | Same screen, primary CTA flipped |
| 2. Scenario selection | Required gate | Optional tag/filter | Electrician can bypass |
| 3.3 Applicant block | Collapsed by default | Expanded by default | FSR # is required for E export |
| 4. Home profile | Plain-language defaults shown ("typical for a 1990s house") | Code-default sources cited inline | Same field, different sourcing prose |
| 4.5 Demonstrated load | "Do you have a year of BC Hydro bills?" | "Use Rule 8-106(11) demonstrated load" | Same toggle |
| 5.x Load entry | One step per category, plain labels | Single scroll, technical labels with rule cites | Same fields, same data |
| 5.2.a EVSE explainer | Paragraph with bathtub-metaphor framing | One-line "100% per BC enforcement, Rule 8-202(3)(d) [TSBC]" | Same data note, different density |
| 5.2.b Hot tub input | Product picker (small/medium/large + brand list) | Numeric A/kW with continuous-load flag | Same engine field |
| 7. Detailed breakdown | Collapsed "Show the math" panel | Always inline | Identical content |
| 8.4 Derating notes | Hidden, link to help | Inline | |
| 9.5 Homeowner-friendly PDF | Always exported alongside main PDF | Optional checkbox | |

---

## 2. Content Hierarchy — Six Key Screens

Hierarchy levels:
- **P1** — always visible above the fold, no interaction
- **P2** — visible without interaction but below the fold or in a side panel
- **P3** — one interaction away (expand, tap, hover)
- **P4** — hidden until requested (modal, drawer, help layer)

### 2.1 Scenario selection — "What are you renovating?"

| Level | Content |
|---|---|
| **P1** | Heading: "What are you renovating?" [H] / "New project — select calculation type" [E] · 4 large scenario tiles (EV / Suite / Hot tub / Panel upgrade) · Mode toggle (top-right) |
| **P2** | Secondary scenarios row: New build · "Permit office told me to" · Something else · Resume saved project · For Electrician mode: prominent "Start blank Section 8" card |
| **P3** | Per-tile micro-framing on hover/tap: 1-sentence "what this means for you" copy (owned by Task #3 / service-designer) |
| **P4** | Help modal: "Why does this matter?" — explains scenarios route to different CEC calculation paths and configure smart defaults |

### 2.2 Project setup

| Level | Content |
|---|---|
| **P1** | Site address (postcode autofill) · Project nickname/name · Calculation date (defaults today) |
| **P2** | AHJ (auto-suggested from postcode) · Permit # (optional) · Calculation type chip (auto-selected, editable, e.g., "Single dwelling — Rule 8-200") |
| **P3** | Applicant block [H collapsed / E expanded]: name, FSR #, contractor · "Why we ask" inline link per field |
| **P4** | AHJ picker modal · Code edition selector · Help: "What's an AHJ?" · Help: "Where do I find my FSR number?" [E] |

### 2.3 Load entry (pattern, illustrated with Space Heating)

| Level | Content |
|---|---|
| **P1** | Category title (bridge label per Task #2 §4.2): "Heating" [H] / "Space heating — Rule 62-118" [E] · One-line plain summary · Primary input · Live running-total chip ("Current total: 142 A of 200 A") |
| **P2** | Sub-inputs (kW per zone, control type, interlock with A/C) · Heating-type picker (baseboard / forced air / heat pump / mixed) · Source toggle: "Code default" ↔ "Measured / nameplate" [E primary, H hidden by default] |
| **P3** | Demand factor explainer expand ("First 10 kW at 100%, remainder at 75% — Rule 62-118") · "I don't know — estimate from floor area" helper [H] · Photo-of-nameplate camera capture (PWA) · "Where to find this" inline help with photos [H] |
| **P4** | Full Rule 62-118 modal · "Why heat pumps are different" explainer · Common-mistake warning ("Don't forget garage heater") · Override-default audit trail ("you set this manually") [E] |

### 2.4 Verdict / Results

> See §5 for the full content hierarchy treatment. Summary table here.

| Level | Content |
|---|---|
| **P1** | **Verdict line** in plain language [H] / numeric headline [E] · Status badge ✅/⚠/❌ · Headroom / utilization in one phrase · Primary CTA (Export / Find an electrician / Save) |
| **P2** | Key numbers (calculated load A, minimum required A, recommended service size, headroom A) · Multi-tier service-size comparison · Active warnings count · Calc-type announcement chip ("This is a multi-unit calc because of the suite") |
| **P3** | "Show the math" expand → §7 breakdown · Per-category contribution bars · Per-warning expand · "What changed?" link if user edited an input |
| **P4** | Full CEC rule citations · Conductor table reference · "Edit a load" deep-links · Sensitivity view ("what if I added a 48 A EV charger?") · Send-to-electrician link generation |

### 2.5 Detailed calculation breakdown

| Level | Content |
|---|---|
| **P1** | Calculation type banner ("Single dwelling — Rule 8-200(1)" or "Single + suite → row-housing tiers — Rule 8-202(2)") · Final calculated load · Final minimum ampacity |
| **P2** | Load table: Category / Connected load / Demand factor / Calculated load / Rule citation · Per-unit subtotals when suite/row-housing |
| **P3** | Per-row expand: input source ("you entered" vs "code default"), conversion math, edit-this-input deep-link · Rule citation tap → rule excerpt modal |
| **P4** | Full rule text modals · Calculation-type comparison ("What if this were demonstrated load?") · Print-just-this-panel · Override-audit trail [E] |

### 2.6 Hand-off / Export

| Level | Content |
|---|---|
| **P1** | PDF preview thumbnail · Sections A–H completeness checklist · Primary CTA: "Download PDF" [E] / "Send to your electrician" [H] |
| **P2** | Mandatory regulatory notices preview block (non-suppressible) · FSR signature panel [E] / Homeowner summary preview [H] · Share link button |
| **P3** | Per-section expand of PDF content · Email-to-AHJ form (queues if offline) · QR code for sharing · Find-an-electrician sidebar [H, when verdict ⚠/❌] |
| **P4** | PDF page-by-page preview modal · Legal disclaimers · "What goes in each section" help · JSON export [E] |

---

## 3. Dual-Label Naming System

This section operationalises Task #2's vocabulary table, pattern library (A–E), and forbidden list. The tool renders **one** label per element at a time, chosen by mode; the same `field_key` carries the data regardless of which label is showing.

### 3.1 Mode behaviour summary

- **Homeowner mode labels** lead with the plain-language form (Task #2 column 4). Where helpful, the electrician term appears as a small-caps subscript or tooltip (Task #2 Pattern A).
- **Electrician mode labels** lead with the technical form, with a rule citation if applicable. Plain forms are never shown — Dave doesn't need them.
- **Forbidden in Homeowner mode** (per Task #2 §4.3): "ampacity", "demand factor", "connected load", "calculated load", "service entrance conductors", "Rule 8-XXX" as a label, "kVA", "single line diagram".

### 3.2 Top-level sections

| Field key | Homeowner mode label | Electrician mode label |
|---|---|---|
| `scenario` | What are you renovating? | Calculation scenario |
| `project.calcType` | How we'll calculate this | Calculation type (Rule 8-200 / 8-202 / 8-106(11)) |
| `dwelling.type` | Type of home | Dwelling classification |
| `dwelling.area` | How big is your home? | Conditioned floor area per unit (m²) |
| `dwelling.units` | How many separate homes in the building? | Number of dwelling units |
| `loads.existing` | What's already in your home | Existing connected loads |
| `loads.new` | What you're adding | Proposed new loads |
| `loads.basic` | Lighting & outlets allowance | Basic load — Rule 8-200(1)(a)(i) |
| `loads.range` | Stove / oven | Electric range — Rule 8-200(1)(a)(iii) |
| `loads.dryer` | Clothes dryer | Dryer load — Rule 8-200(1)(c) |
| `loads.waterHeat` | Hot water tank | Water heating — Rule 8-200(1)(d) |
| `loads.spaceHeat` | Heating | Space heating + interlock — Rule 62-118 |
| `loads.cooling` | Air conditioning | Cooling load — Rule 8-106(4) |
| `loads.evse` | EV charger | EVSE — Rule 8-202(3)(d) [TSBC] |
| `loads.spa` | Hot tub / pool / spa | Pool/spa load |
| `loads.other` | Other big appliances | Other large loads (>1500 W) — Rule 8-200(1)(e) |
| `results.verdict` | Can your service handle this? | Calculated load vs. service ampacity |
| `results.recService` | Panel size we recommend | Recommended service size |
| `results.conductor` | Wire size to the panel | Service conductor sizing |
| `export.permit` | What to give your electrician | Stamped Section 8 worksheet |

### 3.3 Inputs (representative sample — full table maintained in code as `LABEL_REGISTRY`)

| Field key | Homeowner mode label | Electrician mode label |
|---|---|---|
| `dwelling.area.value` | Square footage of your home (we'll convert) | Conditioned floor area (m²) |
| `dwelling.existing_service.A` | What's your panel size? | Existing service ampacity (A) |
| `loads.range.connected_kw` | Stove power (look on the sticker behind it) | Range nameplate (kW) |
| `loads.dryer.connected_kw` | Dryer power | Dryer nameplate (kW) |
| `loads.waterHeat.type` | Hot water type (tank / tankless / gas) | Water heater type |
| `loads.spaceHeat.connected_kw` | All your electric heat added up | Total connected heating (kW) |
| `loads.spaceHeat.interlocked` | Heat and A/C can't both run at once | Interlocked with cooling per 62-118 |
| `loads.evse.product` | Pick your EV charger (Tesla, Wallbox, Grizzl-E, other) | EVSE selection |
| `loads.evse.connected_kw` | Size of your EV charger | EVSE connected load (kW) |
| `loads.evse.emcs` | Smart charger that backs off automatically | EMCS / load management present |
| `loads.spa.size_class` | Hot tub size (small 30A / medium 40A / large 60A) | Spa nameplate amps |
| `loads.spa.recategorize_other` | (not shown) | Treat as "Other load 25%" per justification |
| `demonstrated.history_kwh` | Last year's electricity use (from BC Hydro bills) | 12-month utility history (kWh) — Rule 8-106(11) |

### 3.4 Outputs and computed values

| Field key | Homeowner mode label | Electrician mode label |
|---|---|---|
| `calc.basicLoad` | Lighting & outlets allowance | Basic load — Rule 8-200(1)(a)(i) |
| `calc.demandFactor.heating` | Heating discount applied | Heating demand factor (62-118) |
| `calc.demandFactor.row` | Multi-unit discount tier | Row housing demand tier (8-202(2)) |
| `calc.continuousUplift` | Continuous-load uplift (×125% for things that run for hours) | 125% continuous-load multiplier |
| `calc.subtotal.kw` | Total electricity demand | Calculated load (kW) |
| `calc.subtotal.a` | Total amps your home would draw at peak | Calculated load (A) |
| `calc.requiredAmpacity` | Smallest panel that's safe | Minimum required ampacity (A) |
| `calc.headroom_a` | Capacity remaining on your service | Available service capacity (A) |
| `calc.utilization_pct` | How much of your panel you'll use | Service utilization (%) |
| `result.serviceSize` | Recommended panel size | Standard service size (A) |
| `result.conductorCu` | Copper wire size to the panel | Service conductor — copper |
| `result.conductorAl` | Aluminum wire size to the panel | Service conductor — aluminum |

### 3.5 Warnings, notices, and transitions

| Notice key | Homeowner mode label | Electrician mode label |
|---|---|---|
| `notice.evse.tsbc` | Heads up: EV chargers don't get the diversity discount in BC right now | TSBC enforcement: EVSE at 100% per pending correction to Rule 8-202(3)(d) |
| `notice.400a` | Some areas don't allow 400 A — check with BC Hydro | BC Hydro 400 A service restriction may apply |
| `notice.ahj` | Your city may have extra rules on top of this | Local AHJ requirements may supersede this calculation |
| `notice.professional` | This is a guide — your electrician has the final word | User responsible for calculation accuracy under CEC |
| `notice.codeEdition` | Based on the 2024 BC Electrical Code | Calculated under CSA C22.1-26 |
| `transition.suite` | Adding a suite changes how we count things — your home is now treated as a multi-unit building (your suite counts as a second unit) | Calc type switched: single dwelling → row-housing tiers per Rule 8-202(2) |
| `transition.demonstrated` | We can use your BC Hydro history instead of adding up every appliance | Switched to demonstrated-load method — Rule 8-106(11) |
| `transition.serviceUpgrade` | Your current service isn't big enough — here's what size you'll need | Existing service inadequate; sizing for new service |

### 3.6 Label rendering rules

1. Expert labels **always** include the rule citation when one applies; Homeowner labels **never** do (the citation lives in the help layer).
2. Homeowner labels avoid units in the label itself — units are inline in the input control or expressed in plain words ("how big", "size of", "amount of").
3. Homeowner labels prefer second-person framing for inputs ("your", "you"); neutral nouns for outputs.
4. Both labels share the same `field_key`. Mode flip is a render concern, never a data concern.
5. No Homeowner label exceeds 40 characters (mobile-first PWA constraint).
6. The "Bridge label" pattern (homeowner-first with electrician term in parens) from Task #2 is reserved for **section headings on shared screens** (e.g., the verdict screen's secondary panel headings) — *not* for individual fields, where the mode-aware label rules above apply.

---

## 4. Navigation Model

### 4.1 Homeowner mode (linear wizard)

```
[Landing] → [Scenario] → [Project setup] → [Home profile] → [Loads 1/8 .. 8/8] → [Verdict] → [Hand-off]
                                                  │
                                          ┌───────┘
                                          ↓ if suite or row-housing detected
                                  ┌─────────────────────────┐
                                  │ Calc-type transition    │   ← see §4.4
                                  │ banner & confirmation   │
                                  └─────────────────────────┘
                                          ↓
                                  resume wizard with per-unit
                                  load entry structure
```

- **Progress indicator** — numbered dots top of screen, current step labeled in plain language (no "Step 4: Demand Factors" — instead "Step 4: Heating"). Tappable backward, not forward.
- **Next** is disabled until required fields on the current step are valid. Invalid fields highlighted inline. A "Why can't I continue?" link explicitly enumerates what's missing.
- **Back** is always available; it never destroys entered data.
- **"I don't know"** is a first-class answer for every input that has a code default or a typical-value pre-fill. Picking it logs the pre-fill as the source.
- **Save & exit** is always present in the header; flushes to local PWA storage and returns to Saved Projects.
- **Skip this section** is offered only where the calc engine accepts zero. Defaults are explicit and shown as ghost text, never silent.
- **Mode toggle** lives in the header and is non-destructive. First switch to Electrician mode in a session shows a one-time "What changes in Electrician mode" hint.

### 4.2 Electrician mode (single scrollable page)

```
┌──────────────── sticky header: project name · mode toggle · save status · FSR # ─────────────────┐
│                                                                                                  │
│  [Project setup] [Home profile] [Loads] [Verdict] [Conductor] [Export]                            │
│   ← anchor links, also a left rail TOC on tablet/desktop                                          │
│                                                                                                  │
│  ... all sections rendered inline, real-time recalculation ...                                    │
│                                                                                                  │
│  ┌── Sticky right rail (desktop) or bottom sheet (mobile) ────────┐                              │
│  │  LIVE VERDICT PANEL                                            │                              │
│  │  Calc type: Single dwelling — 8-200(1)                         │                              │
│  │  Calculated load: 142.3 A   Min ampacity: 142.3 A              │                              │
│  │  Recommended: 200 A         Conductor (Cu/Al): 3/0 / 250 kcmil │                              │
│  │  Warnings: 1 (EVSE TSBC)                                       │                              │
│  │  [Jump to verdict ↓]                                           │                              │
│  └────────────────────────────────────────────────────────────────┘                              │
└──────────────────────────────────────────────────────────────────────────────────────────────────┘
```

- **All sections visible**, no gating; calc engine debounces input and updates the live panel in real time.
- **TOC / anchor nav** lets the user jump to any section. Section IDs are stable for deep links from the breakdown view.
- **Live verdict panel** is the persistent affordance and includes the calc-type chip (so the FSR can see at a glance whether they're in single-dwelling or row-housing math).
- **Blank-section-8 fast path** — a "Start blank" entry from the landing bypasses Scenario selection entirely.
- **Source toggles** — each load row in Electrician mode shows a Code-default ↔ Measured toggle and a cite of where the default came from.

### 4.3 Cross-links (both modes)

- **Verdict → Inputs:** every row in the detailed breakdown table has an "Edit" affordance that deep-links to the originating load entry. In Homeowner mode this jumps the wizard back, preserving forward state.
- **Warnings → Help:** every warning chip has a "Learn more" link that opens the matching entry in Help / Explain (§12) as a side panel (desktop) or modal (mobile) — never a navigation away.
- **Rule citations → Rule text:** any "Rule 8-200(1)(a)" tag is tappable and opens the local rule excerpt (offline-cached) + a link to the BC Code reference (online only).
- **Help → Inputs:** glossary entries that describe an input have an "Edit this input" CTA that deep-links back.
- **Verdict → Find-an-electrician [H]:** when the verdict is ⚠ or ❌, a sidebar links to the contractor-finder.
- **Saved Projects → Resume:** opens the project at the last-edited section in the mode it was last edited in. Switching modes on reopen requires a one-tap confirm.

### 4.4 The calc-type transition (the single most dangerous moment in the IA)

Per Task #1 §E and the team-lead's brief, this gets special treatment. Three triggers warrant an explicit announcement:

1. **Suite added** → single dwelling becomes row-housing-tiered math (Rule 8-202(2)).
2. **Demonstrated-load eligibility detected** → an alternate path becomes available.
3. **Existing service determined inadequate** → service-upgrade sizing mode engages.

For each, the IA treatment is identical in shape:

```
┌──────────────────────────────────────────────────────────────────┐
│  ⓘ  Your calculation just changed.                                │
│                                                                  │
│  Homeowner mode:                                                 │
│    "Because you added a basement suite, your home is now         │
│     treated as a multi-unit building. The math discounts         │
│     things differently. We've adjusted automatically."           │
│                                                                  │
│  Electrician mode:                                               │
│    "Calc type switched: single dwelling → row-housing tiers      │
│     per Rule 8-202(2). Tiered demand factors active."            │
│                                                                  │
│  [What changed?]   [Revert]                                      │
└──────────────────────────────────────────────────────────────────┘
```

Required behaviour:

- **Visible** — surfaced as a banner that the user must acknowledge before continuing in Homeowner mode; surfaced inline-non-modal in Electrician mode (Dave doesn't need a forced acknowledgement).
- **Reversible** — a one-tap "Revert" undoes the input that triggered the transition.
- **Auditable** — appears in the PDF export as a note in Section A (project setup) so the AHJ reviewer sees the transition was deliberate.

### 4.5 Persistent elements

| Element | Homeowner mode | Electrician mode | Notes |
|---|---|---|---|
| Project name + save status | Header | Header | Editable in place |
| Mode toggle | Header | Header | Non-destructive |
| Live verdict chip / panel | Bottom sheet (collapsed) | Right rail / bottom sheet | Tap to expand |
| Progress indicator | Top | — | Wizard only |
| Section TOC | — | Left rail / sticky anchor bar | Electrician only |
| Calc-type chip | In header once non-default | Right-rail panel | Persistent reminder once switched |
| Offline indicator | Header micro-pill (when offline) | Header micro-pill (when offline) | |
| Help launcher | Header "?" | Header "?" | Opens contextual help |
| Mandatory EVSE notice | Above verdict & PDF | Above verdict & PDF | Non-suppressible |

### 4.6 Routing & deep-link rules

- Direct-link to any non-landing screen requires project state; missing state routes to project setup with a deferred-return token.
- Switching modes mid-flow preserves cursor: the user lands at the closest equivalent section in the other mode.
- Browser back behaves like wizard back in Homeowner mode, like normal anchor in Electrician mode.
- Saved projects open in their last-used mode; the mode toggle is one tap away and non-destructive.
- All routes are crawlable for PWA service-worker pre-caching.

---

## 5. Information Priority — The Verdict / Results Screen

The verdict screen is **the product**. Its design must satisfy three audiences simultaneously:

- **Homeowner (Priya):** "Do I need to upgrade my panel? Yes/no, what size, what does this mean for my project?"
- **Electrician (Dave):** "Is this calc correct? Where do the demand factors land? What's the conductor?"
- **AHJ reviewer** (downstream of the PDF): "Does this meet code? Show me the rules."

### 5.1 The verdict layer cake (top → bottom)

```
┌────────────────────────────────────────────────────────────────────────────┐
│  LAYER 1 — THE VERDICT LINE                                                │ ← always visible
│                                                                            │
│  Homeowner mode:                                                           │
│      ✅ Your 200 A service can handle this renovation.                      │
│      (or)                                                                  │
│      ⚠ Your current 100 A panel is close to the edge — see below.          │
│      (or)                                                                  │
│      ❌ Your current 100 A panel isn't big enough. You'll need to upgrade.  │
│                                                                            │
│  Electrician mode:                                                         │
│      142.3 A calculated  →  recommended 200 A service  ✅                   │
│      Calc type: Single dwelling — 8-200(1)                                 │
└────────────────────────────────────────────────────────────────────────────┘
┌────────────────────────────────────────────────────────────────────────────┐
│  LAYER 2 — THE ONE THING THAT MATTERS NEXT                                 │ ← always visible
│                                                                            │
│  Context-determined. Whichever of these has priority:                      │
│   1. Blocking warning (e.g., 400 A restriction, demonstrated-load          │
│      ineligible) — always wins.                                            │
│   2. EVSE TSBC notice (in homeowner-readable form if [H], full cite [E]).   │
│   3. Marginal-pass advisory ("75%+ utilized — limited room for future").    │
│   4. The next-step CTA (Export, Find an electrician, Save & share).        │
└────────────────────────────────────────────────────────────────────────────┘
┌────────────────────────────────────────────────────────────────────────────┐
│  LAYER 3 — THE KEY NUMBERS                                                 │ ← always visible
│                                                                            │
│  Homeowner mode (cards):                                                   │
│    [ How much you'll use ]   [ Headroom left ]    [ Recommended panel ]    │
│    [    71% of 200 A     ]   [     58 A       ]    [       200 A      ]    │
│                                                                            │
│  Electrician mode (table row):                                             │
│    Calc load: 142.3 A   Min ampacity: 142.3 A   Recommended: 200 A          │
│    Cu: 3/0   Al: 250 kcmil   Util: 71%   Headroom: 58 A                     │
│                                                                            │
│  Multi-tier comparison (prominent in service-upgrade scenario):            │
│    100 A ✗   125 A ✗   200 A ✓   320 A ✓   400 A ✓                          │
└────────────────────────────────────────────────────────────────────────────┘
┌────────────────────────────────────────────────────────────────────────────┐
│  LAYER 4 — SHOW THE MATH                                                   │ ← one click in [H],
│                                                                            │   inline in [E]
│  Load-by-load table:                                                       │
│    Category │ Connected │ Demand factor │ Calculated │ Rule                │
│  Per-row Edit deep-link · per-row rule citation modal.                     │
│  Per-unit subtotals shown when suite/row-housing.                          │
└────────────────────────────────────────────────────────────────────────────┘
┌────────────────────────────────────────────────────────────────────────────┐
│  LAYER 5 — ACT ON IT                                                       │ ← always visible
│                                                                            │
│  Homeowner mode:                                                           │
│   [ Download PDF for your electrician ]   [ Find an electrician (if ⚠/❌) ] │
│   [ Save & come back ]                                                     │
│                                                                            │
│  Electrician mode:                                                         │
│   [ Export Section 8 worksheet ]   [ Export client summary ]               │
│   [ Save & share link ]                                                    │
└────────────────────────────────────────────────────────────────────────────┘
```

### 5.2 The #1 thing the user sees

**The verdict line — but framed differently per mode.**

- **Homeowner mode (line 1):** a complete sentence in plain language ending in a clear yes/no/conditional, with the largest type on the page. ✅/⚠/❌ icon to the left.
- **Electrician mode (line 1):** the numeric answer (calculated A → recommended A) with status badge and calc-type chip immediately under it.

This honours the journey-map insight from Task #1: "Homeowner's answer is line 1. Electrician's defensible math is one click below."

### 5.3 The #2 thing the user sees

**Layer 2 — the one thing that matters next.** This is a *priority queue* the IA must support, not a fixed value. Priority order (highest first):

1. **Blocking warnings** — calc impossible, contradictory inputs, demonstrated-load ineligible, 400 A restriction triggered.
2. **Insufficient existing service** — "your current 100 A panel isn't enough" wins #2 even when other warnings are present, because it's the homeowner's actual question.
3. **Mandatory regulatory notices that the user will visibly react to** — EVSE TSBC notice when EVSE > 0; AHJ variation when scenario implies city-specific scrutiny.
4. **Marginal-pass advisory** — utilization ≥ 75% or headroom < 25 A.
5. **The next-step CTA** — default when no warnings.

The calculation engine emits a `verdict_summary` object containing the ordered priority list; the UI binds Layer 2 to the head of that list. No hard-coded "if EVSE then show TSBC notice in slot 2" logic in the view layer.

### 5.4 Homeowner view vs. Electrician view — same data, different presentation

| Element | Homeowner mode | Electrician mode |
|---|---|---|
| Verdict line | Sentence form, panel-size language, plain-language headroom phrase | Numeric: calculated A → recommended A, with calc-type chip |
| Status badge | Large ✅⚠❌ pictogram | Same icon + status text |
| Layer 3 layout | 3 stat cards: "how much you'll use" / "headroom" / "recommended panel" | Inline numeric row with all six values |
| Calculated load presentation | Single number, "Your total demand" | A and kW both, with kVA on hover |
| Demand factors | Hidden in Layer 4; expand-on-demand | Inline column in Layer 4 |
| Conductor sizing | "Wire size: 3/0 copper" with help link | Full Cu and Al, table reference, derating note |
| Rule citations | Hidden by default; surface only via "Why this number?" link | Inline next to every value |
| Warnings | Plain language, expand for detail | Full citation visible |
| Multi-tier comparison | Shown prominently in service-upgrade scenario; collapsed otherwise | Always shown |
| Edit affordance | "Change something" button → returns to wizard | Per-row "Edit" links |
| Layer 5 CTA | "Download PDF for your electrician" + (if ⚠/❌) "Find an electrician" | "Export Section 8" + "Export client summary" |

### 5.5 Where warnings appear

Warning placement obeys these rules (the full surfacing system is owned by interaction-designer / Task #5; this is the IA hookup):

- **Blocking errors** — top of screen, **above the verdict line**, must be cleared to enable Export.
- **Mandatory regulatory notices** (EVSE TSBC, AHJ, professional responsibility): Layer 2 if the queue elevates them; otherwise Layer 3 chip. **Non-suppressible — always rendered on the PDF too.**
- **Conditional warnings** (400 A restriction, marginal pass): Layer 2 if queue-elevated; otherwise Layer 3.
- **Advisory hints** ("you may also need an outdoor disconnect", "garage heater often forgotten"): Layer 4, contextual to the relevant row.

Every warning has the same anatomy: severity icon · short label · expand chevron · "Learn more" link to Help. Same data shape in both modes; only label text (per §3.5) and default-expanded state differ.

### 5.6 The "200 A → CEC rule" trail

This is the single most important navigation path in the tool. It must work in both modes; from §4.3 cross-links:

```
Layer 1: "200 A"
   └─ tap "Why 200 A?" [H] / inline "from 142.3 A calc" [E]
        └─ Layer 4: load table row "Space heating: 12 kW → demand-factored → 9 kW"
              └─ tap rule cite "Rule 62-118"
                   └─ Rule excerpt modal (offline-cached)
                        └─ "View full rule on BC Code" external link (online only)
                             └─ "Edit this input" deep-link back to load entry
```

Three IA requirements that flow from this trail:

1. **Every output number carries provenance metadata.** The calc engine emits, alongside each value, the set of rules and input fields that produced it. The UI uses this to render the trail without hard-coding.
2. **Rule citations are first-class objects** — tappable everywhere they appear, with a single rule-detail surface (excerpt + plain summary + "see this rule applied" backlink).
3. **The trail is bidirectional** — from result → rule, and from rule → "where is this applied in my calc". The latter matters for electricians double-checking the engine and for AHJ reviewers spot-checking the PDF.

### 5.7 Hand-off framing on the verdict screen

Per Task #1 §E commitment 5 ("Hand-off is a first-class stage"), the verdict screen *explicitly* anticipates the next step:

- **Homeowner mode, verdict ✅:** "Send this to your electrician with your permit application. They'll review and sign."
- **Homeowner mode, verdict ⚠:** "Your service may be on the edge — share this with your electrician for a closer look. [Find one ↗]"
- **Homeowner mode, verdict ❌:** "You'll need a service upgrade. Here's what to send your electrician. [Find one ↗]"
- **Electrician mode:** "Export Section 8 worksheet and your stamped homeowner summary, both with your FSR # attached."

These messages live in Layer 5 (Act on it), not as a separate screen — the hand-off CTA *is* the bottom of the verdict screen.

---

## 6. Open hand-offs / dependencies

| Item | Owner | What this doc assumes; what we need confirmed |
|---|---|---|
| Scenario tile copy & framing | service-designer (Task #3) | §1 sitemap §2 and §2.1 hierarchy assume 7 scenarios from the journey maps. Final copy from Task #3 will populate. |
| Layered disclosure model | interaction-designer (Task #5) | The P1–P4 hierarchy in §2 maps onto Layer 0–3 in the disclosure model. We assume a clean mapping. To be confirmed in the synthesis. |
| Warning surfacing rules | interaction-designer (Task #5) | §5.5 defines IA hookups for warnings. The actual surfacing rules (when does a notice elevate to Layer 2 vs. stay in Layer 3) live in Task #5. |
| PDF Section A–H field mapping | sprint-synthesizer (Task #6) | §1.9 Export references "8 required sections A–H" — the synthesis doc should include an explicit on-screen-field → PDF-section table. |
| Find-an-electrician integration | downstream / out of sprint | §1.9.7 and §5.7 reference a contractor-finder CTA. We assume a link target exists; exact integration is post-sprint. |

---

## 7. Summary — Architectural commitments this IA encodes

1. **One canonical wizard, two skins** — single calc engine, single screen inventory, mode toggle as a single switch flipping both language and interaction pattern.
2. **The verdict is the product** — every screen feeds it; the verdict screen has 5 explicit content layers and a priority-queued "what matters next" slot.
3. **Hand-off is a first-class screen** with both an Electrician PDF and a Homeowner-friendly summary, plus an explicit "share with your electrician" path.
4. **Calc-type transitions are announced, reversible, and auditable.**
5. **EVSE-at-100% has a single shared explainer module** that surfaces wherever EVSE is touched, in mode-appropriate density.
6. **Rule citations are first-class objects**, always tappable, with a bidirectional result ↔ rule trail.
7. **Data is mode-agnostic; only labels and density flip** when the mode changes.
8. **Defaults show their work** — every code-default value can be expanded to reveal its source; Electrician mode adds an audit trail when the FSR overrides one.
9. **Mandatory regulatory notices are non-suppressible** in both modes and on the PDF — only their density and tone change.
10. **Saved-project state survives mode flips** and re-opens in the mode last used.

---

*— end of Task #4 deliverable —*
