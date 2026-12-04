# M5 Retail Optimization

**Group 2 · MIA5130A Systems Optimization and Management**

We use M5 retail sales to forecast demand, decide what to stock, and plan deliveries in a simulated city.

## Milestones

| Milestone | What we did |
|---|---|
| [1. ML Problem Framing & Planning](M5_Milestone_1_Data_Exploration_and_Understanding.ipynb) | Checked sales, prices, and calendar data. Used weekly sales as a proxy for demand and set targets for forecast error and route length. |
| [2. Demand Forecasting](M5_Milestone_2_Demand_Forecasting.ipynb) | Forecast next week’s sales for ten food products at store `CA_1` using information available by the preceding Sunday. |
| [3. Inventory Optimization](https://github.com/iamzarif/m5-retail-optimization/tree/35af24fbd5c634be9b06b60c433e5ebce2b37f8e/Milestone_3) | Allocated 100 units against forecast demand of 1,550.8 units. Potential sales revenue was USD 177.72 under the proportional plan and USD 188.18 under the price-prioritized plan. |
| [4. Transportation & Routing Optimization](M5_Milestone_4_Transportation_and_Routing_Optimization.ipynb) | Used Held–Karp to find the shortest round trip from warehouse `W` through 15 customers. Both scenarios carry the same price-prioritized shipment. |

## Forecasting results

We split the data in date order into 1,553 training, 80 validation, and 560 test product-weeks. Lag-based ridge regression had the lowest validation MAE, ahead of the four-week average, polynomial trend, and seasonal naive models. [Weekly data](outputs/milestone2/weekly_forecasting_panel.csv) · [Validation results](outputs/milestone2/models/validation_metrics.csv)

On the test set, ridge had an MAE of **25.12 units per product-week**, an RMSE of **36.51 units per product-week**, and a WAPE of **15.43%**. Compared with seasonal naive, MAE fell **51.91%** and RMSE fell **46.18%**, meeting the 10% target for both. The 80% and 95% prediction intervals covered **81.07%** and **95.18%** of test observations, respectively. [Test results](outputs/milestone2/evaluation/test_target_assessment.csv) · [Interval coverage](outputs/milestone2/uncertainty/interval_coverage.csv)

## Routing results

| Tour | Distance | Estimated cost (USD) | Estimated tailpipe CO₂ (kg) |
|---|---:|---:|---:|
| Nearest neighbor, all roads open | 68 km | 51.00 | 13.60 |
| Scenario 1 · Optimal tour, all roads open | 52 km | 39.00 | 10.40 |
| Scenario 2 · Optimal tour, `C13–C3` closed | 54 km | 40.50 | 10.80 |

The open-road optimum was **23.53% shorter** than nearest neighbor, meeting the 10% target. Closing the road between the second and third customers added **2 km (3.85%)**. Estimates assume USD 0.75 and 0.20 kg of tailpipe CO₂ per vehicle-kilometre.

## Run the notebooks

From the project folder, start JupyterLab with Python 3.15.

```bash
python3.15 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m ipykernel install --user --name m5-exploration --display-name "Python 3.15 (M5 exploration)"
jupyter lab
```

Select the **Python 3.15 (M5 exploration)** kernel and run all cells from the top. For Milestones 1 and 2, extract the [M5 data](https://www.kaggle.com/competitions/m5-forecasting-accuracy/data) into `data/` or set `M5_DATA_DIR` to the CSV folder. Milestone 2 reads `calendar.csv`, `sales_train_evaluation.csv`, and `sell_prices.csv`. Milestone 4 includes its own shipment and city coordinates.
