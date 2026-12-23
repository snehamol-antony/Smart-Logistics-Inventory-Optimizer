# Smart Logistics & Inventory Optimizer

Building AI course project

## Summary

An AI-assisted planning tool that helps warehouses and importers analyze shipping delays, stock levels, and supplier lead times to flag bottlenecks and recommend reorder points.

## Background

Small and mid-sized logistics teams often track shipments, inventory counts, and supplier delivery times in separate spreadsheets. Without a consolidated view, seasonal spikes or port delays can cause stockouts or expensive emergency freight.

This project explores how a lightweight AI workflow can support operations managers with earlier warnings and clearer replenishment decisions.

## How it'll work

1. Ingest historical shipment logs, SKU stock levels, and supplier lead times.
2. Clean missing entries and group SKUs by demand volatility and transit risk.
3. Forecast short-term demand and flag shipments likely to arrive late.
4. Present a simple dashboard showing reorder alerts, buffer stock suggestions, and trade-offs between holding costs and stockout risk.

## Data sources and AI methods

- **Data sources:** Public logistics/supply-chain datasets (e.g., Kaggle supply chain or port/freight delay tables) plus anonymized internal CSV exports during prototyping.
- **AI methods:**
  - **Regression / time-series forecasting** for baseline demand and lead-time estimates.
  - **Classification / anomaly detection** to highlight high-risk shipments.
  - **Rule-based optimization** on top of model outputs so reorder suggestions stay auditable.

## Challenges

- **Data quality:** Noisy timestamps, partial manifests, and holidays can distort lead-time averages.
- **External shocks:** Weather, customs holds, and geopolitical disruptions are hard to predict from historical logs alone.
- **Human trust:** Planners need explanations (e.g., which supplier slipped) rather than opaque scores.

## What next

- Build a small synthetic dataset and test baseline forecasting vs. simple moving averages.
- Validate alert thresholds with logistics operators to balance false alarms against missed stockouts.
- Add scenario toggles for carrier switches and safety-stock targets.

## Acknowledgements

Created as part of the Elements of AI – Building AI course project and peer-review process.
