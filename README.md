# 💧 NudgeFlow AI
### Water conservation through behavioural nudges: fair, multilingual, AI-driven and free to run

**Author:** Devesh Roy

NudgeFlow AI is a complete water-utility platform built in **one Google Colab notebook**. It studies how every home uses water and sends each home the *right* nudge (message, tip, challenge, alert or upgrade suggestion), in the home's own language and at the right time. It never asks families who already use too little to cut further.

The utility gets a dashboard with:
- AI forecasts and leak detection
- fairness and equity checks
- impact reports and state comparison
- an upgrade recommendation engine
- a free phone-notification centre

![Citizen home](screenshots/02_citizen_home.png)

---

## 📑 Contents
1. [What is in this project](#-what-is-in-this-project)
2. [Files](#-files)
3. [How to run](#️-how-to-run)
4. [About the data](#️-about-the-data)
5. [Architecture](#️-architecture)
6. [Citizen app (screenshots)](#-citizen-app)
7. [Utility dashboard (screenshots)](#️-utility-dashboard)
8. [AI models](#-ai-models)
9. [Formulas](#-formulas)
10. [Free notifications (ntfy)](#-free-notifications-ntfy)
11. [Fairness and safety rules](#️-fairness-and-safety-rules)
12. [Key results](#-key-results)
13. [Limitations](#️-limitations)
14. [Built with](#️-built-with)

---

## 🧭 What is in this project

The work is organised into **three parts**, which all run together in the final notebook:

| Part | Question it answers | Main features |
|---|---|---|
| **⚖️ Income Sensitivity** | Who is rich or poor, who uses how much, who pays how much, and how can nudges be fair? | Income AI, four fair boxes, fair bill and what-if, guarded messages, equity report, fair pilot, policy lab, help schemes |
| **🚀 Impact at Scale** | How much water, money, energy and CO₂ do nudges save, where, and what if we scale up? | Pilot impact, ward pilot test, forecast and drivers AI, 5-state comparison, water purification, scale-up planner |
| **🧩 Complementary Approach** | What works *alongside* nudges? | Leak detection, upgrade recommendations, budget planner, demand forecast and supply stress, service requests, free notifications |

The final notebook brings everything together in one app with two websites:
- **📱 Citizen app** in English, हिंदी, Hinglish and ಕನ್ನಡ
- **🏛️ Utility dashboard** (demo staff PIN `1234`)

Both have **dark/light mode** and an optional **water animation**.

---

## 📁 Files

| File | What it is |
|---|---|
| `NudgeFlow_AI_Platform_ULTIMATE.ipynb` | **The final project**: data pipeline, all AI models, all three parts, notification centre and the app |
| `NudgeFlow_P1_Income_Sensitivity.ipynb` | Part 1 as its own project, plus income clusters, income report, usage report and Excel export |
| `NudgeFlow_P2_Impact_at_Scale.ipynb` | Part 2 as its own project, plus city comparison, impact by water source, conservation levers and notifications |
| `bengaluru_hospet_household_water_3000.csv` | 3,000 Bengaluru and Hospet households (use, income, members, bills) |
| `Bengaluru_Hospet_Water_Conservation_Dataset.xlsx` | 200 water records: source, cleanliness, purification method, nudge |
| `Water_Conservation_Nudge_Dataset_200_Records.xlsx` | Official reference figures, 200-home 5-state nudge study, ward pilot |
| `Water_Supply_and_Impact_Dataset.xlsx` | 39 localities × 12 months: supply, losses, pilot impact, assumptions |
| `screenshots/` | The pictures used in this README |

While it runs, the notebook writes its helper modules itself with `%%writefile`. You do not upload them:
- `nf_income.py`
- `nf_impact.py`
- `nf_upgrade.py`
- `nf_notify.py`

---

## ▶️ How to run

1. Open `NudgeFlow_AI_Platform_ULTIMATE.ipynb` in **Google Colab**.
2. Click **Runtime → Run all**.
3. When Part 1 asks, upload the 4 data files. You can also put them in `My Drive/NudgeFlow`.
4. Wait about 3–5 minutes. The last cell prints a public `https://….gradio.live` link.
5. In the app:
   - **Citizen app:** pick a demo home and press **Open**, or register with your own mobile.
   - **Utility dashboard:** enter PIN `1234`.

![Login](screenshots/01_login.png)

**Optional settings** (Colab Secrets 🔑 or environment variables). Keys and passwords never go in the code.

| Setting | What it does |
|---|---|
| `NF_STAFF_PIN` | Dashboard PIN (default `1234`) |
| `NF_WARMUP_DAYS` | Simulated pilot nights before launch (default 21) |
| `NTFY_SERVER` | Your own ntfy server (default `https://ntfy.sh`) |
| `NF_PUSH_DRY_RUN=1` | Log notifications without sending them |
| `NF_PUSH=0` | Turn notifications off |
| `NF_APP_URL` | Link opened when a notification is tapped |
| `SMSGATE_USER` / `SMSGATE_PASS` | Optional SMS from **your own** Android phone (free SMS Gateway app) |

---

## 🗂️ About the data

**All data is synthetic.** We could not get enough real household data, so the datasets were generated to be realistic and **calibrated to public sources**. Kaggle water datasets, Jal Jeevan Mission figures, CPHEEO norms and BWSSB tariffs are **reference sources** only; no data was copied from them.

- **Names** are realistic but invented.
- **Phone numbers** are placeholders and are **never contacted**.
- **From the 4 files, the notebook builds:**
  - **3,200 homes**: 3,000 in Bengaluru and Hospet, plus 200 from the 5-state study (Chennai, Hyderabad, Jaipur, Patna, Pune)
  - **1,168,000** daily meter rows (one year, up to 31 Oct 2026)
  - **288,000** past notifications
  - **172,800** fifteen-minute leak-meter readings
- **Labelled assumptions:** energy per kL, CO₂ factor, tariff fixed charges, tanker price, upgrade costs and savings.

---

## 🏗️ Architecture

```
 4 dataset files ──► Part 1b: build homes, daily use, bills, notifications, leak readings
                         │
                         ▼
 House profiles ─► Leak AI ─► Demand forecast ─► Income AI ─► Groups ─► Best send time ─► Nudge AI (bandit)
                         │
                         ▼
 Message library ─► Guardrail (fairness) ─► Tomorrow's outbox ─► Equity report ─► Impact calculator
                         │
                         ▼
 Backend engine (SQLite + 11 nightly modules):
   Ingestion → Features → Forecaster → Leak detector → Income estimator → Segmenter
   → Guardrail → Nudge selector → Message writer → Sender → Learner
                         │
                         ▼
 Add-on modules: nf_income (Income Sensitivity) · nf_impact (Impact at Scale)
                 nf_upgrade (Upgrade Lab) · nf_notify (Notification centre)
                         │
                         ▼
 Gradio app: 📱 Citizen app (4 languages) · 🏛️ Utility dashboard · ℹ️ How it works
```

---

## 📱 Citizen app

Available in English, हिंदी, Hinglish and ಕನ್ನಡ, with dark/light mode.

| Page | What the family sees |
|---|---|
| 🏠 Home | Owner, connection number, today's use, bill, profit/loss this month, goals |
| 📊 My usage | Live meter, last 24 hours, use per person vs the 135 L need |
| 🧾 Bills | Monthly bills, expected bill, money saved |
| 🚰 Leakage check | Night flow, 30-day flow, leak history, where leaks hide |
| 🛠️ Service | Report a leak, burst or no water with GPS and a photo; track the plumber |
| 🔔 Alerts · 🎯 Goals · 🏆 Leaderboard · 💡 Tips | Messages, personal goals, Water Cup, tips |
| 🧮 Calculator · 🎯 Challenges · 🌏 Compare & learn | What-if use calculator, badges and passport, state quiz |
| ⚖️ My fair plan · 🧾 Fair bill & what-if · 🤝 Help & schemes | Income Sensitivity pages |
| 🏘️ Locality impact · 💧 Safe water · 🚰 State impact | Impact at Scale pages |
| 🛠️ My upgrades | Recommended upgrades with reason, cost, water saved, payback, 14-day demand outlook |
| 🔔 Notifications | Free phone notifications through ntfy |

**Home** | **My usage**
:---:|:---:
![Home](screenshots/02_citizen_home.png) | ![Usage](screenshots/03_citizen_usage.png)

**Bills** | **Leakage check**
:---:|:---:
![Bills](screenshots/04_citizen_bills.png) | ![Leakage](screenshots/05_citizen_leakage.png)

**⚖️ My fair plan** | **🧾 Fair bill & what-if**
:---:|:---:
![Fair plan](screenshots/06_citizen_fair_plan.png) | ![Fair bill](screenshots/07_citizen_fair_bill.png)

**🛠️ My upgrades** | **💧 Safe water**
:---:|:---:
![Upgrades](screenshots/08_citizen_upgrades.png) | ![Safe water](screenshots/09_citizen_safe_water.png)

**🧮 Calculator** | **🔔 Notifications (ntfy)**
:---:|:---:
![Calculator](screenshots/10_citizen_calculator.png) | ![Notifications](screenshots/11_citizen_notifications.png)

**ಕನ್ನಡ + dark mode**

![Kannada dark](screenshots/12_citizen_kannada_dark.png)

---

## 🏛️ Utility dashboard

The dashboard is protected by the staff PIN.

**Core pages:**
- Overview, live risk map and savings map
- Households and leakage management
- Service requests and States & solutions
- Compare states & cities, Impact & scenario planner
- AI insights and equity report
- Message templates, experiment (RCT), outbox log and settings

**Sections:**
- **⚖️ Income Sensitivity:** Overview, Income AI, Four fair boxes, Affordability, Fair pilot & equity, Fair outbox, Policy lab, Help requests
- **🚀 Impact at Scale:** Pilot impact, Impact map, Ward pilot test, Forecast & drivers AI, State comparison, Water purification, Scale-up + RO reuse
- **🧩 Upgrade Lab:** Recommendation engine, Household check, Budget planner, Demand forecast, Supply stress, Leak AI (15-min), Checks & audits
- **🔔 Notification centre:** automatic updates, broadcast, staff test, message log, subscribers

**Overview (City water pulse)** | **AI insights**
:---:|:---:
![Overview](screenshots/13_dashboard_overview.png) | ![AI insights](screenshots/14_dashboard_ai_insights.png)

**Equity report** | **🧠 Income AI**
:---:|:---:
![Equity](screenshots/15_dashboard_equity.png) | ![Income AI](screenshots/16_income_ai.png)

**📦 Four fair boxes** | **🎛️ Policy lab**
:---:|:---:
![Boxes](screenshots/17_four_fair_boxes.png) | ![Policy lab](screenshots/18_policy_lab.png)

**📈 Pilot impact** | **🌏 State comparison**
:---:|:---:
![Pilot impact](screenshots/19_pilot_impact.png) | ![States](screenshots/20_state_comparison.png)

**💧 Water purification** | **🛠️ Recommendation engine**
:---:|:---:
![Purification](screenshots/21_water_purification.png) | ![Recommendations](screenshots/22_upgrade_recommendations.png)

**💰 Budget planner** | **🔮 Demand forecast**
:---:|:---:
![Budget](screenshots/23_budget_planner.png) | ![Forecast](screenshots/24_demand_forecast.png)

**💧 Leak AI (15-minute meters)** | **🔔 Notification centre**
:---:|:---:
![Leak AI](screenshots/25_leak_ai.png) | ![Notification centre](screenshots/26_notification_centre.png)

**ℹ️ How it works**

![How it works](screenshots/27_how_it_works.png)

> The screenshots were taken in a test setup. The map tiles could not load there and notifications were in test mode; both work normally in Colab.

---

## 🧠 AI models

| # | Model | Algorithm | Input → Output | How it is tested | Result (synthetic data) |
|---|---|---|---|---|---|
| 1 | **Leak AI (daily)** | LightGBM classifier (300 trees, balanced classes) | 13 daily flow features (night flow, zero slots, longest flow run, vs own median, vs last 7 days, …) → leak probability (alert if > 0.6) | 30% of homes held out | Precision 1.00, recall 0.70–1.00, AUC 1.00 by home type |
| 2 | **Rule alerts** | Rules | Constant night flow ≥ 3 L/h, bursts, spikes (1.3× usual), street-main leaks | Against recorded leak events | 97% of events caught |
| 3 | **Demand forecaster (per home)** | LightGBM regressor (400 trees) | Lags 1/7/14 days, 7- and 28-day averages, weekday, month, temperature, rain, festivals, supply hours, members, city, housing → tomorrow's litres | Train before Oct 2026, test on Oct 2026 | **MAPE 8.4%** vs 11.3% for "same day last week" |
| 4 | **Income estimator** | LightGBM classifier | 20 numeric + 13 category features (use, bills, connection size, housing, tax band, …) → low / middle / high | Unseen test homes | **96%** vs 87% for a simple rule |
| 5 | **Facility needs (×11)** | LightGBM classifiers | Same features → need for each of the 11 facilities | F1 and AUC on test homes | Per facility in the notebook |
| 6 | **Priority score** | LightGBM regressor | Same features → priority 0–100 | Spearman on test homes | ρ = 0.40 (honest: a hard target) |
| 7 | **Behaviour groups** | K-means (k = 6) on standardised features | Average use, variability, summer ratio, weekend ratio, trend, night flow, members → named group | Group sizes and profiles | 6 groups, e.g. "Constant-flow (leak suspects)" |
| 8 | **Best time to send** | LightGBM classifiers | Message type, channel, hour, language, city, housing, income → P(opened), P(opted out) | 20% hold-out | AUC 0.64 (open), 0.55 (opt-out) |
| 9 | **Nudge AI** | Thompson-sampling bandit (Gaussian), evaluated with inverse propensity scoring (IPS) | Segment (income × below/above need) → nudge type | Off-policy IPS, checked against the simulator's hidden true effects | **4.50%** saved vs 3.57% (one letter for all) vs 2.49% (random) |
| 10 | **Leak confidence** | Logistic regression | Night flow, days in a row, ratio, alert kind → P(real leak) | Retrains on plumber-confirmed outcomes | Starts after 20 confirmed alerts |
| 11 | **Income AI (Income Sensitivity)** | LightGBM classifier | Profile + use + bill features → income band | 365 unseen surveyed homes | **83.0%** vs 65.5% for a rule |
| 12 | **Impact forecast** | Saturation curve fitted with `scipy.curve_fit` | Months since start → saving % | Mean absolute error | MAE 0.26 points |
| 13 | **Drivers AI** | Random Forest regressor + GroupKFold + permutation importance | Supply, losses, quality, nudges, open rate … → saving % per locality-month | Localities never seen in training | **R² 0.69** (MAE 0.51 vs 1.01 for a plain average) |
| 14 | **Recommendation engine** | Rules + fair dense ranking | Need + eligibility + already installed → upgrades with reasons | 6 integrity checks | 2,809 recommendations for 1,845 homes, **6/6 checks pass** |
| 15 | **City demand forecast** | Seasonal naive vs HistGradientBoosting; best model per city | Calendar, lags 1/7/14/28, rolling 7/14, weather, supply event, city → city demand | Walk-forward (3 windows) + unseen last 30 days | WAPE 0.4% (city totals are very smooth) |
| 16 | **Leak AI (15-minute)** | Random Forest classifier (150 trees, depth 15) | Flow, rolling 1 h / 6 h means, max, std, active share, hour, night → leak | Split by home; threshold chosen on validation homes (F2) | **Precision 0.76, recall 0.67, F2 0.69** |

**Statistical tests:**
- Welch t-test (RCT, ward pilot, state × nudge)
- one-sample t-test
- Cohen's d
- Spearman correlation

---

## 🧮 Formulas

### Usage
```
Use per person (L/person/day)   lpcd = litres per day ÷ people at home
Peer median                     median lpcd of homes in the same city and housing type
Compared with peers (%)         vs_peers = (lpcd ÷ peer median − 1) × 100
Trend (%)                       trend = (average of last 7 days ÷ average of last 28 days − 1) × 100
Basic need                      135 L/person/day (CPHEEO urban norm)
```

### Four fair boxes (Income Sensitivity)
```
above need = lpcd > 135
Savings  = above need and not low-income   → ₹-framed savings nudges, comparison with similar homes
Help     = above need and low-income       → free leak check, low-flow kit, instalments (no blame)
Praise   = at/below need, not low-income   → recognition only (never shown the average)
Protect  = at/below need and low-income    → no "save water" messages; lifeline and supply support
```

### Bills and affordability
```
Slab bill (BWSSB 2025)   bill = fixed charge + Σ over slabs (kL used inside the slab × slab rate)
                         slabs: 0–8 kL ₹8.5 · 8–25 kL ₹14 · 25–50 kL ₹34 · above 50 kL ₹55 · fixed ₹50 (assumption)
Hospet                   ₹7 per kL + ₹60 fixed (assumption) · Tanker ₹120 per kL (assumption)
Price per 1,000 L        ₹/kL = bill ÷ kL
Bill burden (%)          burden = monthly bill ÷ monthly income × 100
Burdened home            burden > 3% (affordability line)
```

### Saving, energy and CO₂
```
Saving (%)       saving = (baseline − actual) ÷ baseline × 100      baseline = forecaster's expected use
Water saved      kL saved = baseline kL − actual kL
Energy saved     kWh = kL saved × kWh per kL       (Bengaluru 2.0, Hospet 0.6, others 1.0: assumptions)
CO₂ avoided      kg CO₂ = kWh × 0.716               (Indian grid factor, assumption)
Tanker loads     loads = litres saved ÷ 10,000
```

### Forecast and model scores
```
MAPE = mean( |prediction − actual| ÷ actual )
MAE  = mean( |prediction − actual| )
RMSE = √ mean( (prediction − actual)² )
WAPE = Σ |prediction − actual| ÷ Σ actual × 100
R²   = 1 − Σ(actual − prediction)² ÷ Σ(actual − mean)²
Precision = TP ÷ (TP + FP)      Recall = TP ÷ (TP + FN)
F1 = 2PR ÷ (P + R)              F2 = 5PR ÷ (4P + R)   (recall counts twice: missing a leak is worse)
```

### Impact over time (saturation curve)
```
S(t) = a × (1 − e^(−t / b))        a = long-run saving %, b = how fast it builds up (months)
```

### Nudge AI (Thompson sampling)
```
For each segment and nudge type keep a belief: mean μ and precision τ (starting from past results, τ = n ÷ σ², σ² = 100)
Choose:  draw θ ~ Normal(μ, 1/τ) for every allowed nudge, send the one with the highest θ
Learn:   τ' = τ + 1/σ²      μ' = (τ·μ + x/σ²) ÷ τ'        x = measured saving %
Allowed: homes below 135 L never get "use less" nudge types
Offline check (IPS):  V(policy) = mean( saving_i × 1[policy picks the logged nudge_i] ÷ p_log ),   p_log = 1/8
```

### Statistics
```
Welch t      t = (x̄₁ − x̄₂) ÷ √(s₁²/n₁ + s₂²/n₂)
Cohen's d    d = (x̄₁ − x̄₂) ÷ pooled standard deviation
```

### Upgrade Lab
```
Recommend facility f to home h   ⇔ needed(h,f) AND eligible(h,f) AND NOT installed(h,f)
                                   AND NOT (home below 135 L AND f is a saving device)
Fair rank      dense rank of priority score within (city, facility); ties share a rank
Priority band  High ≥ 70 · Medium ≥ 40 · Standard < 40
Home cost      cost × 50% for low-income homes (scheme support, assumption)
Water saved    members × lpcd × 365 ÷ 1000 × facility saving %        (kL per year)
Payback        home cost ÷ (kL saved per year × ₹14 per kL)
Stress day     forecast > city's 90th percentile (history before the test)  AND  supply cut (low pressure, shutdown, summer reduction)
```

### Notifications
```
Send now if:   valid channel AND sent today < 200 AND (sent to this person today < 8 OR urgent)
               AND (not quiet hours 22:00–07:00 IST OR urgent)        otherwise: queue or skip
Leak alert:    night flow (90th percentile) ≥ max(10 L/h, 95th percentile of all homes)
```

---

## 🔔 Free notifications (ntfy)

All channels are free: no Twilio, no paid service and no fixed API token.

1. **ntfy push notifications.** The family installs the free **ntfy** app (Android, iPhone or web) and presses **Create my private channel**. The app shows a random channel name and a **QR code**; they scan it in ntfy.
2. They choose what to get:
   - monthly usage
   - leak alerts
   - bill reminders
   - water tips
   - upgrade suggestions
   - high-demand days in their city
   - water-quality alerts
3. Messages arrive in their language, built from their own home's data.
4. **Consent** is required, and **Stop** deletes the channel and settings. No phone number is collected.
5. Staff use the **🔔 Notification centre** to preview and send updates by city or ward, broadcast a message (for example a supply cut), send a staff test, and see the message log.
6. **Limits:**
   - normal messages wait during quiet hours (10 pm – 7 am IST)
   - at most 8 messages per person a day and 200 in total (under ntfy's free limit)
   - urgent leak and water-quality alerts go at once

**Other free channels:**
- **Browser pop-ups** while the app is open.
- **Optional SMS** from your own Android phone through the free SMS Gateway app.
- **Registered users** (mobile + OTP) also get OTPs, leak alerts and nudges on their own ntfy channel.

---

## 🛡️ Fairness and safety rules

- **Never ask homes below 135 L per person per day to use less.** The guardrail blocks every "use less" message for them and logs why. Result: **0** such messages.
- **Praise and Protect homes never see averages** or comparisons with neighbours. This prevents the "boomerang effect", where low users start using more.
- **Help homes are offered help, not blame.**
- **Respect people's choices:**
  - at most 4 nudges per home per month
  - quiet hours (10 pm – 7 am)
  - "I don't want these" mutes a message type
  - opt-out stops nudges
- **DPDP consent:** no consent means no messages. Data can be downloaded and deleted.
- **Upgrades:** they never repeat something already installed, and always say *why*. Homes below need only get support items (leak repair, storage, shared tap, rainwater, greywater).
- **Privacy:** reports and tables show no names or phone numbers, and dataset phone numbers are never contacted.

---

## 📊 Key results (on synthetic data)

**Main pipeline**

| Area | Result |
|---|---|
| Leak detection | 35 rule alerts in 28 homes, 97% of events caught; 56 alerts with AI |
| Demand forecast | MAPE 8.4% vs 11.3% (naive) |
| Income estimation | 96% vs 87% (rule) |
| Nudge AI | 4.50% estimated saving vs 3.57% (same letter for all) vs 2.49% (random) |
| Tomorrow's outbox | 1,988 messages to 1,528 homes, 1 blocked, **0** "use less" to protected homes |
| Pilot (RCT, 10 simulated nights) | **2.71%** saved vs control, about 443,000 L saved |

**⚖️ Income Sensitivity**

| Area | Result |
|---|---|
| Income AI | 83% vs 66% (rule) |
| Four fair boxes | 1,734 Savings · 382 Help · 377 Praise · 507 Protect |
| Bill burden | 313 homes pay over 3% of income on water |
| Guardrail | 0 breaks; equity verdict 🟢 Fair |

**🚀 Impact at Scale**

| Area | Result |
|---|---|
| Pilot impact | **21,581 kL** saved, **₹4.35 lakh** on bills, **26.9 t CO₂**, 299 leaks fixed |
| Ward pilot | 9.6% below expected (p ≈ 1e-22) |
| Drivers AI | R² 0.69 on unseen localities |
| State comparison | 15 of 15 state × nudge results beat the control (p < 0.05) |
| Water purification | 40% of records need treatment; home RO units waste about 853 ML a year |
| Scale-up | 30% of homes for 5 years → 18,657 ML saved in Bengaluru + Hospet |

**🧩 Complementary Approach**

| Area | Result |
|---|---|
| Upgrade recommendations | 2,809 for 1,845 homes; 6/6 integrity checks pass |
| Guardrail on upgrades | Saving devices held back from homes below 135 L |
| 15-minute leak AI | Precision 0.76, recall 0.67, F2 0.69 on unseen homes |

---

## ⚠️ Limitations

- **Synthetic data:** all data is synthetic, so the results show that the **method works**, not real-world proof.
- **Some models score too well:**
  - The daily leak AI scores almost perfectly; real meter data will be noisier.
  - The city forecast error looks very low because city totals change little from day to day. Per-home forecasting (8.4% MAPE) is the harder, more honest test.
- **Assumed numbers:**
  - energy per kL and the CO₂ factor
  - tariff fixed charges and the tanker price
  - upgrade costs and savings, and scheme support

  Each is labelled in the notebook and the app.
- **The pilot is simulated.** The AI never sees the simulator's hidden "true" effects; they are used only to check the AI afterwards.
- **Internet needed:** the maps need internet for map tiles, and real notifications need internet access to ntfy.sh.

---

## 🛠️ Built with

- **App and charts:** Python, pandas, NumPy, Gradio, Plotly
- **AI and statistics:** LightGBM, scikit-learn (K-means, Random Forest, HistGradientBoosting, logistic regression), SciPy
- **Storage:** SQLite
- **Notifications:** ntfy (free push), qrcode
- **Runs on:** Google Colab

---

*NudgeFlow AI · Every drop counts.*
