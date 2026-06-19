# RECURIA Portfolio

## Overview

RECURIA is a mathematically grounded feature engineering framework designed to model instability, transitions, and dynamic state changes in complex systems.

This portfolio documents the development, validation, and application of RECURIA across multiple domains including healthcare, environmental systems, transportation, retail demand forecasting, and energy systems.

Rather than building a separate framework for each problem, RECURIA investigates whether a common mathematical representation of instability can generalize across fundamentally different systems.

---

## Central Research Question

Can a common mathematical representation of instability and transition dynamics provide useful predictive structure across unrelated domains?

RECURIA explores this question through a series of empirical validation studies spanning healthcare, environmental monitoring, transportation demand, energy forecasting, and retail systems.

---

# RECURIA Framework

The framework is built around four core mathematical quantities:

### Instability Magnitude

η

Represents the local magnitude of change within a system.

---

### Oscillatory Transition State

r = η(sinθ + cosθ)

Combines instability and directional phase information.

---

### Curvature

r''

Captures acceleration and curvature of system behavior.

---

### Transition Interaction Term

m = ηrr''

Represents the interaction between instability, oscillatory state, and curvature.

This quantity is intended to characterize transition behavior, accumulated instability, and structural change.

---

# Validation Domains

## Healthcare

### Clinical Deterioration Prediction

Predicting patient deterioration using physiological and laboratory time-series data.

Repository:

```text
recuria-clinical-deterioration
```

---

### Multiple Sclerosis Conversion Prediction

Modeling progression from clinically isolated syndrome to multiple sclerosis.

Repository:

```text
recuria-ms-conversion
```

---

### Autoimmune Disorder Classification

Applying RECURIA-derived features to autoimmune disease classification.

Repository:

```text
recuria-autoimmune-classification
```

---

## Environmental Systems

### Solar Activity Prediction

Modeling instability preceding solar flare activity.

Repository:

```text
recuria-solar-flares
```

---

### Groundwater Stress Forecasting

Forecasting environmental stress and transition behavior in groundwater systems.

Repository:

```text
recuria-groundwater-stress
```

---

## Demand Forecasting

### Retail Demand Forecasting

Modeling demand transitions and sales variability.

Repository:

```text
recuria-retail-demand
```

---

### Bike-Sharing Demand Forecasting

Modeling urban mobility transitions and demand disruptions.

Repository:

```text
recuria-bike-sharing
```

---

### Residential Energy Forecasting

Forecasting energy demand fluctuations using transition-oriented features.

Repository:

```text
recuria-residential-energy
```

---

# Research Approach

Each validation study follows the same methodology:

1. Acquire real-world domain dataset
2. Construct baseline machine learning models
3. Generate RECURIA-derived features
4. Compare performance using held-out evaluation data
5. Document results and observations
6. Evaluate cross-domain generalization

The goal is not to maximize performance on a single benchmark, but to investigate whether common mathematical structures can describe transition behavior across unrelated systems.

---

# Repository Directory

| Repository                        | Domain                   |
| --------------------------------- | ------------------------ |
| recuria-core                      | Framework implementation |
| recuria-clinical-deterioration    | Healthcare               |
| recuria-ms-conversion             | Healthcare               |
| recuria-autoimmune-classification | Healthcare               |
| recuria-solar-flares              | Environmental Systems    |
| recuria-groundwater-stress        | Environmental Systems    |
| recuria-retail-demand             | Demand Forecasting       |
| recuria-bike-sharing              | Transportation           |
| recuria-residential-energy        | Energy Forecasting       |

---

# Research Themes

* Mechanistic Interpretability
* Dynamic Systems
* Time-Series Analysis
* Feature Engineering
* Reliable Machine Learning Systems
* Healthcare AI
* Cross-Domain Generalization

---

# Author

**Ishmaelina Okorley**

Independent researcher exploring mathematically interpretable representations of instability, transition dynamics, and complex system behavior across multiple domains.

---

# Philosophy

RECURIA is motivated by a simple idea:

> Systems approaching transition often exhibit instability before the transition becomes observable.

Whether the system is biological, environmental, economic, or technological, RECURIA investigates whether those patterns can be represented through a common mathematical framework.

---

# License

All repositories in this portfolio are released under the MIT License.
