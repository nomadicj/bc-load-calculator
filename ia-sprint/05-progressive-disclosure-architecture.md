# Task #5 — Progressive Disclosure Architecture

**Sprint:** IA design sprint, BC Residential Electrical Load Calculator (2024 BCEC, CSA C22.1-26)
**Owner:** interaction-designer
**Audience:** ia-lead, service-designer, content designer, sprint-synthesizer
**Status:** Foundation document — feeds Task #6 synthesis
**Companions:**
- `01-user-journey-maps.md` (personas, stages, divergences)
- `02-mental-models-and-vocabulary.md` (dual-label naming, forbidden-list, bridge labels)

---

## 0. Operating principles (read before the layers)

Three principles drive every decision below:

1. **The verdict is the product.** Line 1 of the results screen has to answer the homeowner's literal question ("can I do my renovation or not?") with no scrolling and no jargon. The electrician's CEC math is *underneath* that line — never above it.
2. **Same data, different surface.** Guided and Expert modes read from one calculation engine and one persisted record. They differ in *labels, density, and what is collapsed by default* — never in the underlying numbers. Mode is a presentation toggle, not a data branch.
3. **Help is asymmetric in entry, symmetric in substance.** Both audiences eventually need to understand why EVSE counts at 100%. The homeowner reaches it from a plain-language link ("Why doesn't my car charger get the discount?"); the electrician from a citation ("Rule 8-202(3)(d) — pending correction"). The explainer module is the same; only its door changes.

---

## 1. The layering model — 4 disclosure layers

The whole tool — every screen, every input, every output — is organized into exactly four layers. A given piece of information lives at one layer; the mode toggle changes which layers are *open by default*, not which layers exist.

```
  ┌──────────────────────────────────────────────────────────────────┐
  │  L0  ALWAYS VISIBLE — the verdict and the non-suppressibles      │
  ├──────────────────────────────────────────────────────────────────┤
  │  L1  ONE INTERACTION — the "why" behind the verdict              │
  ├──────────────────────────────────────────────────────────────────┤
  │  L2  POWER-USER / MODE TOGGLE — the worksheet                    │
  ├──────────────────────────────────────────────────────────────────┤
  │  L3  EXPERT / ADVANCED — full rule citations and overrides       │
  └──────────────────────────────────────────────────────────────────┘
```

### Layer 0 — Always visible (no user ever has to dig for this)

| Aspect | Spec |
|---|---|
| **What appears** | The verdict line ("Your 100 A service is not enough — you'll need a 200 A upgrade"). The renovation framing ("Adding an EV charger"). The mode toggle. Any **non-suppressible** regulatory notice (EVSE enforcement, professional-responsibility statement). The CSA C22.1-26 (2024) edition stamp. |
| **Who it's for** | Both. The homeowner gets their decision; the electrician gets the headline number and the code edition. |
| **How it's triggered** | Page load. Cannot be hidden, collapsed, dismissed, or suppressed by any mode setting. |
| **Density budget** | ~1 verdict line + ~1 supporting line + 1 regulatory footer line. Anything more is L1. |

### Layer 1 — One interaction (single tap, click, or expand)

| Aspect | Spec |
|---|---|
| **What appears** | The **key numbers** that produced the verdict: total calculated load (A and kW), service ampacity used vs. available, headroom, recommended service size, recommended conductor. Plain-English causal sentence ("your heating and the new EV together push past 100 A"). A single "see the breakdown" affordance. |
| **Who it's for** | The motivated homeowner ("why does it say I need a bigger panel?"), the electrician confirming the result before drilling in. |
| **How it's triggered** | **Guided mode:** A "See the numbers" accordion / "Tap for details" button under the verdict. **Expert mode:** Already open by default; this is L0+L1 fused. |
| **Density budget** | ~5 lines of structured key-value rows. No rule numbers yet. |

### Layer 2 — Two interactions / mode toggle (the worksheet)

| Aspect | Spec |
|---|---|
| **What appears** | The full load-by-load breakdown table (basic load, range, dryer, water heating, space heating, cooling, EVSE, other loads). Demand-factor application steps with their inputs and outputs. Per-unit subtotals for multi-dwelling. Conductor sizing options (copper / aluminum). Inline rule citations as muted footnote-style chips. |
| **Who it's for** | The electrician (default), the curious technically-literate homeowner, the AHJ reviewer reading the saved PDF. |
| **How it's triggered** | **Guided mode:** Tap "See the breakdown" → opens an inline section *or* navigates to a dedicated breakdown screen. **Expert mode:** Open by default on page load. |
| **Density budget** | A table per category; rule citations as chips (`[8-200(1)(a)(iv)]`) not paragraphs. |

### Layer 3 — Expert / advanced (full technical detail)

| Aspect | Spec |
|---|---|
| **What appears** | Full rule citations rendered in long form. The TSBC enforcement note in full. Override controls (replace a code default with a measured value; switch between nameplate / demonstrated load; toggle copper/aluminum). All warnings expanded. The audit log: who entered what, when, with what default sources. Single-line diagram (SLD) if requested. |
| **Who it's for** | The FSR signing the permit, the AHJ contesting a number, the electrical engineer reviewing an unusual install. |
| **How it's triggered** | **Guided mode:** Cannot reach L3 in-screen — must explicitly switch to Expert mode (the toggle is in L0). **Expert mode:** Per-row "expand" or a "show all rule citations" master toggle. The exported PDF *always* contains L3 detail regardless of which mode authored it. |
| **Density budget** | Unbounded. This is the receipt. |

### Layer-to-mode default map

| Layer | Guided mode default | Expert mode default |
|---|---|---|
| L0 | Visible | Visible |
| L1 | Collapsed under "See the numbers" | Visible |
| L2 | Collapsed under "See the breakdown" | Visible |
| L3 | Unreachable in-screen; requires mode switch or PDF export | One-click per row, or master toggle "Show all citations" |

> **Invariant:** the PDF export always contains L0 + L1 + L2 + L3, regardless of authoring mode. This is the trust contract with the AHJ and the contractor signing the permit.

---

## 2. Mode comparison — same data, different presentation (results screen)

Five values; two modes; one calculation engine.

| # | Value | Guided mode (homeowner) | Expert mode (electrician) |
|---|---|---|---|
| 1 | **Final service size answer** | `✅ Your home needs a 200-amp panel.` Subline: "Your current 100 A panel isn't big enough for this renovation." | `Minimum service ampacity: 168 A → recommended service size: 200 A (next standard size up per Rule 8-200(1)).` Subline: existing 100 A; required upgrade. |
| 2 | **Heating load demand factor** | `Electric heating: counts as 8.5 kW after BC's "real-world" discount` with an ⓘ tooltip "First 10 kW counts in full, anything over is discounted to 75%." | `Space heating load (Rule 8-200(1)(a)(vi)): 12.0 kW connected → 10.0 kW @ 100% + 2.0 kW @ 75% = 11.5 kW demand. Rule 62-118 demand factor applied.` Inline edit affordance. |
| 3 | **EVSE (EV charger) load entry** | `EV charger (Tesla Wall Connector, 48 A): 11.5 kW — counted in full (no discount, see why).` Picture/icon of the product. | `EVSE: 1 × 11 520 W continuous @ 100% demand per TSBC enforcement (pending correction to 8-202(3)(d)). Continuous-load uplift ×125% not double-applied — see audit log.` |
| 4 | **TSBC EVSE enforcement notice** | Inline yellow callout under the EVSE row: **"Why is my EV charger counted at 100%?"** Tap to open a plain-language modal: "BC's regulator (Technical Safety BC) currently requires EV chargers to be counted at full power, with no discount. This is being corrected in the code. Until then, every load calc in BC uses 100%." Cannot be dismissed (chevron only collapses, doesn't remove). | Inline gray chip beside the EVSE line: `[TSBC enforcement: 100% — Rule 8-202(3)(d) pending correction]`. Hover/tap expands to the full notice. Always present in the PDF export footer regardless of UI state. |
| 5 | **Conductor sizing recommendation** | `Wire size: your electrician will run 2/0 copper (or 4/0 aluminum) for the new service.` With "what's this?" inline help. Conductor sizing is collapsed by default — homeowner doesn't need it to make their decision. | `Service conductors: 2/0 AWG Cu (95 mm²) @ 75 °C termination per Table 2; alternative: 4/0 AWG Al (120 mm²) per Table 4. Voltage drop @ 30 m run: 1.8% (Cu) / 2.4% (Al). Rule 4-004 applied.` Editable: change run length, ambient temp, termination temp. |

**Source-of-truth note:** the persisted record stores the engineering values (kW, A, rule references). The Guided rendering applies the bridge-label vocabulary from §4 of `02-mental-models-and-vocabulary.md`; the Expert rendering uses the secondary (code) labels. Flipping the toggle re-renders the same record — no recalculation, no data loss.

---

## 3. The "explain this" system

### 3.1 Trigger model (when does help appear)

Four trigger types — they map cleanly to four content types. Pick the trigger by the content's *form*, not by the audience.

| Trigger | When | Content type | Examples |
|---|---|---|---|
| **Hover / long-press** (passive) | Pointer rests on a labeled element for 400 ms; mobile long-press 500 ms | **Tooltip** — 1–2 sentences, no scrolling, no nested links | Field labels ("Service ampacity ⓘ"), table column headers, demand-factor percentages |
| **Tap "?" icon** (active) | User explicitly requests a richer explanation | **Modal** — 1–3 short paragraphs, may include a small diagram, single primary CTA "Got it" | Concepts ("demand factor", "EVSE", "demonstrated load method") |
| **Contextual inline** (in flow) | Triggered by an entered value or selected option | **Inline callout** — appears in the page, dismiss-to-collapse only (never destroy) | EVSE 100% notice, "you just added a suite — this is now a multi-unit calc", 400A restriction |
| **Citation link** (drill-down) | User taps a rule chip like `[8-200(1)(a)(iv)]` | **Side panel / drawer** — full rule text excerpt, edition stamp (CSA C22.1-26), link out to TSBC bulletin if relevant | Any rule reference, TSBC bulletins, AHJ-specific deviations |

### 3.2 Form-by-content matrix

| Content type | Tooltip | Modal | Inline callout | Drawer |
|---|---|---|---|---|
| Field labels | ✅ default | — | — | — |
| Concepts (demand factor, EVSE, ampacity) | for the term | ✅ default | — | — |
| Live warnings (EVSE 100%, suite triggered) | — | — | ✅ default | — |
| Rule citations | chip only | — | — | ✅ default |
| Regulatory blocking errors | — | ✅ default | ✅ also inline | — |

### 3.3 Example help content (write-once, render-twice)

Each entry has a **shared core** (the regulatory truth) and **two doors** (Guided / Expert entry points). The body of the help is the same; the headline and one framing sentence change.

#### "Demand factor"

- **Guided door (label in UI):** *"Why are some loads discounted?"*
  - Headline: **"Not everything runs at once."**
  - Body: "Your electric stove, dryer, and heater rarely all run at the same time. BC's electrical code lets us count some loads at less than 100 % to reflect that. The technical name is *demand factor*. Your EV charger is the exception — it doesn't get this discount."
- **Expert door (label in UI):** *"Demand factor (Rule 62-118)"*
  - Headline: **"Demand factor — diversity allowance"**
  - Body: "Diversity allowance per Section 8 and Rule 62-118. Applied per load category: space heating 100 % / 75 % above 10 kW; range and other loads per 8-200(1)(a); EVSE held at 100 % per TSBC enforcement. Demand factors are *not* applied to continuous loads in lieu of the 125 % uplift."
- **Shared link:** "See worked example in your calculation →" (deep-links to L2 in the current calc)

#### "Service ampacity"

- **Guided door:** *"What's a panel size?"*
  - Headline: **"The size of your electrical service."**
  - Body: "Your home's electrical service has a maximum current it can carry — usually 100 A, 200 A, or 400 A. Think of it as the size of the pipe coming into your house. The bigger the number, the more your home can run at once."
- **Expert door:** *"Service ampacity (A)"*
  - Headline: **"Service ampacity"**
  - Body: "Continuous current capacity of the service conductors per Rule 8-104. Standard residential sizes in BC: 100 A, 125 A, 150 A, 200 A, 400 A. Above 400 A typically requires BC Hydro pre-approval; restricted in some service areas."

#### "EVSE"

- **Guided door:** *"What's an EVSE?"*
  - Headline: **"EVSE just means 'EV charger'."**
  - Body: "EVSE stands for Electric Vehicle Supply Equipment — the wall box that charges your car. In BC it's counted in full when sizing your panel (no 'discount'). Why? See *Why doesn't my EV charger get the discount?*"
- **Expert door:** *"EVSE — Rule 8-202(3)(d)"*
  - Headline: **"EVSE — 100% demand per TSBC enforcement"**
  - Body: "Electric Vehicle Supply Equipment. Held at 100 % demand pending correction to 8-202(3)(d). Continuous load per 8-104(5); 125 % uplift applied to circuit sizing, not double-applied at the service-load level."

#### "Demonstrated load method"

- **Guided door:** *"Can't we just use my BC Hydro bills?"*
  - Headline: **"Yes — if your home is detached, with no suite."**
  - Body: "If your home is a single detached house (no suite) and you have 12 months of BC Hydro usage history, we can use your actual highest month × 125 % instead of doing the full math. This often gives you more headroom than the textbook calc."
- **Expert door:** *"Demonstrated load (Rule 8-106(11))"*
  - Headline: **"Demonstrated load method — 8-106(11)"**
  - Body: "Permitted for existing single-dwelling units without secondary suite, when adding a new load. Use highest 12-month demand × 125 %, plus the new load at its applicable demand factor. Not available for multi-unit, suite-containing, or new-construction calcs."

#### "Rule 62-118"

- **Guided door:** *not surfaced by name in Guided mode* — Guided mode only shows the *effect* ("BC's discount on heating loads"), never the rule number.
- **Expert door (chip):** `[62-118]` → opens drawer
  - Headline: **"Rule 62-118 — space heating demand factor"**
  - Body: full clause excerpt (read-only quotation from CSA C22.1-26): "Where a dwelling unit is provided with electric space heating, the demand load shall be calculated as 100 % of the first 10 kW plus 75 % of any portion in excess of 10 kW." Footer: "Edition: CSA C22.1-26 (2024). View on TSBC →"

### 3.4 Help differs by mode — but the substance is identical

| Aspect | Guided (homeowner) | Expert (electrician) |
|---|---|---|
| **Entry door label** | Question form ("Why doesn't my…?", "What is…?") | Term form ("EVSE", "Rule 62-118") |
| **Headline tone** | Plain assertion ("Not everything runs at once.") | Categorical ("Demand factor — diversity allowance") |
| **Body language** | Analogies (bathtub, pipe), no Greek letters, units in kW/A only | Code-clause language, kVA permitted, edition stamps |
| **Rule citations** | Hidden in Guided body; surfaced as a "for your electrician" footer link | Inline with the prose |
| **Modal CTA** | "Got it" | "Got it" + "Copy citation" |
| **Persistence** | Closed on dismiss | Closed on dismiss; recently-viewed list available |

---

## 4. The results layer cake

The verdict screen is the most-read screen. Reveal the answer in five strata; each stratum has its own access affordance and visual treatment.

```
  ┌─────────────────────────────────────────────────────────────┐
  │  ╔══════════════════════════════════════════════════════╗  │
  │  ║ TOP — THE VERDICT                                    ║  │  ← L0
  │  ║ ✅ Your 200 A service can handle this renovation.    ║  │
  │  ╚══════════════════════════════════════════════════════╝  │
  │  ┌──────────────────────────────────────────────────────┐  │
  │  │ #2 — THE KEY NUMBERS                                 │  │  ← L1
  │  │   Calculated load: 142 A   •   Headroom: 58 A        │  │
  │  └──────────────────────────────────────────────────────┘  │
  │  ┌──────────────────────────────────────────────────────┐  │
  │  │ #3 — LOAD-BY-LOAD BREAKDOWN TABLE                    │  │  ← L2
  │  │   Basic │ Range │ Heat │ Water │ EVSE │ Other        │  │
  │  └──────────────────────────────────────────────────────┘  │
  │  ┌──────────────────────────────────────────────────────┐  │
  │  │ #4 — DEMAND-FACTOR APPLICATION STEPS                 │  │  ← L2/L3
  │  │   each step shows: inputs → factor → output + chip   │  │
  │  └──────────────────────────────────────────────────────┘  │
  │  ┌──────────────────────────────────────────────────────┐  │
  │  │ BOTTOM — FULL RULE CITATIONS + REG NOTICES           │  │  ← L3
  │  │   CSA C22.1-26 (2024); TSBC bulletin; AHJ notes      │  │
  │  └──────────────────────────────────────────────────────┘  │
  └─────────────────────────────────────────────────────────────┘
```

### Layer-by-layer access spec

| # | Stratum | What it contains | How user reaches the next layer down | Visual / interaction treatment |
|---|---|---|---|---|
| 1 | **TOP — verdict** | One sentence: pass / pass-with-upgrade / fail. Status icon (✅ / ⚠️ / ❌). One-line subhead with the *because* clause. | Guided: tap "See the numbers" pill below the verdict. Expert: layer is already followed by #2. | Large type (≥ 28 px), full-width card, status color stripe on the left edge (green/amber/red). Icon at 24 px. Mode toggle visible top-right. |
| 2 | **#2 — key numbers** | Calculated load (A and kW), minimum required ampacity, recommended standard size, headroom, % used. Causal sentence ("your heating and the new EV push you past 100 A"). | Tap "See the breakdown" link to expand stratum #3, or navigate to the dedicated breakdown screen. | Three to four metric tiles in a row (responsive: stack on mobile). Plain numerals, no rule chips. A muted "from your inputs →" link to revisit project setup. |
| 3 | **#3 — load-by-load breakdown** | Table: each load row with its nameplate / entered value, demand factor applied, contributing load. Per-unit subtotals if multi-dwelling. | Tap a row to expand its demand-factor steps (stratum #4), or tap "Show calculation steps" master toggle. | Standard data table; columns: Load / Connected / Demand factor / Contributing. Sticky header. Each row is hit-targetable with a chevron. Rule chips muted (gray pill) until hovered. |
| 4 | **#4 — demand-factor application steps** | For each load category that takes a factor: the input value, the rule applied, the formula instantiated, the output value. (E.g., "Heating: 12.0 kW; first 10 kW @ 100 % + 2.0 kW @ 75 % = 11.5 kW; per 62-118.") | Tap a rule chip to open the citation drawer (stratum #5). | Indented sub-rows under each main row, monospace numerals to make math scan-able. Rule chips become active (colored). |
| 5 | **BOTTOM — citations + reg notices** | Full rule excerpts, CSA C22.1-26 (2024) edition stamp, TSBC bulletin link for EVSE, AHJ-variation notice, professional-responsibility statement, 400A restriction (if invoked). | This is the floor. Below it: export, share, save. | Drawer (slides in from right on desktop, bottom-sheet on mobile) for individual citations; a "Regulatory notices" expandable section at the screen footer. All notices appear in the PDF regardless of UI state. |

### Mode defaults for the cake

| Mode | What's open on page load |
|---|---|
| **Guided** | Stratum 1. Strata 2–5 collapsed under labeled affordances. |
| **Expert** | Strata 1 + 2 + 3 open; stratum 4 collapsed under each row's chevron; stratum 5 in a persistent right rail. |

### Why this ordering matters

The homeowner's question is answered in stratum 1. The electrician's defensibility lives in strata 3–5. The two audiences move through the cake in opposite directions: the homeowner drills down only if they want to know *why*; the electrician scans down to confirm the math then exports. **Both reach the same export.**

---

## 5. Warning surfacing system

There are four mandatory regulatory items in this tool. They differ in (a) whether they always apply, (b) whether they block action, and (c) how loud they need to be.

### 5.1 Severity model — three tiers

| Tier | Meaning | Visual | Behavior |
|---|---|---|---|
| **🛑 Blocking error** | The user cannot proceed / cannot export until resolved | Red, full-width banner, icon + headline + remediation CTA | Disables the export button; focuses the offending input |
| **⚠️ Advisory warning** | Proceed with awareness; user is acknowledging a constraint | Amber callout, inline near the relevant content, dismiss-to-collapse only (cannot be removed) | Logged into the audit trail; appears in the PDF |
| **ℹ️ Informational notice** | Context the user should see at least once | Muted gray chip / footer line | Appears once near its trigger; persisted in the PDF footer |

### 5.2 Per-notice surfacing matrix

| Regulatory item | Severity | Always visible? | Guided treatment | Expert treatment |
|---|---|---|---|---|
| **EVSE @ 100% (TSBC enforcement)** | ⚠️ Advisory | **Yes** — non-suppressible | Inline yellow callout under the EVSE row + footer chip on every results screen + line in PDF | Inline gray chip beside the EVSE line, full text on hover; expanded by default with "Show all" toggle |
| **400A restriction (BC Hydro)** | ⚠️ Advisory, conditional | Only when recommended size hits 400 A | Inline callout under the recommended-size tile: "Your renovation may need a 400 A service. BC Hydro restricts these in some areas — talk to your electrician about confirmation." | Same callout, plus rule chip and the BC Hydro tariff reference; option to mark "BC Hydro approval pending" in the export |
| **AHJ variation** | ℹ️ Informational | Yes — passive | One-line footer: "Local requirements may differ. Confirm with your municipality." | Same footer + "Add AHJ note" affordance to write a local deviation into the PDF |
| **Professional responsibility** | ℹ️ Informational | Yes — passive | Sentence on results screen: "This tool helps you understand your home's electrical needs. Your electrician is responsible for the final calculation submitted with the permit." | Sentence on results screen + signature block in the PDF: "Calculation reviewed and signed by [FSR name, #] under CSA C22.1-26 (2024)." |
| **Code edition** | ℹ️ Informational | Yes — passive | Footer stamp: "BC Electrical Code 2024" | Footer stamp: "CSA C22.1-26 (2024) — Section 8 applied" |

### 5.3 Blocking vs. advisory — making the difference legible

The interaction language has to make clear that "you cannot continue" is different from "you should know this":

- **Blocking** uses 🛑, red, *and* disables the primary CTA (export, next). The headline is imperative: **"Resolve before exporting."**
- **Advisory** uses ⚠️, amber, leaves the primary CTA *enabled*, and the headline is declarative: **"Heads up:"**
- **Informational** uses ℹ️ or no icon, gray, footer position, no CTA effect.

In Guided mode, an attempt to dismiss an advisory collapses it to a one-line summary but never removes it; in Expert mode, advisories collapse to chip form but remain hit-targetable.

### 5.4 The EVSE enforcement notice — two renderings of one regulatory content

**Shared underlying content (always in the PDF):**

> EVSE loads calculated at 100% demand per TSBC active enforcement position (pending correction to Rule 8-202(3)(d)).

**Guided-mode rendering (homeowner, inline under the EVSE row):**

```
  ⚠️  Heads up: your EV charger is counted at full power.

      In BC, EV chargers don't get the usual "they don't all run at once"
      discount. The province's safety regulator currently requires the
      full power to be counted. The electrical code is being updated to
      fix this, but until then every load calc in BC uses the full number.

      [ Why this matters → ]      [ collapse ]
```

**Expert-mode rendering (electrician, inline chip + drawer):**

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

**Both renderings are also present in the exported PDF**, in their full Expert form, regardless of which mode produced the calc.

---

## 6. ASCII wireframes

### 6.1 Results screen — Guided mode (homeowner sees the answer)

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
│                                                                      │
├──────────────────────────────────────────────────────────────────────┤
│  Local requirements may differ. Confirm with your municipality.      │
│  This tool helps you understand your home's needs — your electrician │
│  is responsible for the final calculation.                           │
│  BC Electrical Code 2024.                                            │
└──────────────────────────────────────────────────────────────────────┘
```

When the user taps "See the numbers ▾", stratum #2 expands inline:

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

### 6.2 Results screen — Expert mode (electrician sees the full breakdown)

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

### 6.3 A single load entry card — EVSE in both modes

**Guided mode:**

```
┌──────────────────────────────────────────────────────────────────┐
│  EV charger                                       [ Remove ✕ ]   │
│  ──────────────────────────────────────────────────────────────  │
│                                                                  │
│  Which charger?                                                  │
│  [  Tesla Wall Connector (48 A, 11.5 kW)  ▾ ]                   │
│       ↳ Don't know yet?  [ Help me pick → ]                      │
│                                                                  │
│  How many?         [ – ]  1  [ + ]                              │
│                                                                  │
│  ┌────────────────────────────────────────────────────────────┐ │
│  │ ⚠️ EV chargers in BC are counted at full power.            │ │
│  │    [ Why doesn't my EV charger get the discount? → ]       │ │
│  └────────────────────────────────────────────────────────────┘ │
│                                                                  │
│  This will add 11.5 kW (about 48 A) to your home's load.        │
│                                                                  │
└──────────────────────────────────────────────────────────────────┘
```

**Expert mode:**

```
┌──────────────────────────────────────────────────────────────────┐
│  EVSE — Electric Vehicle Supply Equipment       [ Δ ] [ ✕ ]      │
│  ──────────────────────────────────────────────────────────────  │
│  Qty   Description                  Voltage  Current   kW        │
│  [1]   [ Tesla Wall Connector  ▾ ]  240 V    [48] A   11.52      │
│        Source: product library / [ override ]                    │
│                                                                  │
│  Continuous load:  ☑ (auto, runs ≥3 h)                          │
│  Service-load demand factor: 100 %   [TSBC enforcement —          │
│                                       8-202(3)(d) pending]       │
│  Branch-circuit uplift:      125 %   [8-104(5)]                  │
│                                                                  │
│  Contributes to service load:  11.52 kW @ 100 %  =  11.52 kW    │
│  ───────────────────────────────────────────────────────────────│
│  [ Show citation ⌃ ]    [ Use measured value instead ]           │
└──────────────────────────────────────────────────────────────────┘
```

---

## 7. Cross-references & implementation notes (handoff to ia-lead & synthesizer)

1. **The mode toggle is a Layer 0 element** and is visible on every screen — top-right in desktop, in the hamburger header on mobile. Switching modes never re-runs the calculation; it only re-renders.
2. **Vocabulary swap is driven by `02-mental-models-and-vocabulary.md` §4** (dual-label naming) — every input and output declares a `primary_label_guided` and `primary_label_expert`. The "forbidden list" (§4.3 in that doc) is enforced as a build-time check on Guided-mode copy.
3. **The journey-map verdict expectations from `01-user-journey-maps.md`** (every scenario's stage 5: homeowner needs ✅/⚠️/❌, electrician needs the worksheet) are realized by the layer cake in §4 of this document. Each scenario re-uses the same results template; only the verdict copy varies.
4. **The "EVSE 100% shared explainer"** noted by the team lead is implemented as a single content module (`explain.evse.100pct`) with two surfacing rules:
   - Guided: appears as an inline yellow callout on the EVSE row, with a "Why doesn't my EV charger get the discount?" door into the modal.
   - Expert: appears as a chip beside the EVSE line, with a "Rule 8-202(3)(d) — pending correction" door into the same modal.
   The modal body is identical for both audiences; only the headline and one framing sentence differ.
5. **The PDF export always renders at L0+L1+L2+L3 regardless of authoring mode** — this is the contract that lets a Guided-mode homeowner walk into an electrician's office with a permit-ready document.
6. **Open questions for ia-lead's Task #4 to confirm:**
   - Whether stratum #3 (load-by-load breakdown) is an inline expansion or a dedicated screen in Guided mode. (Recommendation: inline on desktop, dedicated screen on mobile — but Task #4 owns navigation.)
   - Whether the right-rail citations drawer in Expert mode persists across screens or is per-screen. (Recommendation: persistent, with a header chip showing the current screen's primary rule.)
7. **Telemetry to capture (for post-sprint validation):** rate at which Guided users expand "See the numbers" → indicates whether stratum #1 is doing its job; rate at which Guided users open the EVSE explainer → indicates whether the inline callout's wording is doing its job; mode-switch frequency per session → indicates whether the toggle is being used productively or out of frustration.

---

*— end of Task #5 deliverable —*
