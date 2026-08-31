# PPT8 Activity — PropertyWise Advisors Investment Analysis

**Course:** Visualization of Data, Understanding and Interpretation (UE24CS342AA9)
**Dataset:** Melbourne Housing Snapshot (`melb_data.csv`) — 13,580 property sales

## Overview
Applying scatter plots, Pearson correlation, time series visualization, and smoothing (Moving Average + LOESS) to answer real estate investment questions.

## Tasks Completed
| Task | Description |
|---|---|
| Task 1 | Scatter plot — Landsize vs Price, colored by property type (House/Unit/Townhouse) |
| Q1 Answer | Land size matters most for Houses; Units show no land-price relationship |
| Task 2 | Pearson correlation — houses only (r=0.194) vs all types (r=0.310); explained dilution effect |
| Q2 Answer | Recommended using both scatter + r value together |
| Task 3 | Monthly median price time series for Richmond suburb |
| Q3 Answer | Raw line is unclear — 3 reasons: small-sample months, no smoothing, seasonal patterns |
| Task 4 | Side-by-side: 3-month MA vs 6-month MA vs LOESS smoothing |
| Q4 Answer | Both MA and LOESS agree on upward trend; explained lag vs edge-effect trade-off |
| Wrap-up | 3-sentence client recommendation combining all 4 task findings |

## Key Insight
**Buy a house (not a unit) in Richmond.** Land size positively drives house prices (unlike units), and Richmond's smoothed price trend shows upward momentum.

## Files
- `ppt8-activity.ipynb` — Completed activity notebook
- `ppt8-demo.ipynb` — Lecture demo notebook
- `melb_data.csv` — Melbourne Housing Snapshot dataset
