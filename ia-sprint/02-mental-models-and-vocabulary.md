# Task #2 — Mental Models & Vocabulary

**Sprint:** IA design sprint, BC Residential Electrical Load Calculator (2024 BCEC)
**Owner:** ux-researcher
**Audience:** service-designer, ia-architect / interaction designer, content designer
**Status:** Foundation document — feeds Tasks #3, #4, #5, #6

---

## 1. Side-by-side vocabulary table

The two personas frequently describe the same physical object or rule with completely different language. The third column ("Bridge label") is the proposed dual-label phrasing — **homeowner-first plain language, with the electrician term in parentheses** — that gives both audiences a foothold without making the homeowner feel like they wandered into a code book.

| # | Concept (the underlying thing) | Electrician / FSR term | Homeowner / renovator term | Bridge label (recommended) |
|---|---|---|---|---|
| 1 | Maximum current the service can carry | "Service ampacity" / "service size" | "How many amps my panel is" / "my 100-amp panel" | **Service size (service ampacity)** |
| 2 | The big box on the wall | "Main service panel" / "load centre" | "The breaker box" / "the panel" | **Main electrical panel** |
| 3 | The act of adding up loads × demand factors per Section 8 | "Load calculation" / "Section 8 calc" | "Figuring out if my panel is big enough" | **Load calculation: will your service handle the new load?** |
| 4 | Sum of every connected load at nameplate | "Connected load" | "Everything I have plugged in" | **Total connected load (everything that could draw power)** |
| 5 | The realistic peak after diversity discounts | "Calculated load" / "demand load" | "The number that actually matters" | **Calculated load (what your home will actually draw at peak)** |
| 6 | The % multiplier applied because not all loads run at once | "Demand factor" | "Discount because the dryer and stove don't run at the same time" | **Diversity factor (demand factor)** — with inline "why we discount this" |
| 7 | Spare headroom remaining on the service | "Available service capacity" | "How much room is left on my panel" | **Capacity remaining on your service** |
| 8 | The first 10 kW of electric heat counted at 100% | "First 10 kW heating @ 100%, balance @ 75%" | "Why does the heater count so much?" | **Heating load (first 10 kW counts fully, the rest at 75%)** |
| 9 | EV charger circuit | "EVSE" / "Level 2 EV circuit" | "My EV charger" / "the plug for my car" | **EV charger (EVSE) — counted at 100%** |
| 10 | The non-discounted rule for EV chargers | "EVSE @ 100% per BC enforcement" | "Why doesn't my car charger get the discount?" | **EV chargers don't get the diversity discount in BC** |
| 11 | Code-mandated rules for habitable square footage | "Basic load per m² (Rule 8-200)" | "The base amount the code assumes for lights and plugs" | **Base load for your floor area** |
| 12 | A duplex / triplex / townhouse | "Row housing" / "multi-dwelling unit" | "My house has a suite in it" / "We're a duplex" | **Multi-unit dwelling (row housing)** |
| 13 | Tiered demand factor for multi-unit buildings | "Row housing demand factors (100/65/40/25)" | "Suite math" / "the rules for houses with suites" | **Multi-unit demand tiers** |
| 14 | A separate dwelling in a basement | "Secondary suite" / "additional dwelling unit" | "Basement suite" / "in-law suite" / "Airbnb downstairs" | **Secondary suite (legal basement suite)** |
| 15 | Using utility history × 125% in lieu of recalc | "Demonstrated load" / "Rule 8-106(11)" | "Can't we just look at my hydro bill?" | **Use your real BC Hydro history (demonstrated load)** |
| 16 | The annotated PDF you submit | "Stamped load calc" / "Section 8 worksheet" | "The paperwork for the permit" | **Permit-ready load calculation** |
| 17 | A revenue-grade physical disconnect | "Main breaker" / "service disconnect" | "The big switch at the top of the panel" | **Main breaker (service disconnect)** |
| 18 | Connection from BC Hydro to the house | "Service entrance" / "service conductors" | "The wires from the pole" | **Hydro service entrance** |
| 19 | Going from 100A to 200A | "Service upgrade" | "Upgrading the panel" / "bigger panel" | **Service upgrade (e.g. 100 A → 200 A)** |
| 20 | An add-on subpanel | "Subpanel" / "feeder panel" | "Second little panel" | **Subpanel (a smaller panel fed off the main)** |
| 21 | The continuous-load 125% rule | "125% continuous load multiplier" | "Why is the number bigger than the sticker on my charger?" | **Continuous-load uplift (×125% for things running 3+ hours)** |
| 22 | Permit application for electrical work | "Electrical permit" / "Tech BC permit" | "The permit I need to pull" | **Electrical permit (Technical Safety BC)** |
| 23 | Sign-off by a licensed electrical contractor | "FSR declaration" / "stamped by the FSR" | "An electrician has to sign off" | **Signed by a licensed electrical contractor (FSR)** |
| 24 | The home's footprint used for the area-load rule | "Conditioned floor area (m²)" | "Square footage of my house" | **Heated floor area (sq ft / m²)** |
| 25 | Range / cooktop electrical load | "Range load (Rule 8-200(1)(a)(iii))" | "My electric stove" | **Electric range / cooktop** |
| 26 | Tankless / on-demand water heater | "Instantaneous water heater" | "Tankless hot water" / "on-demand" | **Tankless water heater** |
| 27 | Hot tub electrical load | "Pool/spa load" | "Hot tub" / "the spa out back" | **Hot tub / pool / spa** |
| 28 | A circuit dedicated to one appliance | "Dedicated branch circuit" | "Its own breaker" | **Dedicated circuit (one breaker, one appliance)** |
| 29 | Verifying the panel has a free slot | "Available bus space" / "panel schedule check" | "Is there a spot for a new breaker?" | **Available breaker slots** |
| 30 | The result that says "panel is too small" | "Service inadequate" / "exceeds capacity" | "I need a bigger panel" | **Your current service is too small — here's by how much** |

> **Design rule of thumb:** when in doubt, lead with column 4 (homeowner term), park column 3 (electrician term) in parentheses or a tooltip. The electrician will scan past the plain word; the homeowner will *bounce* if we lead with jargon.

---

## 2. Mental model narratives

### 2A. The electrician / FSR mental model

> **"A load calc is a regulated arithmetic exercise that produces a defensible number I can stamp."**

For a Field Safety Representative or licensed contractor, a load calculation is a **procedure**, not a discovery. They already know — within ±20 A — what the answer is going to be the moment they walk into the house. The calculation exists to:

1. **Justify** that intuition to Technical Safety BC and the AHJ.
2. **Document** the assumptions (floor area, heating type, EVSE quantity, suite status) in a form that survives audit.
3. **Discharge their liability** — their FSR number is on the line if the math is wrong.

Mentally, they model the home as a **stack of code-defined load buckets**:

```
  ┌──────────────────────────────┐
  │ Basic load (m² × W/m²)       │   Rule 8-200(1)(a)(i)
  ├──────────────────────────────┤
  │ Range                        │   8-200(1)(a)(iii)
  ├──────────────────────────────┤
  │ Heating + AC (the bigger)    │   8-200(1)(a)(iv), demand factored
  ├──────────────────────────────┤
  │ Water heating                │
  ├──────────────────────────────┤
  │ Other loads ≥ 1500 W         │   demand-factored at 25%
  ├──────────────────────────────┤
  │ EVSE @ 100%                  │   no discount per BC enforcement
  └──────────────────────────────┘
              ↓
       Calculated load (kW → A @ 240V)
              ↓
       Compare to service ampacity
```

Their **trust signals** are: rule citations, transparent intermediate math, the ability to override a default value, a printable worksheet with their name and FSR # on it, and predictable round-tripping when they re-open a saved calc.

Their **frustration triggers** are: tools that hide the math, tools that won't let them enter "actual" values that disagree with the defaults, and tools that produce a different number than the spreadsheet they've used for 15 years.

### 2B. The homeowner / renovator mental model

> **"I want to do this renovation. Tell me if my house can handle it, and if not, what it costs to make it handle it."**

The homeowner does **not** conceptualize a load calculation as a calculation. They conceptualize it as a **gatekeeping verdict**: yes / no / yes-with-an-upgrade. The number itself is opaque to them; what they want is a *decision*.

Their mental model is a **bathtub metaphor** (often unconscious):

```
   Panel size  =  size of the bathtub
   Appliances  =  taps running into it
   Headroom    =  how much room before it overflows
   New EV      =  another tap — will the tub overflow?
```

They think in **rooms and things**, not in kW: "I have an electric stove, a dryer, gas furnace, hot water tank, and I want to add a hot tub on the deck."

Their journey to the tool usually starts not with a code question but with a *purchase decision* — they've already picked the EV / hot tub / suite layout and the electrician (or Reddit) told them "you'll need a load calculation."

Their **trust signals** are: plain-language explanations, a progress indicator, an early "this is what we're going to ask you" preview, a clear verdict at the end, a cost ballpark for the upgrade if needed, and — critically — **the reassurance that they don't have to be the one who submits this to the permit office**. They want to know they can walk into an electrician's office with the printout and have a productive conversation, not a remedial lecture.

Their **frustration triggers** are: jargon without definitions, being asked for nameplate ratings they don't have, being asked the same thing twice in different units (W vs kW vs A), and outputs that hedge ("you may need a service upgrade") without giving a clear next step.

---

## 3. Anxiety / trust signals at each stage

| Stage of the tool | Electrician's anxiety | Electrician's trust signal | Homeowner's anxiety | Homeowner's trust signal |
|---|---|---|---|---|
| **Landing / framing** | "Is this just another marketing toy or does it actually do Section 8?" | Visible mention of the 2024 BCEC, Rule numbers, "FSR-ready output." | "Am I even in the right place? Will this be over my head?" | "Built for BC homeowners and renovators. No electrical knowledge needed." Plain-language hero. |
| **Scenario selection** | "Let me skip the hand-holding and pick the right calc type." | A "start blank / advanced" shortcut that bypasses the wizard. | "What is my project even called?" | Scenario tiles with pictures (EV, suite, hot tub, panel upgrade). |
| **Home profile inputs** | "Do the defaults match what I'd put in the field?" | Editable defaults with their source cited inline. | "I don't know my square footage to the m²." | Forgiving ranges, "approximate is fine," BC Assessment lookup help. |
| **Existing-loads inputs** | "Will it let me enter actual measured values instead of nameplate?" | Toggle between "code default" and "measured/nameplate" per load. | "I have no idea what wattage my dryer is." | Pre-filled typical values with "looks about right?" microcopy. |
| **New-load (the renovation) inputs** | "Will it count EVSE at 100% correctly?" | Explicit "EVSE: 100% per BC enforcement" note where the rule applies. | "Am I picking the right EV charger?" | Common-product picker ("Tesla Wall Connector at 48 A," "Level 2 7.2 kW"). |
| **Demonstrated-load option** | "Will it let me use Rule 8-106(11)?" | A clearly labeled "Use 12-month utility history" path that produces a parallel column. | n/a (won't pursue this path themselves) | Plain: "If you have BC Hydro history we can use that — it's often cheaper than a full recalc." |
| **Suite / row-housing branch** | "Will it correctly switch to tiered demand factors?" | Visible "switched to row-housing tiers" indicator with math shown. | "I just have a basement suite — is that really 'row housing'?" | A reassuring callout: "A legal basement suite counts as a second unit in the math." |
| **Results / verdict** | "Show me the worksheet with rule citations." | Printable PDF, intermediate steps visible, rule numbers in margin. | "So… can I do my renovation or not?" | A bold verdict ("✅ Your 200 A service can handle this") with a one-line "what to do next." |
| **Hand-off** | "Can I export this so I can attach to the permit?" | One-click stamped PDF + JSON export + shareable link. | "What do I do with this?" | Clear next steps: "Send this to your electrician" or "Find a licensed contractor near you." |

---

## 4. Recommended dual-label naming system

### 4.1 Core principle

> **Plain language is the headline. Code language is the receipt.**

Every input, output, and section heading in the tool gets a **two-part identity**:

1. **Primary label** — homeowner-readable noun phrase, 1–5 words, no jargon.
2. **Secondary label** — electrician's term, set as parenthetical, tooltip, or small-caps subscript depending on density.

### 4.2 Pattern library

**Pattern A — Inline parenthetical** (use for section headings and primary inputs)

```
  Heated floor area  (conditioned floor area, m²)
  Service size       (service ampacity)
  EV charger         (EVSE)
```

**Pattern B — Stacked dual label** (use for the main entry form fields where the homeowner is reading the label and the electrician is verifying it)

```
  ┌─────────────────────────────────────────┐
  │ Electric heating load                   │  ← primary
  │ Section 8-200(1)(a)(iv) heating         │  ← secondary, muted
  │ [   ____  ] kW                          │
  └─────────────────────────────────────────┘
```

**Pattern C — Tooltip / "why we ask"** (use for derived values and demand factors — things the homeowner doesn't enter but does need to recognize)

```
  Calculated load:  142 A  ⓘ
        └── tooltip: "Demand load — your loads after BC Code
                      diversity discounts. Rule 8-200."
```

**Pattern D — Verdict labels** (results screen — homeowner-first, no jargon in the bold line)

```
  ✅ Your 200 A service can handle this renovation.

     Calculated load: 142 A of your 200 A service used (71%).
     Headroom: 58 A.
     (Rule 8-200 worksheet attached.)
```

**Pattern E — Mode-aware labels** (the same field changes its primary label based on the user's chosen mode)

| Field | Homeowner mode (default) | Electrician mode |
|---|---|---|
| `floor_area` | "How big is your home? (sq ft)" | "Conditioned floor area (m²)" |
| `heating_type` | "How do you heat your home?" | "Space heating system" |
| `evse_count` | "How many EV chargers?" | "EVSE quantity" |
| `service_size` | "What's your panel size?" | "Existing service ampacity (A)" |
| `demonstrated_load` | "Do you have a year of BC Hydro bills?" | "Use Rule 8-106(11) demonstrated load?" |

### 4.3 The forbidden list (never lead with these in homeowner mode)

- "ampacity" → say *service size*
- "demand factor" → say *diversity discount* or *real-world adjustment*
- "connected load" → say *everything plugged in*
- "calculated load" → say *what your home will actually use*
- "service entrance conductors" → say *the wires from BC Hydro*
- "Rule 8-XXX" → only as a citation, never as the label
- "kVA" → convert to kW or A; homeowners do not know what a VA is
- "single line diagram" → omit entirely from homeowner mode

### 4.4 Naming the *tool's own sections*

| Section in the IA | Homeowner-mode label | Electrician-mode label |
|---|---|---|
| Onboarding | "What are you renovating?" | "New project — select calc type" |
| Project / home profile | "Tell us about your home" | "Dwelling parameters" |
| Existing loads | "What's already in your home" | "Existing connected loads" |
| New (renovation) loads | "What you're adding" | "Proposed new loads" |
| Demand-factor reveal | "How we discount these numbers" | "Demand factor application" |
| Verdict / output | "Can your service handle this?" | "Calculated load vs. service ampacity" |
| Permit hand-off | "What to give your electrician" | "Export load-calc worksheet" |

---

## 5. IA implications (handoff to design)

1. **The tool needs an explicit mode toggle** — homeowner vs. electrician — with both copy and density changing, not just a "show advanced." Default to homeowner mode; sticky-remember electrician mode for return visits.
2. **All persisted data is mode-agnostic.** The user can flip modes mid-flow without losing a value. Only the *labels* differ.
3. **Rule citations are always present but never primary.** Treat them like footnotes — visible to the electrician on hover/print, invisible-by-default to the homeowner.
4. **Defaults must show their work.** Both audiences trust the tool more if a pre-filled "4000 W range" can be opened up to show "code default per 8-200(1)(a)(iii)."
5. **The verdict screen is the most-read screen.** It must answer the homeowner's literal question ("can I do this?") in the first line, with the math available below.
6. **EVSE 100% needs special editorial care** — both audiences trip on it for *opposite* reasons: the electrician because their old spreadsheet still uses 25%, the homeowner because nothing else is at 100%. A single shared inline explainer should serve both.
7. **The suite/row-housing branch is a "you took a wrong turn" risk.** Adding a basement suite secretly upgrades the calculation type. We should announce this transition explicitly to both audiences.

---

*— end of Task #2 deliverable —*
