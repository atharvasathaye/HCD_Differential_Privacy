# 311 Service Requests: Differential Privacy Analysis

Applying differential privacy techniques to Chicago 311 service request data to extract aggregate insights without compromising individual privacy.

## Background

Public service request datasets (noise complaints, graffiti removal, sanitation requests) contain location coordinates and timestamps that can reveal personal information about the people who submitted them. This project uses the Laplace mechanism to release counts and summaries with calibrated noise, so the patterns a city planner needs survive while no single request can be picked out.

Built as the final project for the Human-Centered Data course at UIUC.

## Dataset

Chicago 311 Service Requests, covering complaint types, geographic coordinates, ZIP codes, ward numbers, request status, and timestamps. The dataset is preprocessed to handle missing values, standardize coordinates, and parse timestamps.

## Methodology

1. Data preprocessing: cleaning missing values, normalizing coordinates, parsing timestamps
2. Exploratory analysis: complaint type distributions, geographic clustering by ZIP code and ward
3. Differential privacy: Laplace noise on counts by request type, ZIP-3 area and time period and on numeric summaries, with one total privacy budget (epsilon = 1.0 by default) split across the queries. Coordinates are used only to aggregate; they are never released.
4. Utility analysis: comparing noisy outputs against true aggregates to measure privacy-utility tradeoffs

## Key Findings

- The most common request types are Information Only Calls, Aircraft Noise Complaints, and Graffiti Removal
- Requests cluster in specific ZIP codes (60612, 60666), reflecting neighborhood-level patterns
- At a total epsilon of 1.0, the noisy counts keep the same ranking of request types and areas as the true counts
- Lower epsilon values provide stronger privacy but degrade fine-grained geographic analysis

## Repository Structure

```
311_DP_Analysis_English.ipynb   Primary notebook with EDA and privacy implementation
IS597.ipynb                     Supplementary analysis and data processing
final/
  311_DP_Analysis final.ipynb   Finalized analysis with all results
  311_DP_Analysis.ipynb         Clean working version
  311_dp_analysis.py            Standalone Python script version
output.png                      Sample visualization output
```

## Tech Stack

Python, pandas, NumPy, Plotly, Seaborn, Matplotlib

## License

MIT

## Author

Atharva Sathaye

