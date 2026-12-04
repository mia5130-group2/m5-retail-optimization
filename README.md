# M5 Retail Optimization

**Group 2 · MIA5130A Systems Optimization and Management**

We use M5 retail sales to forecast demand, decide what to stock, and plan deliveries in a simulated city.

## Milestones

| Milestone | What we did |
|---|---|
| [1. ML Problem Framing & Planning](M5_Milestone_1_Data_Exploration_and_Understanding.ipynb) | Checked sales, prices, and calendar data. Used weekly sales as a proxy for demand and set project targets. |
| [2. Demand Forecasting](M5_Milestone_2_Demand_Forecasting.ipynb) | Compared four models for ten food products at store `CA_1`. Selected lag-based ridge regression and measured forecast error and prediction interval coverage. |
| [3. Inventory Optimization](https://github.com/iamzarif/m5-retail-optimization/tree/35af24fbd5c634be9b06b60c433e5ebce2b37f8e/Milestone_3) | Compared two plans under a 100-unit capacity constraint. The proportional plan gave USD 177.72 in potential sales revenue. The price-prioritized plan gave USD 188.18 and supplied the shipment for Milestone 4. |
| [4. Transportation & Routing Optimization](M5_Milestone_4_Transportation_and_Routing_Optimization.ipynb) | Used Held–Karp to find the shortest tour from warehouse `W` through all 15 customer nodes and back. Each customer is visited once. |

## Routing results

| Tour | Distance | Estimated cost (USD) | Estimated tailpipe CO₂ (kg) |
|---|---:|---:|---:|
| Nearest-neighbor benchmark, all roads open | 68 km | 51.00 | 13.60 |
| Scenario 1 · Optimal tour, all roads open | 52 km | 39.00 | 10.40 |
| Scenario 2 · Optimal tour, `C13–C3` closed | 54 km | 40.50 | 10.80 |

The open-road optimum was **23.53% shorter** than nearest neighbor, beating the 10% target. Closing the two-way edge between the second and third customers added **2 km (3.85%)** to the optimal tour. Cost and emissions estimates assume USD 0.75 and 0.20 kg of tailpipe CO₂ per vehicle-kilometre.

## Run the notebooks

From the project folder, start JupyterLab with Python 3.15.

```bash
python3.15 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m ipykernel install --user --name m5-exploration --display-name "Python 3.15 (M5 exploration)"
jupyter lab
```

Select the **Python 3.15 (M5 exploration)** kernel and run all cells from the top.

- **Milestones 1 and 2** read the [M5 data from Kaggle](https://www.kaggle.com/competitions/m5-forecasting-accuracy/data). Extract the CSVs into `data/` or set `M5_DATA_DIR` to their folder. Milestone 2 uses only `calendar.csv`, `sales_train_evaluation.csv`, and `sell_prices.csv`.
- **Milestone 3** is in the linked team repository. **Milestone 4** runs on its own with the shipment and city coordinates included in the notebook.

For more detail, see the [data exploration results](outputs/data_understanding.md) and [forecasting data and results](outputs/milestone2/README.md).
