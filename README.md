<div align="center">

# ☀️ NomadGrid

### Off-Grid Solar Microgrid Simulator for Kyrgyzstan

An engineering and financial calculator for solar microgrids: panels, batteries, cost, payback, break-even tariff and CO₂ savings, using Kyrgyzstan data and clearly stated assumptions. Runs in the browser, with no server or sign-up. The interface is in Russian.

🏆 **2nd Place, DiscoverX 2026 Science Fair**

[▶ Open the Simulator](nomadgrid_main.html) · [The Problem It Solves](nomadgrid_problem.html) · [Landing Page](index.html)

</div>

---

## About

Kyrgyzstan is formally 100% electrified, but supply is unreliable in many places. UNDP (2024) figures cited in the project report that **83% of households** face shortages or outages in winter. Diesel, at about 20 som/kWh in mountain areas, costs roughly **12×** the grid tariff.

**NomadGrid** asks: *what would an off-grid solar microgrid cost for a village in a given region, and can it compete with diesel?*

### Example result

For 25 homes in Naryn with default settings:

| Metric | Value |
|---|---|
| Solar panels (400 W) | 447 |
| Battery capacity (LiFePO4) | 690 kWh |
| System cost | ~34.9 million som |
| Tariff needed to break even | ~39 som/kWh |
| Diesel cost | ~20 som/kWh |
| Payback vs. diesel | more than 25 years |

**Under current assumptions, this system does not pay off.** The simulator is there to show which conditions would have to change.

## What's Inside

The project consists of three linked HTML pages:

| Page | Purpose |
|---|---|
| [`index.html`](index.html) | Landing page: the problem, key figures, overview of simulator features |
| [`nomadgrid_problem.html`](nomadgrid_problem.html) | The problem: a village case study, UNDP statistics, regions by severity |
| [`nomadgrid_main.html`](nomadgrid_main.html) | The simulator itself — interactive map, system parameters, 8 tabs of analytics |

## Simulator Features

- **☀️ Regional map:** Naryn, Issyk-Kul, Chuy, Talas, Jalal-Abad, Osh and Batken.
- **⚙️ Adjustable inputs:** 5–200 houses, 80–600 kWh per house per month, three panel price levels, panel count (40–150% of the calculated number), high-altitude tariff without the 700 kWh limit, battery life and cost of capital.
- **💱 Exchange rate and costs:** shift the som/dollar rate, set a yearly drift, edit how strongly each cost responds, and compare scenarios. The responses are assumptions, not observed data.
- **🤝 Who pays:** an operator (cooperative, local government or investor) buys the system, and residents pay a tariff that has to beat their diesel spending.
- **📊 Generation vs. demand:** monthly balance with seasonal demand (January is about 2.3× July).
- **⚡ Comparison:** microgrid vs. national grid vs. diesel.
- **🏠 Outage simulation:** how many houses a January day can supply with batteries at 30%.
- **🧠 10-year forecast:** 3% yearly demand growth and 0.5% panel degradation, plus rule-based text recommendations.
- **🎲 Monte Carlo (1,000 runs):** break-even tariff under uncertainty in GHI (normal, σ 7.5%), panel price (±20%), consumption (±10%) and diesel price (±25%). Shows the median, 80% interval and share of runs cheaper than diesel.
- **📐 Sensitivity analysis:** effect of ±30% changes in GHI, panel price, battery price, consumption and house count on the break-even tariff.
- **🌡️ Thermal effect:** temperature coefficient γ = −0.35%/°C. Using Naryn's January figure of −22°C, output is about 10% above the 25°C rating, allowing for cell heating.
- **📄 PDF report** and a **som / USD** toggle.

## Calculation Methodology

```
Panel output (month) = GHI × 0.80 efficiency × 0.4 kW × days × thermal factor
Demand (month)       = houses × kWh_per_house × (days / 30) × seasonal factor
Thermal factor       = 1 − 0.0035 × (air temp + 18.75 − 25)
Panels required      = ceil(January demand / January output per panel × 1.10)
Battery capacity     = January daily demand × 2 days × 1.15
System cost          = panels + batteries + inverter (15% of panel cost)
                       + installation (30% of equipment)
Break-even tariff    = discounted 25-year costs / discounted 25-year demand
```

Yearly costs include maintenance (1% of system cost) and battery replacement (every 12 years by default). Payback is calculated against both diesel and the grid, and shown as "25+" if the system never recovers its cost. The cost of buying diesel generators is not counted in payback.

## Limitations

This is an educational model. It has not been validated against operating microgrids. Component prices, the diesel price, the exchange-rate responses and the outage scenario are assumptions or simplifications.

## Data Sources

| Source | What it provides |
|---|---|
| **NASA POWER · IRENA** | Monthly solar irradiance (GHI), kWh/m²/day, for each region |
| **Ministry of Energy of Kyrgyzstan** (from May 2026) | Electricity tariffs: 1.64 som/kWh up to 700 kWh a month, 2.94 above |
| **National Statistics Committee of KR** (2024) | Average rural household consumption — 232 kWh/month |
| **volta.kg, bobbystore.kg** | Retail prices for 400 W solar panels |
| **220.kg** | Retail prices for LiFePO4 batteries |
| **UNDP** (2024) | Statistics on energy poverty and power outages |
| **National Bank of the KR** (December 2026) | Exchange rate: 87.45 som per US dollar |

## Tech Stack

The project is deliberately built with **no build step and no backend** — three static HTML files that can be opened directly in a browser or hosted on GitHub Pages.

- Plain **HTML / CSS / JavaScript** (no frameworks)
- [Chart.js](https://www.chartjs.org/) — generation/demand, Monte Carlo, sensitivity, and thermal-loss charts
- [jsPDF](https://github.com/parallax/jsPDF) + [html2canvas](https://github.com/niklasvh/html2canvas) — PDF report generation
- Google Fonts: Unbounded, Space Mono, IBM Plex Sans

## 🌐 Live Demo

The project is live and hosted on GitHub Pages:

👉 **[Launch Live Demo](https://sweriussz.github.io/nomadgrid)**

> No installation or local setup required — run it directly in your browser.

## Repository Structure

```
nomadgrid/
├── index.html               # Project landing page
├── nomadgrid_problem.html   # The problem statement page
├── nomadgrid_main.html      # The microgrid simulator
└── README.md
```

## About the Project

NomadGrid was developed for the **DiscoverX 2026 Science Fair**, where it won **2nd place**. It tests whether solar microgrids can help with unreliable power in Kyrgyzstan's mountain regions, and shows the assumptions behind the answer.

---

<div align="center">
<sub>🇰🇬 Made for Kyrgyzstan · 2026</sub>
</div>
<div align="center">

# ☀️ NomadGrid

### Off-Grid Solar Microgrid Simulator for Kyrgyzstan

An engineering and financial calculator for solar microgrids: panels, batteries, cost, payback, break-even tariff and CO₂ savings, using Kyrgyzstan data and clearly stated assumptions. Runs in the browser, with no server or sign-up. The interface is in Russian.

🏆 **2nd Place, DiscoverX 2026 Science Fair**

[▶ Open the Simulator](nomadgrid_main.html) · [The Problem It Solves](nomadgrid_problem.html) · [Landing Page](index.html)

</div>

---

## About

Kyrgyzstan is formally 100% electrified, but supply is unreliable in many places. UNDP (2024) figures cited in the project report that **83% of households** face shortages or outages in winter. Diesel, at about 20 som/kWh in mountain areas, costs roughly **12×** the grid tariff.

**NomadGrid** asks: *what would an off-grid solar microgrid cost for a village in a given region, and can it compete with diesel?*

### Example result

For 25 homes in Naryn with default settings:

| Metric | Value |
|---|---|
| Solar panels (400 W) | 447 |
| Battery capacity (LiFePO4) | 690 kWh |
| System cost | ~34.9 million som |
| Tariff needed to break even | ~39 som/kWh |
| Diesel cost | ~20 som/kWh |
| Payback vs. diesel | more than 25 years |

**Under current assumptions, this system does not pay off.** The simulator is there to show which conditions would have to change.

## What's Inside

The project consists of three linked HTML pages:

| Page | Purpose |
|---|---|
| [`index.html`](index.html) | Landing page: the problem, key figures, overview of simulator features |
| [`nomadgrid_problem.html`](nomadgrid_problem.html) | The problem: a village case study, UNDP statistics, regions by severity |
| [`nomadgrid_main.html`](nomadgrid_main.html) | The simulator itself — interactive map, system parameters, 8 tabs of analytics |

## Simulator Features

- **☀️ Regional map:** Naryn, Issyk-Kul, Chuy, Talas, Jalal-Abad, Osh and Batken.
- **⚙️ Adjustable inputs:** 5–200 houses, 80–600 kWh per house per month, three panel price levels, panel count (40–150% of the calculated number), high-altitude tariff without the 700 kWh limit, battery life and cost of capital.
- **💱 Exchange rate and costs:** shift the som/dollar rate, set a yearly drift, edit how strongly each cost responds, and compare scenarios. The responses are assumptions, not observed data.
- **🤝 Who pays:** an operator (cooperative, local government or investor) buys the system, and residents pay a tariff that has to beat their diesel spending.
- **📊 Generation vs. demand:** monthly balance with seasonal demand (January is about 2.3× July).
- **⚡ Comparison:** microgrid vs. national grid vs. diesel.
- **🏠 Outage simulation:** how many houses a January day can supply with batteries at 30%.
- **🧠 10-year forecast:** 3% yearly demand growth and 0.5% panel degradation, plus rule-based text recommendations.
- **🎲 Monte Carlo (1,000 runs):** break-even tariff under uncertainty in GHI (normal, σ 7.5%), panel price (±20%), consumption (±10%) and diesel price (±25%). Shows the median, 80% interval and share of runs cheaper than diesel.
- **📐 Sensitivity analysis:** effect of ±30% changes in GHI, panel price, battery price, consumption and house count on the break-even tariff.
- **🌡️ Thermal effect:** temperature coefficient γ = −0.35%/°C. Using Naryn's January figure of −22°C, output is about 10% above the 25°C rating, allowing for cell heating.
- **📄 PDF report** and a **som / USD** toggle.

## Calculation Methodology

```
Panel output (month) = GHI × 0.80 efficiency × 0.4 kW × days × thermal factor
Demand (month)       = houses × kWh_per_house × (days / 30) × seasonal factor
Thermal factor       = 1 − 0.0035 × (air temp + 18.75 − 25)
Panels required      = ceil(January demand / January output per panel × 1.10)
Battery capacity     = January daily demand × 2 days × 1.15
System cost          = panels + batteries + inverter (15% of panel cost)
                       + installation (30% of equipment)
Break-even tariff    = discounted 25-year costs / discounted 25-year demand
```

Yearly costs include maintenance (1% of system cost) and battery replacement (every 12 years by default). Payback is calculated against both diesel and the grid, and shown as "25+" if the system never recovers its cost. The cost of buying diesel generators is not counted in payback.

## Limitations

This is an educational model. It has not been validated against operating microgrids. Component prices, the diesel price, the exchange-rate responses and the outage scenario are assumptions or simplifications.

## Data Sources

| Source | What it provides |
|---|---|
| **NASA POWER · IRENA** | Monthly solar irradiance (GHI), kWh/m²/day, for each region |
| **Ministry of Energy of Kyrgyzstan** (from May 2026) | Electricity tariffs: 1.64 som/kWh up to 700 kWh a month, 2.94 above |
| **National Statistics Committee of KR** (2024) | Average rural household consumption — 232 kWh/month |
| **volta.kg, bobbystore.kg** | Retail prices for 400 W solar panels |
| **220.kg** | Retail prices for LiFePO4 batteries |
| **UNDP** (2024) | Statistics on energy poverty and power outages |
| **National Bank of the KR** (December 2026) | Exchange rate: 87.45 som per US dollar |

## Tech Stack

The project is deliberately built with **no build step and no backend** — three static HTML files that can be opened directly in a browser or hosted on GitHub Pages.

- Plain **HTML / CSS / JavaScript** (no frameworks)
- [Chart.js](https://www.chartjs.org/) — generation/demand, Monte Carlo, sensitivity, and thermal-loss charts
- [jsPDF](https://github.com/parallax/jsPDF) + [html2canvas](https://github.com/niklasvh/html2canvas) — PDF report generation
- Google Fonts: Unbounded, Space Mono, IBM Plex Sans

## 🌐 Live Demo

The project is live and hosted on GitHub Pages:

👉 **[Launch Live Demo](https://sweriussz.github.io/nomadgrid)**

> No installation or local setup required — run it directly in your browser.

## Repository Structure

```
nomadgrid/
├── index.html               # Project landing page
├── nomadgrid_problem.html   # The problem statement page
├── nomadgrid_main.html      # The microgrid simulator
└── README.md
```

## About the Project

NomadGrid was developed for the **DiscoverX 2026 Science Fair**, where it won **2nd place**. It tests whether solar microgrids can help with unreliable power in Kyrgyzstan's mountain regions, and shows the assumptions behind the answer.

---

<div align="center">
<sub>🇰🇬 Made for Kyrgyzstan · 2026</sub>
</div>
