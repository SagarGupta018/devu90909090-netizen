<div align="center">

<img src="assets/hero.svg" width="100%" alt="Sagar Gupta - AI and Data Analytics Learner">

<a href="https://devu90909090-netizen.github.io/"><img src="assets/btn-portfolio.svg" width="240" alt="Live Portfolio"></a>
<a href="https://github.com/devu90909090-netizen/devu90909090-netizen/blob/main/streetlight_app/app.py"><img src="assets/btn-code.svg" width="240" alt="Streetlight code"></a>
<a href="#-run-locally"><img src="assets/btn-run.svg" width="240" alt="Run locally"></a>

</div>

## 👨‍💻 About Me

```yaml
name     : Sagar Gupta
role     : AI & Data Analytics Learner
college  : NSTI Kanpur (AIPA)
location : Kanpur, India
tools    : [Python, Pandas, Plotly, Streamlit, HTML, CSS, JavaScript]
```

🌐 **Portfolio:** https://devu90909090-netizen.github.io/

<img src="assets/stack.svg" width="100%" alt="Python, Pandas, Plotly, Streamlit, HTML, CSS, JavaScript">

## 💡 Project 1: Streetlight Outage Analysis System

Streamlit app jo streetlight outage records analyze karke batata hai ki **pehle kaunsi light theek karni hai**.

<!-- LIVE DEMO: deploy ke baad APP-LINK badlo aur ye comment markers hata do
### 🚀 [Live App kholo](APP-LINK)
-->

<img src="assets/city.svg" width="100%" alt="Animated 3D night view of 8 streetlights">

<img src="assets/stats.svg" width="100%" alt="8 lights, 36 outages, 4 high risk">

<sub>Numbers project ke default data se hain.</sub>

## 🎯 Problem → Solution

**Problem:** Kai streetlights mein baar-baar outage ho, to kise pehle theek karein?

**Solution:** Age aur outage history se har light ka risk aur repair priority nikalna, aur use ek dashboard par dikhana.

| Rule | Result |
|---|---|
| Age ≥ 8 **aur** outages ≥ 5 | 🔴 High Risk |
| Outages ≥ 7 | 🚨 Urgent Repair |
| Outages 4–6 | 🟠 Medium Priority |
| Outages < 4 | 🟢 Normal |

`Risk Score = min(age/15, 1) × 45 + min(outages/10, 1) × 55`

<details>
<summary><b>📊 Poora analysis: 8 streetlights, risk score ke order mein</b></summary>
<br>

| ID | Area | Age | Outages | Score | Risk | Priority |
|---|---|---|---|---|---|---|
| 5 | Govind Nagar | 12 | 8 | 80.0 | High Risk | Urgent Repair |
| 3 | Swaroop Nagar | 10 | 7 | 68.5 | High Risk | Urgent Repair |
| 7 | Kakadeo | 9 | 6 | 60.0 | High Risk | Medium Priority |
| 1 | Civil Lines | 8 | 5 | 51.5 | High Risk | Medium Priority |
| 4 | Kalyanpur | 6 | 4 | 40.0 | Low Risk | Medium Priority |
| 8 | Kalyanpur | 5 | 3 | 31.5 | Low Risk | Normal |
| 2 | Kakadeo | 4 | 2 | 23.0 | Low Risk | Normal |
| 6 | Civil Lines | 3 | 1 | 14.5 | Low Risk | Normal |

</details>

**Key findings**
- 4 of 8 lights High Risk hain.
- Sabse zyada outages: **Govind Nagar & Kakadeo** (8 each).
- Light #5 (Govind Nagar) ka score sabse zyada hai.

## 🗂️ Project Structure

```text
streetlight_app/
├── app.py                 # Streamlit UI, 10 pages
├── data_engine.py         # risk, priority, analysis, file handling
├── styles.py              # Night City theme
├── streetlight_data.json  # data storage
├── requirements.txt
├── RUN_APP.bat            # Windows: double-click to run
└── RUN_APP.sh
```

📘 [Project README](https://github.com/devu90909090-netizen/devu90909090-netizen/blob/main/streetlight_app/README.md) · 📦 [requirements.txt](https://github.com/devu90909090-netizen/devu90909090-netizen/blob/main/streetlight_app/requirements.txt)

## 🧭 App ke 10 Pages (click to open)

<details>
<summary><b>🏠 Control Room</b></summary>
<br>

KPIs, animated night view, charts. 👉 [`app.py` line 65](https://github.com/devu90909090-netizen/devu90909090-netizen/blob/main/streetlight_app/app.py#L65)
</details>

<details>
<summary><b>🗺️ City Map</b></summary>
<br>

Kanpur map par outage dots. 👉 [`app.py` line 109](https://github.com/devu90909090-netizen/devu90909090-netizen/blob/main/streetlight_app/app.py#L109)
</details>

<details>
<summary><b>📋 Records</b></summary>
<br>

Filter aur CSV export. 👉 [`app.py` line 125](https://github.com/devu90909090-netizen/devu90909090-netizen/blob/main/streetlight_app/app.py#L125)
</details>

<details>
<summary><b>🧠 Risk Predictor</b></summary>
<br>

Sliders, gauge, rule-based risk. 👉 [`app.py` line 155](https://github.com/devu90909090-netizen/devu90909090-netizen/blob/main/streetlight_app/app.py#L155)
</details>

<details>
<summary><b>📊 Area Analysis</b></summary>
<br>

Sabse zyada outage wala area. 👉 [`app.py` line 194](https://github.com/devu90909090-netizen/devu90909090-netizen/blob/main/streetlight_app/app.py#L194)
</details>

<details>
<summary><b>🛠️ Maintenance</b></summary>
<br>

Priority board. 👉 [`app.py` line 223](https://github.com/devu90909090-netizen/devu90909090-netizen/blob/main/streetlight_app/app.py#L223)
</details>

<details>
<summary><b>🔍 Search Light</b></summary>
<br>

ID se search. 👉 [`app.py` line 237](https://github.com/devu90909090-netizen/devu90909090-netizen/blob/main/streetlight_app/app.py#L237)
</details>

<details>
<summary><b>✏️ Manage Data</b></summary>
<br>

Add, update, delete, reset. 👉 [`app.py` line 259](https://github.com/devu90909090-netizen/devu90909090-netizen/blob/main/streetlight_app/app.py#L259)
</details>

<details>
<summary><b>📄 Reports</b></summary>
<br>

TXT / CSV / JSON download. 👉 [`app.py` line 318](https://github.com/devu90909090-netizen/devu90909090-netizen/blob/main/streetlight_app/app.py#L318)
</details>

<details>
<summary><b>ℹ️ About Project</b></summary>
<br>

Team aur conclusion. 👉 [`app.py` line 335](https://github.com/devu90909090-netizen/devu90909090-netizen/blob/main/streetlight_app/app.py#L335)
</details>

## ⚙️ Core Functions

| Function | Kaam | Code |
|---|---|---|
| `check_streetlight()` | Age ≥ 8 aur outages ≥ 5 → High Risk | [`data_engine.py` line 89](https://github.com/devu90909090-netizen/devu90909090-netizen/blob/main/streetlight_app/data_engine.py#L89) |
| `maintenance_priority()` | ≥7 Urgent, ≥4 Medium, baaki Normal | [`data_engine.py` line 100](https://github.com/devu90909090-netizen/devu90909090-netizen/blob/main/streetlight_app/data_engine.py#L100) |
| `risk_score()` | 0–100 score: outages 55% + age 45% | [`data_engine.py` line 108](https://github.com/devu90909090-netizen/devu90909090-netizen/blob/main/streetlight_app/data_engine.py#L108) |
| `area_summary()` | Area-wise totals aur averages | [`data_engine.py` line 157](https://github.com/devu90909090-netizen/devu90909090-netizen/blob/main/streetlight_app/data_engine.py#L157) |
| `load_lights()` | JSON se data load, kharab file ka backup | [`data_engine.py` line 67](https://github.com/devu90909090-netizen/devu90909090-netizen/blob/main/streetlight_app/data_engine.py#L67) |
| `save_lights()` | Data JSON me save | [`data_engine.py` line 83](https://github.com/devu90909090-netizen/devu90909090-netizen/blob/main/streetlight_app/data_engine.py#L83) |
| `final_report_text()` | Final project report banata hai | [`data_engine.py` line 193](https://github.com/devu90909090-netizen/devu90909090-netizen/blob/main/streetlight_app/data_engine.py#L193) |

## 🔄 Flow

```mermaid
flowchart LR
  A[(JSON data)] --> B[data_engine.py] --> C[Risk + Priority] --> D[Streamlit Dashboard] --> E[Reports]
  D -- add / update / delete --> A
```

## ▶ Run Locally

```bash
git clone https://github.com/devu90909090-netizen/devu90909090-netizen.git
cd devu90909090-netizen/streetlight_app
pip install -r requirements.txt
streamlit run app.py
```

## 👥 Project Team

Sagar Gupta · Ayush Kushwaha · Eklavya Tiwari · Suryansh Tiwari — **NSTI Kanpur, Project Module 02**

## 🌐 Project 2: Personal Portfolio

<a href="https://devu90909090-netizen.github.io/"><img src="assets/portfolio.svg" width="100%" alt="Sagar Gupta portfolio website"></a>

Meri personal portfolio website, **HTML, CSS aur JavaScript** se bani aur GitHub Pages par hosted.

🔗 **[Live Website](https://devu90909090-netizen.github.io/)** · 📘 [Portfolio README](https://github.com/devu90909090-netizen/devu90909090-netizen/blob/main/portfolio/README.md)

## 📚 Is Project se kya seekha

- Python programming aur functions
- Data analysis aur data management
- JSON / TXT file handling

## 🛣️ Next Ideas

- [ ] Streamlit app ko online deploy karna
- [ ] Real outage data par testing
- [ ] Rule-based risk ko ML model se compare karna
- [ ] Permanent database jodna

## 🤝 Connect

[![GitHub](https://img.shields.io/badge/GitHub-Follow-181717?logo=github&style=for-the-badge)](https://github.com/devu90909090-netizen)
[![Portfolio](https://img.shields.io/badge/Portfolio-Visit-0a84a8?style=for-the-badge)](https://devu90909090-netizen.github.io/)

<div align="center"><sub>⭐ Project pasand aaye to repo ko star karein</sub></div>
