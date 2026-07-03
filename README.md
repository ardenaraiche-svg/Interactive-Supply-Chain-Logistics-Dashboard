# Interactive-Supply-Chain-Logistics-Dashboard
# Electronics Manufacturing Supply Chain & Inventory Optimization

## 📌 Business Problem
An electronics manufacturer faces severe inventory instability due to highly volatile lead times for semiconductor components and seasonal spikes in assembly demand. Holding too much inventory capitalizes valuable cash flow, while component stockouts delay multi-million dollar product rollouts. 

**The Goal:** Build an end-to-end predictive analytics pipeline that forecasts component demand and calculates dynamic Reorder Points (ROP) and Safety Stock thresholds to protect production schedules without over-allocating capital.

## 🛠️ The Tech Stack
*   **Language:** Python (Pandas, NumPy)
*   **Time-Series Modeling:** Prophet or XGBoost (capturing lead time variability and demand shifts)
*   **Interactive Visualization:** Streamlit (Python-driven interactive dashboard framework)

## 📊 Analytics Pipeline & Methodology
1. **Data Engineering & Sourcing:** Aggregated daily production orders and integrated historical vendor lead-time logs.
2. **Predictive Modeling:** Built a time-series model to project monthly assembly needs. Engineered a customized variability metric to account for volatile component delivery windows.
3. **Inventory Logic:** Integrated standard statistical operations management formulas to generate dynamic alert buffers:
    *   $$\text{Safety Stock} = Z \times \sigma_{\text{demand}} \times \sqrt{\text{Lead Time}}$$
    *   $$\text{Reorder Point (ROP)} = (\text{Average Demand} \times \text{Lead Time}) + \text{Safety Stock}$$

## 📈 Dashboard Features & Impact
*   **Demand Projection View:** Interactive line charts comparing actual production vs. predicted component pull rates.
*   **Component Risk Matrix:** A scatter plot mapping components by "Volatility Index" vs "Days of Available Stock."
*   **Proactive Operations Tracking:** Real-time KPI cards triggering visual "Restock Alerts" when inventory drops below the calculated dynamic ROP.
