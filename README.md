NudgeFlow AI
Water conservation through behavioural nudges: fair, multilingual and free to run

Author: Devesh Roy

NudgeFlow AI is a water-utility platform in one Google Colab notebook. It studies how homes use water and sends each home the right nudge (a message, tip, challenge or upgrade suggestion) in the home's own language. It also gives the utility a dashboard with AI forecasts, leak detection, fairness checks and impact reports.

There are two websites in one app:

📱 Citizen app in English, हिंदी, Hinglish and ಕನ್ನಡ
🏛️ Utility dashboard (demo staff PIN: 1234)
Both have dark/light mode and an optional water animation.

📁 Files
File	What it is
NudgeFlow_AI_Platform_ULTIMATE.ipynb	The full project: data pipeline, all AI models and the Gradio app
bengaluru_hospet_household_water_3000.csv	3,000 Bengaluru and Hospet households (use, income, members, bills)
Bengaluru_Hospet_Water_Conservation_Dataset.xlsx	200 water records: source, cleanliness, purification method
Water_Conservation_Nudge_Dataset_200_Records.xlsx	Official reference figures, 200 households, state summary and ward pilot
Water_Supply_and_Impact_Dataset.xlsx	Monthly area supply, nudge impact by month, city summary, assumptions, data dictionary

While it runs, the notebook writes three helper modules (nf_income.py, nf_impact.py, nf_upgrade.py) using %%writefile. You do not need to upload them.

▶️ How to run
Open the notebook in Google Colab.
Click Runtime → Run all.
When Part 1 asks, upload the 4 data files above.
Wait about 2–4 minutes. The last cell prints a public link to the app.
In the app:
Citizen app: pick a demo home under "👀 Open a demo home".
Utility dashboard: enter PIN 1234.

Optional settings (environment variables):

NF_NO_LAUNCH=1 runs the analysis without starting the app.
NF_WARMUP_DAYS sets how many pilot nights are simulated before launch.

If any keys are needed later, put them in Colab Secrets or environment variables, never in the code.

🗂️ About the data

All data is synthetic. We could not get enough real household data, so the datasets were generated to be realistic, using public figures as a guide (calibrated). They are not copied from any website.

Reference sources used for calibration: Kaggle water and household datasets, government reports and utility tariff pages. They are references, not where the data came from.
Names are realistic but invented.
Phone numbers are placeholders and are never contacted.
Tariffs: BWSSB 2025 slabs, ₹50 fixed charge; Hospet ₹7/kL, ₹60 fixed charge; tanker ₹120/kL. The fixed charges and the tanker price are assumptions.
Affordability line: a bill above 3% of income counts as a heavy burden.
Upgrade costs and savings are stated assumptions, and the app labels them as estimates.
🧭 What is inside the notebook
Part	Content
0–1b	Install, settings, load your datasets and convert them to the NudgeFlow format
2–4	House profiles, rule alerts, leak AI (smart meters)
5	Demand forecasting AI (per home)
6	Income estimation, facility needs, priority ranking
7–9	Grouping homes, best time to send, which nudge works for whom
10–11	Message library with safety checks, tomorrow's outbox with the fairness guardrail
12–14	Facility impact, equity report, impact calculator
15–18	Save results, database, backend (11 modules), free notifications, nightly pipeline and pilot
19–20e	Citizen app, utility dashboard and v15 advanced features
20f–20h	Income Sensitivity and Impact at Scale modules
20i–20j	Upgrade Lab: recommendation engine and predictive intelligence
21	The app
<img width="1920" height="1200" alt="Screenshot 2026-12-20 161310" src="https://github.com/user-attachments/assets/cd742b14-d3d9-496a-9c3a-f13529a2aed5" />
<img width="1920" height="1200" alt="Screenshot 2026-12-20 161402" src="https://github.com/user-attachments/assets/64aa58b3-37d7-4bb4-95da-ececab388f6c" />
<img width="1920" height="1200" alt="Screenshot 2026-12-20 161423" src="https://github.com/user-attachments/assets/c3bb7248-5bee-4a59-8f67-48adf07e6e93" />


✨ Features
📱 Citizen app (4 languages)
Daily life: Home, My usage, Bills, Leakage check, Service requests (with map), Alerts, Goals, Leaderboard, Tips, World comparison.
Engagement: Calculator / what-if, challenges, badges and water passport, Compare & learn quiz.
Fair plan and support: ⚖️ My fair plan, 🧾 Fair bill & what-if (slab-by-slab breakdown), 🤝 Help & schemes (apply in one tap).
Impact and safety: 🏘️ Locality impact, 💧 Safe water (which purifier suits you), 🚰 State impact.
🛠️ My upgrades: upgrades recommended for your home, each with a reason, cost, water saved and payback time, plus your city's 14-day demand outlook.
🏛️ Utility dashboard
Core pages: Overview, live risk map, savings map, households, leakage management, service requests, message templates, outbox log, experiment (RCT), equity report, AI insights, settings.
📊 Compare states & cities and 🚀 Impact & scenario planner.
⚖️ Income Sensitivity: income AI, four fair boxes, affordability map, fair pilot and equity verdict, fair outbox, 🎛️ policy lab for tariffs, help requests.
🚀 Impact at Scale: pilot impact (water, ₹, energy, CO₂), impact map, ward pilot test, forecast and drivers AI, 5-state comparison, water purification, scale-up with RO-waste reuse.
🧩 Upgrade Lab:
recommendation engine
household check
💰 budget planner
🔮 demand forecast
⚠️ supply stress
💧 leak AI (15-minute meters)
✅ checks and audits
🔔 Free notifications
Push: ntfy push notifications and browser pop-ups.
SMS: optional, sent from the user's own phone.
Cost: no paid service, no fixed API token and no Twilio.
🧠 AI and analysis methods (in simple words)
Module	Method	How it is checked
Leak AI (smart meters)	Night-flow rules + machine learning	Tested on homes it never saw
Demand forecast (per home)	LightGBM vs "same day last week"	MAPE on October 2026
Income estimation	LightGBM vs a simple rule	Accuracy on unseen test homes
Nudge AI	Learns which nudge type works for which group	Pilot vs control
Fair pilot	Simulated RCT: one-size-fits-all vs income-sensitive	Welch t-test, Cohen's d
Impact forecast	Saturation curve a·(1 − e^(−t/b))	Fit on monthly impact
Drivers AI	Random Forest + GroupKFold + permutation importance	R² on held-out groups
Recommendation engine	Need + eligibility + already-installed check, fair dense rank by city	6 integrity checks
City demand forecast	Seasonal naive vs gradient boosting, best model per city	Walk-forward validation, then an unseen 30-day test
Supply stress	Forecast above the city's 90th percentile and a supply cut	Thresholds use only data from before the test
Leak AI (15-minute)	Random Forest on rolling flow features	Split by home; alert threshold chosen on validation homes using F2
📊 Key results (on synthetic data)

Income and fairness

Income AI: 96% accuracy vs 87% for a simple rule (main pipeline). In the Income Sensitivity module: 83% vs 66%.
Fair pilot: the income-sensitive approach saved 3.1% vs 2.0% for one-size-fits-all.
Below-need homes asked to cut: 0 vs 295. Fairness verdict: 🟢 Fair.

Impact at Scale

21,581 kL saved, ₹4.35 lakh, 26.9 t CO₂, 299 leaks fixed.
Ward pilot: 9.6% below expected (p ≈ 1e-22).
State comparison: 15 of 15 state × nudge results are statistically significant.
Water purification: 40% of water records need treatment; RO waste is about 853 ML per year.

Upgrade Lab

Recommendations: 2,809 for 1,845 homes; all 6 integrity checks pass.
Guardrail: 4,140 saving-device suggestions were blocked for below-need homes.
15-minute leak AI (unseen homes): precision 0.76, recall 0.67, F2 0.69.
City demand forecast: WAPE under 2% for every city, because city totals are very smooth.
🛡️ Fairness and safety rules
Homes using less than 135 L per person per day are never asked to use less. They only get support items: leak repair, storage, shared tap, rainwater, greywater.
"Praise" and "Protect" homes never see averages or comparisons with their neighbours.
Every message passes a safety check before sending; blocked messages are logged with the reason.
DPDP consent is respected: homes that opt out get no nudges.
Recommendations never repeat something already installed and always explain why.
⚠️ Limitations
Synthetic data: all data is synthetic, so the results show how the method works, not real-world proof.
Assumed numbers: upgrade costs, savings, scheme support and some tariff parts are assumptions.
City forecast error: it looks very low because city totals change little from day to day. Per-home forecasting (Part 5) is much harder (about 8% MAPE).
15-minute leak data: only 60 meters and 29 recorded leaks, so its results can change with more data.
Maps: they need internet access to load map tiles.
