# AIDC Power Supply Resilience Prediction

## Project Title

**AIDC Power Supply Resilience — Hierarchical Prediction of Power Continuity Risk**

## Background

AI Data Centers now rely on continuous power supply as much as on GPU availability. Large-scale GPU clusters operate under extremely high power density, and even a short power interruption may cause training failure, checkpoint loss, service instability, or expensive recovery costs.

However, the power resilience of an AI data center is not determined only by its internal design. Even with UPS 2N, UPS distributed redundancy, HVDC 2N, or direct utility 2N architectures, the final power source still depends on the external grid. Under extreme weather, the regional distribution network may be degraded, especially in areas with overhead lines, radial feeders, and vulnerable single points of failure.

Existing outage prediction methods usually stop at the regional level. They estimate outage probability, outage scope, or restoration duration, but rarely answer the site-level question:

**Under this extreme-weather event, will my AIDC site remain powered, how much critical load can be protected, and for how long?**

This project addresses this gap by building a hierarchical, site-level power resilience prediction model.

---

## Objective

The goal is to predict site-level power continuity risk for AI Data Centers under extreme scenarios.

The model takes the following inputs:

* Historical and forecast weather observations
* Regional power-supply risk values
* Regional outage proportion
* Incoming-feeder topology
* AIDC power architecture configuration
* Backup resources such as UPS, diesel generators, and energy storage

The model outputs:

* Site-level power-supply risk score
* Critical-load protection ratio
* Expected backup duration

---

## Challenge 1: Day-Ahead Power-Supply Risk Forecasting

The first challenge focuses on day-ahead prediction.

Given historical weather data, regional power-risk indicators, and site architecture parameters, the task is to forecast the site-level power-supply risk score over the next **48 hours** with **1-hour granularity**.

The model should support four AIDC power architectures:

1. IT Power 2N + UPS 2N
2. UPS Distributed Redundancy
3. HVDC 2N
4. Direct Utility 2N

---

## Problem Formulation

The site-level risk score is derived from the regional outage proportion using a sigmoid transformation:

[
Risk = \frac{1}{1 + e^{-k(x - x_0)}}
]

where:

* (x) is the regional outage proportion
* (k) controls the sensitivity of risk growth
* (x_0) controls the risk activation threshold
* (k) and (x_0) are determined by incoming-feeder topology

Different feeder topologies have different risk characteristics:

| Feeder Topology              | Description                      | Risk Level |
| ---------------------------- | -------------------------------- | ---------- |
| Single-feed                  | One incoming power source        | High       |
| Dual-feed common-source      | Two feeds from the same source   | Medium     |
| Dual-feed independent-source | Two independent incoming sources | Low        |

After obtaining the risk score, the critical-load protection ratio and expected backup duration are calculated through rule-based resilience functions.

---

## Key Technical Requirements

### 1. Hierarchical Prediction

The model should not only predict regional outage risk. It must propagate risk from:

```text
Extreme Weather
    ↓
Regional Grid Risk
    ↓
Incoming Feeder Risk
    ↓
AIDC Site-Level Power Risk
    ↓
Critical Load Coverage & Backup Duration
```

### 2. Architecture-Aware Modeling

The model must distinguish different AIDC power architectures. Under the same regional weather and grid-risk conditions, different architectures may lead to different resilience outcomes.

Architecture-related features may include:

* UPS redundancy level
* HVDC configuration
* Direct utility redundancy
* Generator capacity
* Battery capacity
* Energy storage duration
* Critical load ratio
* Feeder independence

### 3. Rare Extreme Event Handling

Extreme outages are rare but high-impact. A naive model may always predict low risk and still achieve low average error.

The model should address:

* Data imbalance
* Tail-risk prediction
* Extreme weather amplification
* Rare outage sample weighting
* Risk-sensitive loss functions
* Scenario-based evaluation

### 4. Rule-Based Resilience Layer

The project combines machine learning with deterministic engineering rules.

A recommended structure is:

```text
Weather Encoder
+ Regional Risk Encoder
+ Feeder Topology Encoder
+ Architecture Encoder
        ↓
Temporal Forecasting Model
        ↓
Site-Level Risk Score
        ↓
Rule-Based Resilience Layer
        ↓
Critical Load Coverage + Backup Duration
```

---

## Suggested Baseline Methods

Possible baseline models include:

| Method                      | Use Case                                       |
| --------------------------- | ---------------------------------------------- |
| LightGBM / XGBoost          | Strong tabular baseline                        |
| LSTM / GRU                  | Sequential time-series baseline                |
| TCN                         | Stable temporal forecasting                    |
| Temporal Fusion Transformer | Multi-horizon time-series forecasting          |
| Graph Neural Network        | If distribution-network topology is available  |
| Hybrid ML + Rules           | Best fit for interpretable resilience modeling |

---

## Input Features

Example input features may include:

### Weather Features

* Temperature
* Rainfall
* Wind speed
* Humidity
* Thunderstorm indicator
* Typhoon / storm warning level
* Extreme weather index

### Regional Grid Features

* Regional outage proportion
* Regional power-supply risk score
* Historical outage frequency
* Grid vulnerability score
* Restoration capacity
* Overhead-line exposure
* Radial topology ratio

### Site-Level Features

* Site ID
* Feeder topology
* Number of incoming lines
* Source independence
* UPS architecture
* Generator capacity
* Battery capacity
* Energy storage duration
* Critical IT load
* Backup fuel availability

### Architecture Features

* IT Power 2N + UPS 2N
* UPS Distributed Redundancy
* HVDC 2N
* Direct Utility 2N

---

## Output Format

For each site, architecture, and forecast timestamp, the model should output:

| Field                  | Description                   |
| ---------------------- | ----------------------------- |
| timestamp              | Forecast time                 |
| site_id                | AIDC site identifier          |
| architecture_type      | Power architecture type       |
| risk_score             | Site-level power-supply risk  |
| critical_load_coverage | Protected critical-load ratio |
| backup_duration        | Expected backup duration      |

Example:

```csv
timestamp,site_id,architecture_type,risk_score,critical_load_coverage,backup_duration
2026-07-08 01:00,SITE_001,UPS_2N,0.12,1.00,6.0
2026-07-08 02:00,SITE_001,UPS_2N,0.18,1.00,5.8
2026-07-08 03:00,SITE_001,DIRECT_UTILITY_2N,0.42,0.75,1.5
```

---

## Evaluation Focus

The evaluation should not only reward average prediction accuracy. It should emphasize the model’s performance under high-risk and extreme-weather scenarios.

Recommended evaluation dimensions:

1. Overall risk-score prediction accuracy
2. High-risk event recall
3. Tail-risk calibration
4. Architecture-level generalization
5. Physical consistency of backup duration
6. Correct ranking of architectures under the same scenario

Possible metrics:

* MAE / RMSE for risk score
* Weighted MAE for high-risk samples
* Focal loss or weighted loss
* AUC for high-risk classification
* Calibration error
* Ranking accuracy across architectures

---

## Expected Contributions

This project aims to build an interpretable resilience prediction framework for AI Data Center power systems.

Main contributions include:

* Extending outage prediction from regional level to site level
* Modeling the interaction between weather, grid risk, feeder topology, and power architecture
* Supporting architecture-aware comparison of AIDC resilience
* Combining machine learning with engineering rule-based resilience estimation
* Improving planning capability under rare but high-impact extreme events

---

## Practical Use Cases

The prediction results can support:

* Generator pre-check scheduling
* Backup fuel pre-positioning
* Non-critical workload deferral
* Emergency operation planning
* Site-level power-risk monitoring
* Architecture comparison
* Capital allocation for power redundancy
* Portfolio-level AIDC resilience management

---

## Summary

This challenge is not a simple weather forecasting problem. It is a hierarchical power-resilience prediction problem.

The core task is to connect:

```text
Weather Risk
+ Regional Grid Vulnerability
+ Feeder Topology
+ AIDC Power Architecture
= Site-Level Power Continuity Risk
```

The final goal is to answer the operational question:

**Will this AI data center remain powered during an extreme event, how much critical load can it protect, and how long can it survive on backup power?**
