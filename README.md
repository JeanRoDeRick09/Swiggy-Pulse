<p align="center">
  <img src="assets/banner.png" alt="Swiggy Pulse: When the mess messes up, Pulse picks up" width="100%" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Swiggy-Food%20for%20Thought%202.0-FC8019?style=for-the-badge" alt="Swiggy Food for Thought 2.0" />
  <img src="https://img.shields.io/badge/Team-Fourcast-7A2E12?style=for-the-badge" alt="Team Fourcast" />
  <img src="https://img.shields.io/badge/Survey-73%20students-1BA672?style=for-the-badge" alt="73 students surveyed" />
  <img src="https://img.shields.io/badge/Built%20on-Swiggy%20Food%20MCP-FC8019?style=for-the-badge" alt="Built on Swiggy Food MCP" />
  <a href="https://drive.google.com/drive/folders/14smy_pR5l46-GwRZ6qRQy7ehnHrY2bNC?usp=sharing"><img src="https://img.shields.io/badge/Research-Videos%20%26%20survey-4285F4?style=for-the-badge&logo=googledrive&logoColor=white" alt="Research videos and survey responses on Google Drive" /></a>
</p>

<p align="center">
  <b>One button in the Swiggy app that knows your hostel or PG menu,<br/>and steps in only when the meal fails you.</b>
</p>

<p align="center">
  <a href="assets/Swiggy-Pulse-Business-Case.pdf">📄 Business case</a> ·
  <a href="assets/Survey-Responses.pdf">📊 Survey responses</a> ·
  <a href="https://drive.google.com/drive/folders/14smy_pR5l46-GwRZ6qRQy7ehnHrY2bNC?usp=sharing">🎥 Research videos &amp; survey</a> ·
  <a href="#-the-problem">😩 Problem</a> ·
  <a href="#-meet-swiggy-pulse">🔘 Solution</a> ·
  <a href="#-a-night-with-pulse">📱 Journey</a> ·
  <a href="#%EF%B8%8F-under-the-hood">⚙️ Architecture</a> ·
  <a href="#-everyone-wins">💸 Impact</a> ·
  <a href="#%EF%B8%8F-the-plan">🗺️ Roadmap</a>
</p>

> [!NOTE]
> **Swiggy Pulse is a student concept** for Swiggy's *Food for Thought 2.0* challenge, not an official Swiggy product. All app screens are concept mock-ups in Swiggy's style; dishes, restaurants and prices in them are illustrative.

---

## 😩 The problem

> *"What should Swiggy build next for India's college students?"* — the challenge brief

<p align="center"><img src="assets/story.png" alt="Meera's 9:30 pm problem, minute by minute" width="100%" /></p>

Meera (an illustrative student built from our survey) skips a bad mess dinner, scrolls for 12 minutes, watches a ₹149 roll turn into a ₹267 bill, and gives up for instant noodles. Swiggy loses the order, and Meera loses her evening.

> [!IMPORTANT]
> ### 💡 The insight
> **The mess menu decides when students order, and it's published days in advance** by mail, WhatsApp or the notice board. Students know it. **Swiggy never sees it.**
>
> So bad-meal nights are *predictable*, and the same is true in **PGs, co-living homes and working women's hostels**.

---

## 📊 What 73 students told us

> [!TIP]
> ### 🎥 See the research for yourself
> Read the **full survey responses** right here, or watch our **campus research videos** on Google Drive:
>
> **[📊 Survey responses (PDF, in this repo) →](assets/Survey-Responses.pdf)**
>
> **[📂 Open the research folder on Google Drive →](https://drive.google.com/drive/folders/14smy_pR5l46-GwRZ6qRQy7ehnHrY2bNC?usp=sharing)**

<p align="center"><img src="assets/survey.png" alt="Survey results: 60% skip, 60% scroll 10+ min, 48% bill shock, 67% padding, 55% ghosted, 69% would check menu" width="100%" /></p>

<details>
<summary><b>📋 Full survey numbers</b> (click to expand)</summary>

<br/>

| Finding | Result |
|---|:---:|
| Skip a mess meal on **3+ days a week** | **60%** |
| Browse **10+ minutes** before a solo order | **60%** |
| Left because the **final bill was too high** (the #1 reason) | **48%** |
| Added food they **didn't want** to unlock free delivery or a coupon | **67%** |
| Left without ordering and **didn't come back** to the same app | **55%** |
| Would check a **daily photo of the mess menu** | **69%** |
| Get **leftovers** from solo orders | **67%** |
| Spend **₹250 or less** on a solo meal | **75%** |
| **Likely to use** the concept (4 or 5 out of 5) | **50%** |
| Would order on Swiggy **more often** with it | **38%** |
| Median solo bill vs median dish price | **₹262 vs ₹226 (+16%)** |

**Most useful feature:** Pick 3 (26%) · Price Lock (22%) · mess-menu check (20.5%) · right-size portion (13.7%) · gentle reminder (11%).

*n = 73, December 2026; 49% live in a campus hostel. Percentages read from the Google Forms summary; the bill medians come from about 60 of 70 answers.*

</details>

---

## 🔘 Meet Swiggy Pulse

<table>
<tr>
<td width="40%" align="center">
  <img src="assets/app-home-pulse.png" width="270" alt="Swiggy home screen with the Pulse button next to VEG" />
</td>
<td>

### One button, right next to VEG

Switch Pulse on once. From then on it:

- 🍛 **knows tonight's menu** at your hostel or PG
- 🔮 **predicts whether you'll skip it**, using the dishes, your past votes and your hostel's live vote
- 😌 stays quiet on good nights: *"Tonight looks good. Eat in ✓"*
- 🔥 on bad nights, offers **3 meals under your budget at a locked price**

<br/>

| <img src="assets/pulse-off.png" width="64"/> | <img src="assets/pulse-on.png" width="64"/> | <img src="assets/pulse-paused.png" width="64"/> |
|:---:|:---:|:---:|
| **Off** | **On** | **Paused** |

It also gets its own tab: **Food · EatRight · Reorder · Pulse**.

</td>
</tr>
</table>

### ✨ What Pulse unlocks

| | Feature | What it does | Why we know it matters |
|:---:|---|---|---|
| 🎯 | **Pick 3** | 3 taps (all-in budget, hunger, time) → 3 single-serve meals: one familiar, one new, one hostel favourite | **26%** picked it as most useful |
| 🔒 | **Price Lock** | Shows the final bill with every fee and coupon. If checkout is higher, Swiggy covers the gap (up to ₹10) | **22%** picked it as most useful |
| 🥣 | **Portion for one** | Hunger sets the portion, so no padding to hit free delivery | **67%** get leftovers today |
| 👋 | **Rescue nudge** | After a few minutes of browsing: *"Can't decide? 3 picks under ₹200."* Once per session | **55%** leave without ordering |
| 📈 | **Rescue Forecast** | Tomorrow's bad-meal nights, by area, go to restaurants 24 h ahead to prep ₹99–150 combos | For partner restaurants |

> [!TIP]
> **Price Lock in one line:** you see ₹140, you pay ₹140. If fees push checkout to ₹146, Swiggy pays the ₹6. The cap is ₹10 per order and it applies to Pick 3 orders only, so Swiggy's cost is always small and predictable. If the gap is bigger, the app shows the new price before you pay.

---

## 📥 How the menu gets in

**Capture comes first. Communities are optional, but make it easier for everyone.**

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#FFE6CF','primaryBorderColor':'#FC8019','primaryTextColor':'#4A2511','lineColor':'#B8470B','edgeLabelBackground':'#FFF6EE','tertiaryColor':'#FFF6EE','labelTextColor':'#7A2E12','loopTextColor':'#7A2E12','labelBoxBkgColor':'#FFE6CF','labelBoxBorderColor':'#FC8019','fontFamily':'Poppins, Arial','clusterBkg':'#FFF6EE','clusterBorder':'#FCDCC2'}}}%%
flowchart LR
    subgraph C1["① Capture"]
        M["📧 Menu mail<br/>Gmail / Outlook"]
        P["📸 Any other menu<br/>notice board · WhatsApp · printed"]
    end
    subgraph C2["② Read"]
        D{"PDF or Excel?"}
        PARSE["Parse directly<br/>no AI"]
        VIS["OCR + vision LLM<br/>JSON-schema check"]
    end
    subgraph C3["③ Confirm"]
        Q{"In a community?"}
        SOLO["You confirm"]
        COMM["Curator OK or<br/>3 members say yes"]
    end
    LIVE(["✅ Menu live"])
    REM["④ Remind<br/>day N−1 of the cycle"]

    M -->|"connector spots it automatically"| D
    P --> VIS
    D -- yes --> PARSE
    D -- "no, it's an image" --> VIS
    PARSE --> Q
    VIS --> Q
    Q -- no --> SOLO --> LIVE
    Q -- yes --> COMM --> LIVE
    LIVE --> REM -->|"new menu due"| C1

    classDef hot fill:#FC8019,stroke:#B8470B,color:#ffffff,font-weight:bold
    class LIVE hot
```

<table>
<tr>
<td align="center" width="25%"><img src="assets/card-mail.png" width="230"/><br/><b>① Capture: mail</b><br/><sub>The connector spots the menu mail on its own. No forwarding.</sub></td>
<td align="center" width="25%"><img src="assets/card-photo.png" width="230"/><br/><b>① Capture: photo</b><br/><sub>Any other menu: snap it or share it to Pulse.</sub></td>
<td align="center" width="25%"><img src="assets/card-confirm.png" width="230"/><br/><b>③ Confirm</b><br/><sub>You confirm, or your community votes.</sub></td>
<td align="center" width="25%"><img src="assets/card-remind.png" width="230"/><br/><b>④ Remind</b><br/><sub>On a 7-day menu, a nudge on day 6.</sub></td>
</tr>
</table>

<details>
<summary><b>🧾 The menu data model</b> (click to expand)</summary>

<br/>

Every menu, from mail or photo, becomes one structured record:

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

</details>

---

## 📱 A night with Pulse

**From alert to order in under a minute.**

| ① 9:00 pm | ② 9:30:10 | ③ 9:30:35 | ④ 9:30:50 |
|:---:|:---:|:---:|:---:|
| <img src="assets/journey-1-alert.png" width="185"/> | <img src="assets/journey-2-three-taps.png" width="185"/> | <img src="assets/journey-3-pick3.png" width="185"/> | <img src="assets/journey-4-price-lock.png" width="185"/> |
| 🔔 **Bad-meal alert** | 👆 **3 taps** | 🎯 **3 picks, locked** | 🔒 **₹140 seen = ₹140 paid** |
| *"Cabbage again? We'd never do that to you 😘"* | ₹150 all-in · proper meal · 30 min | familiar · new · hostel favourite | full bill + Price Lock |

<details>
<summary><b>🔍 What happens behind each tap</b> (click to expand)</summary>

<br/>

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#FFE6CF','primaryBorderColor':'#FC8019','primaryTextColor':'#4A2511','lineColor':'#B8470B','edgeLabelBackground':'#FFF6EE','tertiaryColor':'#FFF6EE','labelTextColor':'#7A2E12','loopTextColor':'#7A2E12','labelBoxBkgColor':'#FFE6CF','labelBoxBorderColor':'#FC8019','actorBkg':'#FC8019','actorTextColor':'#ffffff','actorBorder':'#B8470B','noteBkgColor':'#FFF6EE','noteBorderColor':'#FC8019','signalColor':'#7A2E12','fontFamily':'Poppins, Arial'}}}%%
sequenceDiagram
    autonumber
    actor Meera
    participant App as Swiggy app
    participant Pulse as Pulse service
    participant MCP as Swiggy Food MCP

    Note over Pulse: Tonight's menu already captured and confirmed
    Pulse->>Pulse: Skip score (LightGBM) + live hostel votes
    alt skip score > 0.6
        Pulse-->>Meera: "Cabbage again? 3 dinners under ₹150, price locked 🔒"
    else good night
        Pulse-->>Meera: "Tonight looks good. Eat in ✓"
    end
    Meera->>App: SHOW ME 😍 → 3 taps
    App->>MCP: search_restaurants + search_menu
    MCP-->>App: Nearby dishes within the ETA
    App->>MCP: update_food_cart + apply_food_coupon
    MCP-->>App: Final payable price for each
    App->>App: Keep ≤ ₹150 all-in, rank with LambdaMART, top 3
    App-->>Meera: 3 picks with locked prices
    Meera->>App: Order ghee podi dosa, ₹140
    App->>MCP: get_food_cart (re-check)
    alt within locked price + ₹10
        App->>MCP: place_food_order (after she confirms)
    else gap > ₹10
        App-->>Meera: Show the new price first
    end
    Pulse-->>Meera: Next morning: "Good call?" 👍 / 👎
```

</details>

---

## ⚙️ Under the hood

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#FFE6CF','primaryBorderColor':'#FC8019','primaryTextColor':'#4A2511','lineColor':'#B8470B','edgeLabelBackground':'#FFF6EE','tertiaryColor':'#FFF6EE','labelTextColor':'#7A2E12','loopTextColor':'#7A2E12','labelBoxBkgColor':'#FFE6CF','labelBoxBorderColor':'#FC8019','fontFamily':'Poppins, Arial','clusterBkg':'#FFF6EE','clusterBorder':'#FCDCC2'}}}%%
flowchart TB
    subgraph SRC["📥 Menu sources"]
        GM["Gmail<br/>users.watch → Pub/Sub<br/>renewed daily"]
        OL["Outlook<br/>Graph subscription<br/>renewed every 2 days"]
        PH["Photos<br/>camera · share sheet"]
    end
    subgraph PIPE["🧠 Menu pipeline (the only new system)"]
        FIL["Sender + subject pre-filter"]
        CLS["Menu-mail classifier<br/>multilingual-e5-small + LR"]
        PAR["PDF / Excel parser"]
        OCR["OCR + vision LLM<br/>schema-validated"]
        MAT["Dish matcher<br/>pgvector"]
        CNF["Confirm<br/>user · curator · 3 members"]
        SCH["Cycle scheduler"]
    end
    subgraph DATA["🗄️ Data"]
        PG[("Postgres + pgvector")]
        RD[("Redis<br/>live votes")]
    end
    subgraph AI["🔮 Prediction"]
        SKIP["Skip score<br/>LightGBM, calibrated"]
        RANK["Pick 3 ranker<br/>LightGBM LambdaMART"]
        FC["Rescue Forecast"]
    end
    subgraph SWG["🧡 Existing Swiggy"]
        MCP["Food MCP<br/>search · cart · coupon · order"]
        SR["Student Rewards"]
        PUSH["Push"]
    end
    APP(["📱 Swiggy app<br/>Pulse button"])
    RES(["🧑‍🍳 Restaurants"])

    GM --> FIL
    OL --> FIL
    FIL --> CLS
    CLS -->|"menu mail"| PAR
    CLS -->|"image attachment"| OCR
    PH --> OCR
    PAR --> MAT
    OCR --> MAT
    MAT --> CNF --> PG
    PG --> SCH --> PUSH
    PG --> SKIP
    RD --> SKIP
    SKIP --> PUSH --> APP
    APP -->|"3 taps"| MCP --> RANK --> APP
    APP -->|"votes"| RD
    SKIP --> FC --> RES
    SR --> APP

    classDef hot fill:#FC8019,stroke:#B8470B,color:#ffffff,font-weight:bold
    class APP,RES hot
```

**Four design principles**

| | Principle | What it means |
|:---:|---|---|
| ♻️ | **Reuse Swiggy, add one pipeline** | Search, cart, coupons and ordering stay in Swiggy's services via the Food MCP. Only the menu pipeline is new. |
| 🎯 | **AI only where needed** | PDFs and Excel are parsed directly. AI reads photos and spots menu mails, and its output is always schema-checked. |
| 🙋 | **A human check where AI could be wrong** | Low-confidence reads go to the user or community before going live. |
| 📉 | **Cost scales with communities, not users** | A menu is read once per community per cycle, however many members it has. |

<details>
<summary><b>🧪 Models and technology, with the reason for each</b> (click to expand)</summary>

<br/>

| Job | Choice | Why |
|---|---|---|
| Get new menu mail | Gmail `users.watch` + Pub/Sub · Microsoft Graph for Outlook | Push-based, no polling. Gmail watches expire after 7 days (renewed daily); Outlook subscriptions last under 3 days (renewed every 2 days). |
| Spot the menu mail | **multilingual-e5-small** + logistic regression | Small, fast, MIT-licensed, 100+ languages, so Tamil and Hindi mails work. Easy to retrain and explain. |
| Read digital menus | Direct PDF / Excel parsing | The text is already there. No AI, no guessing. |
| Read photo menus | OCR + vision LLM, **JSON-schema checked** | Strong on messy notice boards, but research shows fully schema-correct output isn't guaranteed, so every result is validated and low confidence goes to a human. |
| Match dish names | **pgvector** | Knows *cabbage poriyal ≈ cabbage stir-fry*, so tastes carry over. Runs inside Postgres. |
| Predict a skip | **LightGBM**, calibrated | The standard for tabular data. Calibration makes 0.8 mean an 80% chance. Cold start uses the hostel vote. |
| Rank Pick 3 | **LightGBM LambdaMART** | Gradient-boosted trees remain state of the art for learning-to-rank on tabular features. |
| Live votes | **Redis** | Fast counters for *"71% of Hostel B is skipping"*. |

**Skip-score features:** dish affinity (votes, past skips, orders) · live hostel vote share · day of week · time since last order · exam or holiday flag.

</details>

### 🔌 Swiggy MCP in the prototype

| Step | Food MCP tools |
|---|---|
| Find meals near the hostel | `search_restaurants` · `search_menu` |
| Price each one with every fee and coupon | `update_food_cart` · `apply_food_coupon` · `get_food_cart` |
| Re-check the price, then order | `get_food_cart` → `place_food_order` (only after the user confirms) |

The prototype also uses Google's **Gmail MCP server** (developer preview) to read the menu mail. Swiggy MCP production access is invite-based, so votes and order history use sample data.

---

## 💸 Everyone wins

<p align="center"><img src="assets/wins.png" alt="Residents, Swiggy and restaurants all win; about 42 crore rupees a year in the base case" width="100%" /></p>

<details>
<summary><b>🧮 How we got ~₹42 Cr</b> (click to expand)</summary>

<br/>

```
Added revenue = users × rescued orders per month × 12 × order value × 26.1% take rate
```

| Assumption | Conservative | Base | High |
|---|:---:|:---:|:---:|
| Students on Pulse | 3 lakh | 3 lakh | 3 lakh |
| PG residents on Pulse | 1.65 lakh (2.5%) | 3.3 lakh (5%) | 6.6 lakh (10%) |
| Rescued orders / person / month | 0.5 | 1 | 2 |
| Order value (student / PG) | ₹200 / ₹220 | ₹200 / ₹220 | ₹200 / ₹220 |
| Students (₹ Cr / yr) | 4.7 | 18.8 | 37.6 |
| PG and co-living (₹ Cr / yr) | 5.7 | 22.7 | 90.9 |
| **Total (₹ Cr / yr)** | **10.4** | **≈ 41.5** | **128.5** |

*Inputs: 3 lakh+ verified students (Swiggy Student Rewards, Aug 2025); 6.6 Mn co-living and PG beds of demand (Colliers India, 2025); 26.1% take rate and 19.8 Mn monthly transacting users (Swiggy Q2 FY27 letter). Adoption and order rates are team assumptions, to be replaced with pilot data.*

</details>

---

## 🗺️ The plan

<p align="center"><img src="assets/roadmap.png" alt="Roadmap: pilot, scale, national" width="100%" /></p>

| | Phase | When | What happens |
|:---:|---|---|---|
| 🏠 | **Pilot** | Weeks 1–8 | GLIM + 2 Chennai campuses and 20 PGs. Mail connector (within Google's 100-test-user limit) plus photos. A/B test: half get Pulse. |
| 🏢 | **Scale** | Months 3–6 | Connector opens to everyone after Google's review; Outlook added. 50 campuses, 1,000 PGs. Rescue Forecast goes live. |
| 🚀 | **National** | Month 7+ | All 3,500+ Student Rewards campuses, then PG and co-living operator partners. |

### 🛡️ Guardrails

| Risk | How we handle it |
|---|---|
| 🔐 **Mail privacy** | The connector checks only sender and subject first, opens only mail it recognises as a menu, and deletes the raw mail after reading. |
| 📜 **Consent** | Built to India's DPDP Rules 2025, in full force from May 2027. |
| ✅ **Google review** | Reading Gmail on a server needs Google verification plus a yearly CASA security audit. The pilot runs within the 100-test-user limit; the audit comes before scale. |
| 🔌 **Connector silently stops** | Gmail watch renewed daily, Outlook every 2 days; history sync catches missed mail. |
| ❌ **Wrong menu** | Schema check plus a confidence score; low confidence triggers a member check. |
| ⏰ **Stale menu** | Reminder on day N−1; menu marked unconfirmed once the cycle ends. |
| 💰 **Price Lock cost** | ₹10 cap per order, Pick 3 orders only. |
| 🔕 **Pushy notifications** | Rescue nudge at most once per session, with opt-out. |

### 🎯 Pilot targets

| Area | Target | In plain words |
|---|:---:|---|
| Menu mail detection | **≥ 98% precision · ≥ 95% recall** | Right 98 times in 100 when it says "menu", and catches 95 of every 100 menu mails. |
| Dish extraction | **≥ 97% PDFs · ≥ 90% photos** | Before confirmation; the confirm step catches the rest. |
| Menu freshness | **≥ 90%** of active menus | The reminders work. |
| Skip model | **AUC ≥ 0.75** | Clearly better than a coin toss, and better than copying the hostel vote. |
| Pick 3 ranking | **NDCG@3 +10%** vs popularity | Its top 3 beat just showing the most popular dishes. |
| Conversion | **+5 pts** session-to-order | More app visits end in an order. |
| Retention | **40%+** repeat in 4 weeks | Students come back. |
| Price Lock | Within **₹10** on 95% of orders | The locked price holds. |

---

## 📁 What's in this repo

```
.
├── README.md                              ← you are here
└── assets/
    ├── Swiggy-Pulse-Business-Case.pdf     ← competition business case
    ├── Survey-Responses.pdf               ← full Google Forms survey summary
    ├── banner.png · story.png · survey.png · wins.png · footer.png
    ├── app-home-pulse.png · journey-1…4-*.png
    ├── pulse-on.png · pulse-off.png · pulse-paused.png
    ├── card-mail.png · card-photo.png · card-confirm.png · card-remind.png
    └── roadmap.png
```

---

## 👥 Team Fourcast

*Four of us, forecasting bad-meal nights.* 🔮
**Great Lakes Institute of Management, Chennai**

| 🧡 | 🧡 | 🧡 | 🧡 |
|:---:|:---:|:---:|:---:|
| **Pavitra Poojary** | **Haripriya M** | **Krishna Kailash Chandra** | **Jean Roderick A** |

---

<details>
<summary><b>📚 Sources</b></summary>

<br/>

- Swiggy *Food for Thought 2.0* challenge brief (foodforthoughtchallenge.in)
- Swiggy Q2 FY27 shareholder letter, Oct 2026 (food GOV, take rate, monthly transacting users)
- Swiggy Student Rewards update, Aug 2025 (verified students, campuses)
- Colliers India, 2025 (co-living and PG bed demand)
- Google Gmail API, *Push notifications* guide (`users.watch`, Pub/Sub, 7-day renewal)
- Microsoft Graph, *Change notifications for Outlook resources* (subscription lifetimes)
- Google restricted Gmail scopes policy and CASA security assessment
- MeitY, Digital Personal Data Protection Rules 2025 (phased commencement to May 2027)
- Wang et al., *Multilingual E5 Text Embeddings*; multilingual-e5-small model card
- Lyzhin et al., *Which Tricks Are Important for Learning to Rank?* (LambdaMART in LightGBM)
- SO-Bench, 2025 (schema-grounded structured output from vision models)
- Team survey of 73 students, December 2026: [research videos and survey responses (Google Drive)](https://drive.google.com/drive/folders/14smy_pR5l46-GwRZ6qRQy7ehnHrY2bNC?usp=sharing)

</details>

<p align="center"><img src="assets/footer.png" alt="When the mess messes up, Pulse picks up" width="100%" /></p>
