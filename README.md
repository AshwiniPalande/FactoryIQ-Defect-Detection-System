# FactoryIQ — Real-Time Defect Detection Dashboard

A browser-based industrial quality monitoring dashboard for real-time defect detection, sensor analysis, and ML-powered prediction on automotive production lines.

---

## Overview

FactoryIQ provides a unified interface for monitoring manufacturing quality across production lines. It integrates live sensor telemetry, machine learning inference, component stress analysis, and inspection logging into a single, self-contained dashboard — no backend or build step required.

Designed for **PUNE-PLANT-01 · LINE-A3**, the system continuously evaluates sensor readings against trained model thresholds to flag defects, track trends, and surface actionable alerts for production engineers.

---

## Features

- **Live Production Dashboard** — Real-time stats for units inspected, defect count, defect rate, and model accuracy, updated continuously during the active shift.
- **ML Prediction Engine** — Logistic sigmoid classifier (Keras v2.3) trained on 8 sensor features. Supports single-unit and batch prediction (10 units) with per-feature confidence breakdown.
- **Live Sensor Feed** — Auto-refreshing telemetry for Temperature, Pressure, Vibration, RPM, Torque, Humidity, Tool Wear, and Line Speed with threshold-based status indicators (Normal / Warning / Critical).
- **Active Alerts Panel** — Prioritised alert list with Critical, Warning, and Info severity levels sourced from the anomaly detection engine.
- **Inspection Log** — Searchable and filterable history of all model predictions with outcome, defect type, and confidence for up to 80 records.
- **Component Mechanical Analysis** — Stress, strain, and factor-of-safety calculations for four automotive components (Gear Assembly, Drive Shaft, Brake Disc, Camshaft). Includes fatigue S-N curves, tool wear simulation via Taylor's Tool Life Equation, lifecycle doughnut charts, and a manufacturing process risk chain.
- **ML Model Inspector** — Architecture summary, performance metrics (Accuracy, Precision, Recall, F1, AUC-ROC), feature importance chart, and confusion matrix.
- **Database Explorer** — In-memory inspection store with a query console supporting SELECT ALL, DEFECTS ONLY, STATS, and LAST 5 views.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Runtime | Vanilla JavaScript (ES6+) — no framework, no build step |
| Charts | [Chart.js 4.4.1](https://www.chartjs.org/) via CDN |
| Typography | Plus Jakarta Sans · Inter · DM Mono (Google Fonts) |
| Data Store | In-memory JS object (SQLite-equivalent schema) |
| ML Inference | Client-side logistic sigmoid with normalised feature weights |
| Styling | CSS custom properties, CSS Grid, no external CSS framework |
| Deployment | Single `.html` file — open in any modern browser |

---

## Getting Started

No installation or dependencies required.

```bash
# Clone the repository
git clone https://github.com/your-username/factoryiq.git

# Open the dashboard
open index.html
```

Or simply download `index.html` and open it in a browser.

> Requires a modern browser with ES6 support (Chrome 90+, Firefox 88+, Edge 90+, Safari 14+).

---

## Project Structure

```
factoryiq/
└── index.html        # Complete self-contained application
```

---

## License

This project is licensed under the MIT License.
