# Data documentation and sources

## Dataset integrity
`warehouse_scenarios.csv` contains 120 synthetic warehouse scenarios generated for this course project. They are not observations from Amazon or any real warehouse.

## Column dictionary
scenario_id: unique ID; daily_orders: modeled daily orders; automation_level: automation intensity; labor_hours: modeled labor hours/day; operating_cost_usd: modeled daily cost; avg_delivery_hours: modeled delivery time; throughput_orders_per_hour: throughput; capacity_utilization_pct: capacity use; on_time_rate_pct: on-time rate; safety_incidents_per_100k_hours: incident rate; worker_training_hours_per_employee: training allocation; capex_usd: capital expense; inventory_accuracy_pct: inventory accuracy; energy_kwh_per_order: energy per order.

## Public sources
1. Amazon 2025 Form 10-K, SEC: https://www.sec.gov/Archives/edgar/data/1018724/000101872426000004/amzn-20251231.htm — fulfillment expense was $109.074B in 2025 and $98.505B in 2024; filing discusses fulfillment network investment and efficiency.
2. Amazon, September 24, 2026, Greenwood Indiana advanced manufacturing facility: https://press.aboutamazon.com/job-creation-and-investment/2026/9/amazon-to-create-300-high-paying-jobs-at-new-advanced-manufacturing-facility-in-greenwood-indiana — planned facility to produce equipment for the fulfillment and robotics network.
3. Amazon Q3 2026 Form 10-Q: https://www.sec.gov/Archives/edgar/data/1018724/000101872426000040/amzn-20260930.htm — recent operating expense context.

## Constraint rationale
All thresholds are illustrative classroom assumptions, not Amazon standards. Daily cost ≤ $180,000 sets a budget envelope; capex ≤ $3.5M caps investment; capacity ≤ 90% reserves operating headroom; on-time service ≥ 92% sets a customer-service floor; safety incidents ≤ 2.0 per 100,000 hours sets a modeled safety ceiling. Calibrate using validated facility data and qualified safety guidance before real use.
