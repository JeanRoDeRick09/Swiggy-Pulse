<div align="center">

<img src="docs/images/pulse-on.png" width="96" alt="Swiggy Pulse button" />

# Swiggy Pulse

### When the mess messes up, Pulse picks up.

**One button in the Swiggy app that knows your hostel or PG menu, and steps in only when the meal fails you.**

Team **Fourcast** · Great Lakes Institute of Management, Chennai · Swiggy *Food for Thought 2.0*

[Business case (PDF)](docs/Swiggy-Pulse-Business-Case.pdf) · [The problem](#1-the-problem) · [The solution](#3-the-solution-swiggy-pulse) · [Architecture](#6-system-architecture) · [Roadmap](#10-execution-plan)

</div>

---

> **Concept project.** Swiggy Pulse is a student proposal for the Swiggy *Food for Thought 2.0* challenge. It is not an official Swiggy product. All app screens are concept mock-ups in Swiggy's app style; dishes, restaurants and prices in them are illustrative.

---

## Table of contents

1. [The problem](#1-the-problem)
2. [Campus validation: what 73 students told us](#2-campus-validation-what-73-students-told-us)
3. [The solution: Swiggy Pulse](#3-the-solution-swiggy-pulse)
4. [How the menu gets in](#4-how-the-menu-gets-in)
5. [User journey](#5-user-journey)
6. [System architecture](#6-system-architecture)
7. [Models and technology choices](#7-models-and-technology-choices)
8. [Swiggy MCP integration](#8-swiggy-mcp-integration)
9. [Business impact](#9-business-impact)
10. [Execution plan](#10-execution-plan)
11. [Guardrails](#11-guardrails)
12. [Pilot targets](#12-pilot-targets)
13. [Repository contents](#13-repository-contents)
14. [Team](#14-team)
15. [Sources](#15-sources)

---

## 1. The problem

**The challenge question:** *What should Swiggy build next for India's college students?*

Meet **Meera**, a student in a campus hostel (an illustrative persona built from our survey):

| Time | What happens |
|---|---|
| 9:30 pm | Mess dinner is cabbage and rasam, again. She skips it. |
| 9:40 pm | Back in her room, she opens Swiggy with ₹200 in mind. |
| 9:52 pm | Twelve minutes of scrolling. Three carts started, none finished. |
| 9:55 pm | Her ₹149 paneer roll becomes a ₹213 bill at checkout. |
| 9:57 pm | Free delivery needs a ₹199 cart, so she adds fries she doesn't want. |
| 10:01 pm | Now it's ₹267. She closes the app and makes instant noodles. |

### The insight

> **The mess menu decides when students order, and it is published days in advance, by mail, WhatsApp or the notice board. Students know it. Swiggy never sees it.**

So bad-meal nights are **predictable**, yet the app treats a ₹150 "rescue meal" like any other order: endless choice, and a bill that grows at checkout.

The same pattern applies beyond college hostels: **PGs, co-living homes and working women's hostels** all run on fixed, pre-announced menus.

---

## 2. Campus validation: what 73 students told us

We ran a survey of **73 students** (49% living in a campus hostel) in December 2026.

| Finding | Result |
|---|---|
| Skip a mess meal on **3+ days a week** | **60%** |
| Browse **10+ minutes** before a solo order | **60%** |
| Left the app because the **final bill was too high** (the #1 reason) | **48%** |
| Added food they **didn't want** to unlock free delivery or a coupon | **67%** |
| Left without ordering and **didn't come back** to the same app | **55%** |
| Would check a **daily photo of the mess menu** | **69%** |
| Get **leftovers** from solo orders (sometimes or often) | **67%** |
| Spend **₹250 or less** on a solo meal | **75%** |
| **Likely to use** the concept (4 or 5 out of 5) | **50%** |
| Would order on Swiggy **more often** with it | **38%** |

**Where the money goes:** the median solo bill was **₹262**, against a median dish price of **₹226**, a **+16%** gap made of fees, packing and padding.

<p align="center"><img src="docs/images/bill-gauge.png" width="460" alt="Median dish price 226 rupees vs median bill 262 rupees" /></p>

**Most useful feature (single choice):** Pick 3 (26%), Price Lock (22%), mess-menu check (20.5%), right-size portion (13.7%), gentle reminder (11%).

> Figures are read from the Google Forms summary charts. The ₹262 and ₹226 medians come from the PDF summary, which captured about 60 of the 70 answers.

---

## 3. The solution: Swiggy Pulse

<table>
<tr>
<td width="42%" align="center"><img src="docs/images/app-home-pulse.png" width="280" alt="Swiggy home screen with the Pulse button next to VEG" /></td>
<td>

**Pulse is a single radio button, right next to the VEG toggle** on the Swiggy home screen.

Switch it on once. From then on, Pulse:

- **knows tonight's menu** at your hostel or PG,
- **predicts whether you'll skip it**, using the dishes, your past votes and how your hostel is voting,
- stays quiet on good nights (*"eat in ✓"*),
- and on bad nights offers **3 meals under your budget, at a locked final price**.

**The Pulse button has three states:**

| | | |
|:---:|:---:|:---:|
| <img src="docs/images/pulse-off.png" width="56"/> | <img src="docs/images/pulse-on.png" width="56"/> | <img src="docs/images/pulse-paused.png" width="56"/> |
| Off | On | Paused |

It also gets its own tab in the bottom bar: **Food · EatRight · Reorder · Pulse**.

</td>
</tr>
</table>

### What Pulse unlocks

| Feature | What it does | Survey signal |
|---|---|---|
| **Pick 3** | Three taps (all-in budget, hunger, time) return 3 single-serve meals: one familiar, one new, one hostel favourite. | 26% chose it as most useful |
| **Price Lock** | Each pick shows the final bill with every fee and coupon. If checkout comes out higher, Swiggy covers the gap, up to ₹10. | 22% chose it as most useful |
| **Portion for one** | Hunger sets the portion, so there's no padding to hit free delivery. | 67% get leftovers today |
| **Rescue nudge** | After a few minutes of browsing or an abandoned cart: *"Can't decide? 3 picks under ₹200."* Once per session. | 55% leave without ordering |
| **Rescue Forecast** | Tomorrow's bad-meal nights, by area, go to partner restaurants 24 hours ahead so they can prep ₹99–150 combos. | For partner restaurants |

### Price Lock, explained

Pick 3 shows a final price, say **₹140**, before you order. If fees change and checkout comes out at ₹146, **you still pay ₹140 and Swiggy pays the ₹6**. Two limits keep the cost predictable:

- **Up to ₹10 per order.** If the gap is larger, the app shows the new price before you pay.
- **Pick 3 orders only.** It doesn't apply to every order on Swiggy.

### Why only Swiggy can build this

Swiggy already verifies students through **Student Rewards**, owns **live cart pricing and coupons**, runs the **Food MCP** order flow, and is the one place where hundreds of restaurants near every hostel can receive a **demand forecast**.

---

## 4. How the menu gets in

Capturing the menu comes first. Communities are optional, but make it easier for everyone.

```mermaid
flowchart LR
    subgraph CAPTURE["1 · Capture"]
        M["📧 Menu mail<br/>(Gmail / Outlook)"]
        P["📸 Any other menu<br/>notice board, WhatsApp,<br/>printed sheet"]
    end
    subgraph READ["2 · Read"]
        D{"Digital file?<br/>PDF / Excel"}
        PARSE["Parse directly<br/>(no AI)"]
        VIS["OCR + vision LLM<br/>→ JSON schema check"]
    end
    subgraph CONFIRM["3 · Confirm"]
        C{"In a community?"}
        SOLO["You confirm"]
        COMM["Curator approves<br/>or 3 members say yes"]
    end
    LIVE(["✅ Menu live"])
    REM["4 · Remind<br/>day N−1 of the menu cycle"]

    M -->|connector spots it automatically| D
    P --> VIS
    D -- yes --> PARSE
    D -- no, it's a photo --> VIS
    PARSE --> C
    VIS --> C
    C -- no --> SOLO --> LIVE
    C -- yes --> COMM --> LIVE
    LIVE --> REM -->|new menu due| CAPTURE
```

| Step | What the user sees | What happens underneath |
|---|---|---|
| **1 · Capture: mail** | *"Pulse found a menu 🕵️ — Mess menu: 22–28 Dec, 21 meals read"* | The Gmail/Outlook connector checks sender and subject, then a classifier recognises the menu mail. No forwarding needed. |
| **1 · Capture: photo** | Snap the notice board or share a WhatsApp image to Pulse | The photo goes through OCR and a vision LLM into a weekly grid. |
| **3 · Confirm** | *"Is this the real menu, or is the mess bluffing? 🤨"* | You confirm. In a community, it goes live after the curator approves or 3 members say yes. |
| **4 · Remind** | *"Psst 👀 your menu expires tomorrow"* | You set the menu cycle (for example 7 days). A scheduler reminds you on day N−1. |
| **Optional · Community** | Create one for a hostel, PG, co-living home or women's hostel | One upload serves everyone; members confirm together. |

<p align="center">
<img src="docs/images/card-mail.png" width="300" alt="Pulse found a menu card" />
<img src="docs/images/card-photo.png" width="300" alt="Menu from a photo card" /><br/>
<img src="docs/images/card-confirm.png" width="300" alt="Confirm the menu card" />
<img src="docs/images/card-remind.png" width="300" alt="Menu reminder card" />
</p>

### Menu data model

Every menu, whatever its source, ends up in one structured format:

```json
{
  "menu_id": "glim-hostel-b-2026-12-22",
  "source": "gmail",
  "community_id": "glim-hostel-b",
  "cycle_days": 7,
  "valid_from": "2026-12-22",
  "valid_to": "2026-12-28",
  "confidence": 0.97,
  "status": "confirmed",
  "days": [
    {
      "date": "2026-12-22",
      "meals": [
        { "meal": "breakfast", "time": "07:30-09:30", "dishes": ["ghee pongal", "vada", "coconut chutney"] },
        { "meal": "lunch",     "time": "12:30-14:00", "dishes": ["sambar rice", "beans poriyal", "curd"] },
        { "meal": "dinner",    "time": "19:30-21:30", "dishes": ["cabbage poriyal", "rasam", "rice", "curd"] }
      ]
    }
  ]
}
```

---

## 5. User journey

From alert to order in **under a minute**.

| 1 · 9:00 pm | 2 · 9:30:10 | 3 · 9:30:35 | 4 · 9:30:50 |
|:---:|:---:|:---:|:---:|
| <img src="docs/images/journey-1-alert.png" width="190"/> | <img src="docs/images/journey-2-three-taps.png" width="190"/> | <img src="docs/images/journey-3-pick3.png" width="190"/> | <img src="docs/images/journey-4-price-lock.png" width="190"/> |
| **Pulse alert: bad-meal night** | **3 taps: budget, hunger, time** | **3 picks, prices locked** | **₹140 seen = ₹140 paid** |
| *"Cabbage again? We'd never do that to you 😘"* | ₹150 all-in · proper meal · 30 min | Familiar · something new · hostel favourite | Bill breakdown + Price Lock |

```mermaid
sequenceDiagram
    autonumber
    actor Meera
    participant App as Swiggy app (Pulse)
    participant Pulse as Pulse service
    participant MCP as Swiggy Food MCP

    Note over Pulse: Menu for tonight already captured and confirmed
    Pulse->>Pulse: Skip score (LightGBM) for Meera + live hostel votes
    alt skip score > 0.6
        Pulse-->>Meera: 9:00 pm push: "Cabbage again? 3 dinners under ₹150, price locked 🔒"
    else good night
        Pulse-->>Meera: "Tonight looks good. Eat in ✓"
    end
    Meera->>App: SHOW ME 😍
    Meera->>App: 3 taps: ₹150 all-in · proper meal · 30 min
    App->>MCP: search_restaurants + search_menu (nearby, within ETA)
    MCP-->>App: Candidate dishes
    App->>MCP: update_food_cart + apply_food_coupon (per candidate)
    MCP-->>App: Final payable price for each
    App->>App: Filter ≤ ₹150 all-in, rank with LambdaMART, keep top 3
    App-->>Meera: 3 picks, each with a locked final price
    Meera->>App: Order ghee podi dosa, ₹140
    App->>MCP: get_food_cart (re-check price)
    alt checkout ≤ locked price + ₹10
        App->>MCP: place_food_order (only after Meera confirms)
        Note over App: Swiggy absorbs any gap up to ₹10
    else gap > ₹10
        App-->>Meera: Show the new price before paying
    end
    Pulse-->>Meera: Next morning: "Good call?" 👍/👎 (feeds model retraining)
```

---

## 6. System architecture

```mermaid
flowchart TB
    subgraph SOURCES["Menu sources"]
        GM["Gmail<br/>users.watch → Pub/Sub<br/>(renewed daily)"]
        OL["Outlook<br/>Microsoft Graph subscription<br/>(renewed every 2 days)"]
        PH["Photos<br/>camera / share sheet"]
    end

    subgraph INGEST["Menu pipeline (new)"]
        FILTER["Sender + subject pre-filter"]
        CLS["Menu-mail classifier<br/>multilingual-e5-small + logistic regression"]
        PARSE["PDF / Excel parser<br/>(no AI)"]
        OCR["OCR + vision LLM<br/>JSON-schema validated"]
        MATCH["Dish matcher<br/>pgvector → Swiggy dish catalogue"]
        CONF["Confirmation<br/>user / curator / 3 members"]
        SCHED["Cycle scheduler<br/>reminder at day N−1"]
    end

    subgraph STORE["Data"]
        PG[("Postgres + pgvector<br/>menus, communities, dishes")]
        RD[("Redis<br/>live votes")]
    end

    subgraph INTEL["Prediction and ranking"]
        SKIP["Skip score<br/>LightGBM, calibrated"]
        RANK["Pick 3 ranker<br/>LightGBM LambdaMART"]
        FC["Rescue Forecast<br/>expected orders by area"]
    end

    subgraph SWIGGY["Existing Swiggy services"]
        MCP["Swiggy Food MCP<br/>search · cart · coupon · order"]
        SR["Student Rewards<br/>verification"]
        PUSH["Push notifications"]
    end

    APP["Swiggy app<br/>Pulse button + Pulse tab"]
    REST["Partner restaurants"]

    GM --> FILTER
    OL --> FILTER
    FILTER --> CLS
    CLS -->|menu mail| PARSE
    CLS -->|image attachment| OCR
    PH --> OCR
    PARSE --> MATCH
    OCR --> MATCH
    MATCH --> CONF --> PG
    PG --> SCHED --> PUSH
    PG --> SKIP
    RD --> SKIP
    SKIP --> PUSH --> APP
    APP -->|3 taps| MCP
    MCP --> RANK --> APP
    APP -->|votes and feedback| RD
    SKIP --> FC --> REST
    SR --> APP
```

**Design principles**

- **Reuse Swiggy, add one pipeline.** Search, cart, coupons, pricing and ordering stay in Swiggy's existing services, reached through the Food MCP. The only new system is the menu pipeline.
- **AI only where it's needed.** Digital menus are parsed directly. AI reads photos and spots menu mails, and its output is always checked against a schema.
- **A human check wherever AI could be wrong.** Low-confidence reads go to the user or community before going live.
- **Cost scales with communities, not users.** A menu is read once per community per cycle, however many members it has.

---

## 7. Models and technology choices

| Job | Choice | Why this one |
|---|---|---|
| Get new menu mail | **Gmail API `users.watch` + Cloud Pub/Sub**; **Microsoft Graph change notifications** for Outlook | Push-based, so no polling. Gmail watches must be renewed at least every 7 days (we renew daily); Outlook message subscriptions last under 3 days (we renew every 2 days). |
| Spot the menu mail | **multilingual-e5-small** embeddings + **logistic regression** | Small, fast, MIT-licensed, supports 100+ languages, so Tamil and Hindi menu mails work. A simple classifier on top is easy to retrain and explain. |
| Read digital menus | **Direct PDF / Excel parsing** | The text is already there, so no AI and no guessing. |
| Read photo menus | **OCR + vision LLM with a JSON schema check** | Vision LLMs read messy notice boards well, but research shows fully schema-correct output is far from guaranteed, so every result is validated and low-confidence results go to a human. |
| Match dish names | **pgvector** nearest-neighbour search on the dish catalogue | Knows "cabbage poriyal" ≈ "cabbage stir-fry", so likes and dislikes carry over between menus. Runs inside Postgres. |
| Predict a skip | **LightGBM** binary classifier, **calibrated** | The standard choice for tabular data. Calibration makes "0.8" mean an 80% chance. Cold start uses the hostel's vote share. |
| Rank Pick 3 | **LightGBM LambdaMART** (`lambdarank`) | Gradient-boosted trees remain state of the art for learning-to-rank on tabular features. |
| Live votes | **Redis** | Fast counters for "71% of Hostel B is skipping". |

**Skip-score features (examples):** dish affinity (from your votes, past skips and orders), live hostel vote share, day of week, time since your last order, exam or holiday flag.

---

## 8. Swiggy MCP integration

The prototype uses the **Swiggy Food MCP** for ordering and **Google's Gmail MCP server** (developer preview) to read the labelled menu mail.

| Journey step | Food MCP tool(s) |
|---|---|
| Find candidates near the hostel | `search_restaurants`, `search_menu` |
| Price each candidate with every fee and coupon | `update_food_cart`, `apply_food_coupon`, `get_food_cart` |
| Re-check the price, then order | `get_food_cart` → `place_food_order` (only after the user confirms) |

> Swiggy MCP production access is invite-based. The prototype simulates votes and order history with sample data.

---

## 9. Business impact

### Everyone wins

| | **Residents** (students and PG residents) | **Swiggy** | **Restaurants** |
|---|---|---|---|
| **Benefit 1** | Know tonight's menu without asking around | A daily reason to open the app, even on good nights | 24-hour forecast of bad-meal nights: prep more, waste less |
| **Benefit 2** | Order only on bad-meal nights, so the mess fee isn't wasted | Abandoned sessions become orders | A new ₹99–150 single-serve rescue combo segment |
| **Benefit 3** | 3 picks in under a minute, at the exact price shown | Menus of thousands of hostels and PGs: data no rival has | A clearly labelled promoted slot in Pick 3 |
| **Survey proof** | 50% likely to use it | 38% would order on Swiggy more often | 75% spend ₹250 or less on a solo meal |

Hostel and PG owners benefit too: anonymous weekly menu ratings show what to change.

### Revenue model

```
Added revenue = users × rescued orders per month × 12 × order value × 26.1% take rate
```

| Assumption | Conservative | Base | High |
|---|---|---|---|
| Students on Pulse | 3 lakh | 3 lakh | 3 lakh |
| PG residents on Pulse | 1.65 lakh (2.5%) | 3.3 lakh (5%) | 6.6 lakh (10%) |
| Rescued orders / person / month | 0.5 | 1 | 2 |
| Order value (student / PG) | ₹200 / ₹220 | ₹200 / ₹220 | ₹200 / ₹220 |
| Students (₹ Cr / year) | 4.7 | 18.8 | 37.6 |
| PG and co-living (₹ Cr / year) | 5.7 | 22.7 | 90.9 |
| **Total (₹ Cr / year)** | **10.4** | **≈ 41.5** | **128.5** |

**Upside not counted:** Solo mode for all 19.8 Mn monthly users (~₹930 Cr a year, base case), paid promoted slots for restaurants, and menu ratings for hostel and PG owners.

> Inputs: 3 lakh+ verified students (Swiggy Student Rewards, Aug 2025); 6.6 Mn co-living and PG beds of demand (Colliers India, 2025); 26.1% food take rate and 19.8 Mn monthly transacting users (Swiggy Q2 FY27 shareholder letter). Adoption and order rates are team assumptions, to be replaced with pilot data.

---

## 10. Execution plan

<p align="center"><img src="docs/images/roadmap.png" width="760" alt="Roadmap: pilot, scale, national" /></p>

```mermaid
gantt
    title Swiggy Pulse rollout
    dateFormat  YYYY-MM-DD
    axisFormat  %b %Y
    section Pilot
    GLIM + 2 Chennai campuses, 20 PGs (≤100 connector test users)  :p1, 2027-01-04, 8w
    A/B test: half get Pulse                                        :p2, 2027-01-18, 6w
    section Scale
    Google verification + CASA audit                               :s0, 2027-02-01, 8w
    Connector opens to all, Outlook added                          :s1, after s0, 4w
    50 campuses, 1,000 PGs; Rescue Forecast live                   :s2, 2027-04-01, 12w
    section National
    All Student Rewards campuses (3,500+), PG chain partners       :n1, 2027-07-01, 24w
```

| Phase | When | Scope |
|---|---|---|
| **Pilot** | Weeks 1–8 | GLIM + 2 Chennai campuses and 20 PGs. Mail connector (within Google's 100-test-user limit) plus photos. A/B test: half get Pulse. |
| **Scale** | Months 3–6 | Connector opens to everyone after Google's review; Outlook added. 50 campuses, 1,000 PGs. Rescue Forecast goes live. |
| **National** | Month 7+ | All Student Rewards campuses (3,500+), then PG and co-living operator partners. |

Dates in the chart are illustrative.

---

## 11. Guardrails

| Risk | Guardrail |
|---|---|
| **Mail privacy** | The connector checks only sender and subject first, opens only mail it recognises as a menu, and deletes the raw mail after reading. Only the structured menu is kept. |
| **Consent** | Built to India's DPDP Rules 2025, which come fully into force in May 2027. |
| **Google review** | `gmail.readonly` is a restricted scope, so reading mail on a server needs Google verification and a yearly CASA security audit. The pilot runs within Google's 100-test-user limit; verification happens before scale. |
| **Connector silently stops** | Gmail watches renewed daily, Outlook subscriptions every 2 days; history sync catches missed mail. |
| **Wrong menu** | Schema check plus confidence score; low confidence triggers a user or member check before going live. |
| **Stale menu** | Reminder at day N−1 of the cycle; the menu is marked unconfirmed once the cycle ends. |
| **Price Lock cost** | Capped at ₹10 per order, Pick 3 orders only. |
| **Pushy notifications** | Rescue nudge at most once per session, with opt-out. |
| **Hostel or PG owner pushback** | Anonymous ratings go to them as a weekly report; good nights say "eat in". |

---

## 12. Pilot targets

| Area | Target | In plain words |
|---|---|---|
| Menu mail detection | Precision ≥ 98%, recall ≥ 95% | When Pulse says "this is a menu", it's right 98 times in 100, and it catches 95 of every 100 real menu mails. |
| Dish extraction | ≥ 97% from PDFs, ≥ 90% from photos, before confirmation | Photos are harder; the confirm step catches the rest. |
| Menu freshness | ≥ 90% of active menus current | Shows the reminders work. |
| Skip model | AUC ≥ 0.75, beating a vote-only baseline | Clearly better than a coin toss, and better than copying the hostel vote. |
| Pick 3 ranking | NDCG@3 +10% vs a popularity baseline | Its top 3 beat simply showing the 3 most popular dishes. |
| Conversion | +5 pts session-to-order vs control | More app visits end in an order. |
| Retention | 40%+ repeat use within 4 weeks | Students come back. |
| Price Lock accuracy | Within ₹10 on 95% of orders | The locked price holds. |

---

## 13. Repository contents

```
.
├── README.md                          ← you are here
└── docs/
    ├── Swiggy-Pulse-Business-Case.pdf ← competition business case
    └── images/                        ← app mock-ups and diagrams used above
        ├── app-home-pulse.png
        ├── journey-1-alert.png … journey-4-price-lock.png
        ├── pulse-on.png · pulse-off.png · pulse-paused.png
        ├── card-mail.png · card-photo.png · card-confirm.png · card-remind.png
        ├── bill-gauge.png
        └── roadmap.png
```

---

## 14. Team

**Team Fourcast** — *four of us, forecasting bad-meal nights.*
Great Lakes Institute of Management, Chennai.

- Pavitra Poojary
- Haripriya M
- Krishna Kailash Chandra
- Jean Roderick A

---

## 15. Sources

- Swiggy *Food for Thought 2.0* challenge brief — foodforthoughtchallenge.in
- Swiggy Q2 FY27 shareholder letter (Oct 2026): food delivery GOV, take rate, monthly transacting users
- Swiggy Student Rewards update (Aug 2025): verified students and campuses
- Colliers India (2025): co-living and PG bed demand
- Google Gmail API, *Push notifications* guide: `users.watch`, Pub/Sub, 7-day renewal
- Microsoft Graph, *Change notifications for Outlook resources*: subscription lifetimes
- Google, restricted Gmail scopes policy and CASA security assessment
- MeitY, Digital Personal Data Protection Rules 2025 (phased commencement to May 2027)
- *Multilingual E5 Text Embeddings* (Wang et al.), model card for multilingual-e5-small
- Lyzhin et al., *Which Tricks Are Important for Learning to Rank?* (LambdaMART in LightGBM)
- SO-Bench (2025): benchmark of schema-grounded structured output from vision models
- Team survey of 73 students, December 2026

---

<div align="center">

**When the mess messes up, Pulse picks up.** 🧡

</div>
