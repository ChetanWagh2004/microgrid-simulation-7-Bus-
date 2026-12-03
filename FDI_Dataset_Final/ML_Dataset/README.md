# Synthetic Microgrid FDI Detection Dataset

## 1. Project Information

Project: Autonomous Assistant for Smart Grid

Institution: Visvesvaraya National Institute of Technology,
Nagpur (VNIT Nagpur)

Purpose: Development and evaluation of machine learning
models for False Data Injection (FDI) detection.

This dataset contains synthetic electrical measurements
generated from a custom seven-bus microgrid using Pandapower.

The dataset is intended for offline academic research.
It does not contain measurements collected from an actual
operating microgrid.

## 2. Dataset Overview

- Simulation duration: 30 days
- Simulation period: January 1-30, 2026
- Sampling interval: 1 minute
- Total samples: 43,200
- Electrical input features: 37
- Classification target columns: 1
- Normal samples: 31,708
- FDI samples: 11,492
- Overall FDI percentage: 26.60%
- Assumed measurement devices: 21
- Physical simulation: Balanced AC power flow
- Dataset type: Multivariate time-series classification

Timestamps represent the simulated chronological sequence
and are not actual measurement collection timestamps.
They are timezone-naive.

## 3. Microgrid Configuration

The simulated system is a grid-connected seven-bus
radial star-topology microgrid.

Nominal voltage: 11 kV

Nominal frequency: 50 Hz

System base power: 1 MVA

Utility interface design limit: 1.6 MVA

| Bus | Component | Rated capacity |
|---|---|---|
| 1 | Utility grid / PCC | 1.6 MVA design limit |
| 2 | Solar PV | 500 kW |
| 3 | Wind generator | 150 kW |
| 4 | Battery energy storage | 250 kW / 500 kWh |
| 5 | Residential load | 400 kW |
| 6 | Commercial load | 300 kW |
| 7 | Industrial load | 300 kW |

All six feeders originate from Bus 1.

| Line | Connection | Length |
|---|---|---|
| 1 | Bus 1 - Bus 2 | 0.8 km |
| 2 | Bus 1 - Bus 3 | 1.5 km |
| 3 | Bus 1 - Bus 4 | 0.3 km |
| 4 | Bus 1 - Bus 5 | 0.6 km |
| 5 | Bus 1 - Bus 6 | 0.5 km |
| 6 | Bus 1 - Bus 7 | 1.0 km |

Total feeder length: 4.7 km.

Cable type: NA2XS2Y 1x95 RM/25 12/20 kV.

The utility connection is represented by an ideal external
grid. The 1.6 MVA design limit is checked during validation,
rather than enforced by a detailed transformer model.

## 4. Operating Profile Generation

Time-varying electrical operating conditions were generated
using synthetic profiles representing:

- Daily solar irradiance patterns
- Clear, partly cloudy and overcast conditions
- Temporary cloud-induced solar fluctuations
- Temporally correlated wind speed variations
- Residential consumption patterns
- Commercial consumption patterns
- Industrial consumption patterns
- Weekday and weekend differences
- Day-to-day load variations
- Battery charging and discharging

These profiles are engineering-based synthetic assumptions,
not historical weather or consumer meter records.

Residential power factor: 0.95 lagging.

Commercial power factor: 0.95 lagging.

Industrial power factor: 0.90 lagging.

Solar, wind and battery inverter reactive power setpoints
are zero in the physical simulation.

## 5. Battery Energy Storage Model

- Rated charging/discharging power: 250 kW
- Rated energy capacity: 500 kWh
- Initial SOC: 50%
- Minimum operational SOC: 20%
- Maximum operational SOC: 90%
- Charging efficiency: 95%
- Discharging efficiency: 95%

The battery SOC is maintained continuously across the
30-day simulation.

Battery power is controlled using a threshold-based
energy management strategy.

Positive battery active power represents charging.

Negative battery active power represents discharging.

The measured SOC feature corresponds to the estimated
SOC at the beginning of the associated sampling interval.

## 6. Electrical Simulation and Validation

AC power flow simulations were performed using Pandapower.

The original electrical ground truth was checked for:

- Power flow convergence
- Voltage operating limits
- Feeder loading limits
- Utility interface capacity
- Renewable generation limits
- Consumer load limits
- Battery power and energy limits
- Battery SOC continuity
- Active and reactive power balance
- Timestamp integrity

The original electrical ground truth remains separate
from the final measurement dataset.

## 7. Measurement Feature Selection

The final dataset contains 37 observable electrical
measurement features.

| Measurement category | Number of features |
|---|---:|
| Bus voltage magnitude | 7 |
| Feeder active power | 6 |
| Feeder reactive power | 6 |
| Feeder current magnitude | 6 |
| Renewable active power | 2 |
| Consumer active power | 3 |
| Consumer reactive power | 3 |
| Battery active power | 1 |
| Battery SOC | 1 |
| Utility active and reactive power | 2 |
| Total | 37 |

The complete feature definitions are:

| No. | Feature | Location | Quantity | Unit |
|---:|---|---|---|---|
| 1 | `bus_1_vm_pu` | Bus 1 | Voltage magnitude | pu |
| 2 | `bus_2_vm_pu` | Bus 2 | Voltage magnitude | pu |
| 3 | `bus_3_vm_pu` | Bus 3 | Voltage magnitude | pu |
| 4 | `bus_4_vm_pu` | Bus 4 | Voltage magnitude | pu |
| 5 | `bus_5_vm_pu` | Bus 5 | Voltage magnitude | pu |
| 6 | `bus_6_vm_pu` | Bus 6 | Voltage magnitude | pu |
| 7 | `bus_7_vm_pu` | Bus 7 | Voltage magnitude | pu |
| 8 | `line_1_p_from_mw` | Line 1, PCC end | Active power | MW |
| 9 | `line_1_q_from_mvar` | Line 1, PCC end | Reactive power | Mvar |
| 10 | `line_1_i_from_a` | Line 1, PCC end | Current magnitude | A |
| 11 | `line_2_p_from_mw` | Line 2, PCC end | Active power | MW |
| 12 | `line_2_q_from_mvar` | Line 2, PCC end | Reactive power | Mvar |
| 13 | `line_2_i_from_a` | Line 2, PCC end | Current magnitude | A |
| 14 | `line_3_p_from_mw` | Line 3, PCC end | Active power | MW |
| 15 | `line_3_q_from_mvar` | Line 3, PCC end | Reactive power | Mvar |
| 16 | `line_3_i_from_a` | Line 3, PCC end | Current magnitude | A |
| 17 | `line_4_p_from_mw` | Line 4, PCC end | Active power | MW |
| 18 | `line_4_q_from_mvar` | Line 4, PCC end | Reactive power | Mvar |
| 19 | `line_4_i_from_a` | Line 4, PCC end | Current magnitude | A |
| 20 | `line_5_p_from_mw` | Line 5, PCC end | Active power | MW |
| 21 | `line_5_q_from_mvar` | Line 5, PCC end | Reactive power | Mvar |
| 22 | `line_5_i_from_a` | Line 5, PCC end | Current magnitude | A |
| 23 | `line_6_p_from_mw` | Line 6, PCC end | Active power | MW |
| 24 | `line_6_q_from_mvar` | Line 6, PCC end | Reactive power | Mvar |
| 25 | `line_6_i_from_a` | Line 6, PCC end | Current magnitude | A |
| 26 | `solar_mw` | Bus 2 | Active power | MW |
| 27 | `wind_mw` | Bus 3 | Active power | MW |
| 28 | `residential_mw` | Bus 5 | Active power | MW |
| 29 | `residential_mvar` | Bus 5 | Reactive power | Mvar |
| 30 | `commercial_mw` | Bus 6 | Active power | MW |
| 31 | `commercial_mvar` | Bus 6 | Reactive power | Mvar |
| 32 | `industrial_mw` | Bus 7 | Active power | MW |
| 33 | `industrial_mvar` | Bus 7 | Reactive power | Mvar |
| 34 | `battery_mw` | Bus 4 | Active power | MW |
| 35 | `battery_soc_percent` | Bus 4 | State of charge | % |
| 36 | `grid_mw` | Bus 1 | Active power | MW |
| 37 | `grid_mvar` | Bus 1 | Reactive power | Mvar |

## 8. Measurement Units and Sign Conventions

- MW: Megawatt
- Mvar: Megavolt-ampere reactive
- A: Ampere
- pu: Per-unit voltage magnitude
- %: Battery state of charge

Utility active power:

- Positive: Import from the utility grid
- Negative: Export to the utility grid

Battery active power:

- Positive: Charging
- Negative: Discharging

Renewable active power is positive for generation.
Consumer active power is positive for consumption.

Feeder active and reactive power follow the Pandapower
from-bus convention, measured at the PCC end of each feeder.

Feeder current represents the PCC-side current magnitude.

Small negative power readings near zero may result from
normal sensor uncertainty.

## 9. Sensor Measurement Uncertainty

The ideal electrical measurements were converted into
synthetic sensor measurements using:

1. Fixed calibration gain errors.
2. Fixed calibration offsets.
3. Gaussian random measurement noise.
4. Absolute measurement noise floors.
5. Shared noise between channels of the same meter.
6. Slowly varying battery SOC estimation drift.
7. Digital measurement quantization.

Representative random noise settings:

| Quantity | Relative random noise STD | Resolution |
|---|---|---|
| Voltage | 0.05% | 0.0001 pu |
| Active power | 0.30% | 0.0001 MW |
| Reactive power | 0.50% | 0.0001 Mvar |
| Current | 0.30% | 0.01 A |
| Battery SOC | 0.5 percentage points, absolute | 0.1 pp |

The power and current noise models include additional
absolute noise floors.

Eligible multichannel meters share 25% of their random
noise variance.

Battery SOC drift is represented by a stationary
autoregressive process with a 12-hour correlation timescale
and a configured standard deviation of 0.3 percentage points.

Sensor calibration parameters remain fixed throughout
the 30-day simulation.

These uncertainty settings are plausible engineering
assumptions and are not manufacturer-certified or
field-calibrated specifications.

## 10. Synthetic FDI Generation

Synthetic corruption was applied offline to a separate
copy of the noisy normal measurements.

Four synthetic corruption categories were considered:

- Constant bias
- Gradual ramp
- Short-duration corruption
- Random corruption

Three nominal severity levels were used:

- Low
- Medium
- High

Severity describes deviation magnitude relative to
representative measurement uncertainty.

Synthetic events affect between one and three measurement
channels and have durations between one and sixty minutes.

The corruption reference scales were calculated using
training-period measurements only.

Events were scheduled without overlap and without
crossing chronological dataset boundaries.

Both normal and FDI-labelled samples contain ordinary
sensor measurement errors.

Original physical ground truth and normal measurements
were preserved separately.

The simulated corruption categories are controlled
academic benchmark scenarios, not recorded cyberattacks.

## 11. Classification Target

Target column: fdi_label

| Label | Meaning |
|---|---|
| 0 | Normal measurement with ordinary sensor uncertainty |
| 1 | At least one deliberately corrupted measurement |

Labels were assigned by comparing the final measurements
with the original noisy normal measurements.

A row receives label 1 only when at least one measurement
actually changes after quantization and measurement-bound
handling.

Normal sensor uncertainty alone does not generate an
FDI label.

## 12. Chronological Dataset Division

Training period: January 1-21, 2026.

Validation period: January 22-25, 2026.

Testing period: January 26-30, 2026.

Actual dataset distribution:

| Dataset | Total | Normal | FDI | FDI (%) |
|---|---:|---:|---:|---:|
| Train | 30,240 | 21,191 | 9,049 | 29.92 |
| Validation | 5,760 | 4,037 | 1,723 | 29.91 |
| Test | 7,200 | 6,480 | 720 | 10.00 |
| Total | 43,200 | 31,708 | 11,492 | 26.60 |

The planned FDI prevalence was 30% for training and
validation and 10% for testing.

Actual prevalence may differ because some scheduled
modifications disappear after quantization or clipping.

These proportions are experimental design choices,
not observed real-world cyberattack frequencies.

## 13. File Descriptions

- train.csv: Training measurements and labels.
- validation.csv: Validation measurements and labels.
- test.csv: Held-out chronological test measurements and labels.
- feature_description.csv: Electrical feature definitions.
- model_schema.json: Input and classification target schema.
- dataset_summary.csv: Actual split-level dataset statistics.
- checksums.json: SHA-256 hashes for file integrity.
- README.md: Dataset methodology and usage documentation.

Every dataset CSV contains 39 columns when the timestamp
is included: 37 electrical features, one timestamp and
one binary classification label.

## 14. Recommended Model Usage

1. Use the 37 electrical measurement columns as inputs.
2. Use fdi_label as the classification target.
3. Preserve timestamp order for time-series models.
4. Fit normalization or standardization only on training data.
5. Apply the fitted preprocessing to validation and test data.
6. Use validation data for model selection and tuning.
7. Reserve test data for final evaluation.
8. Create sequence windows separately inside each split.
9. Do not randomly repartition the complete dataset.
10. Apply any class balancing only to training data.

No feature normalization, oversampling, sequence creation
or ML model training has been performed in dataset generation.

## 15. Recommended Evaluation Metrics

Because the dataset is imbalanced, accuracy alone is
not sufficient.

Recommended metrics:

- Precision
- Recall
- F1-score
- Confusion matrix
- False positive rate
- False negative rate
- PR-AUC
- ROC-AUC

For time-series models, event-level recall and detection
delay may also be useful.

## 16. Data Leakage Prevention

The following information must not enter the model inputs:

- Original physical ground truth
- Original ideal measurement values
- Original noisy measurements corresponding to corrupted rows
- Sensor calibration realizations
- Measurement error values
- Corruption masks
- Event identifiers
- Corruption categories
- Severity annotations
- Future measurements

The timestamp is intended for chronological ordering,
not as a default input feature.

All supporting ground truth and event annotations remain
outside the ML handover package.

## 17. Limitations

1. The dataset is entirely synthetic.
2. Weather and demand profiles are not field calibrated.
3. Sensor uncertainty parameters are assumed.
4. The simulated microgrid has a fixed topology.
5. The power flow model assumes balanced operation.
6. Physical equipment faults and communication failures
   are not explicitly represented.
7. The corruption scenarios do not represent every FDI
   mechanism.
8. Some subtle corruption may be indistinguishable from
   legitimate measurement uncertainty.
9. Chronological separation does not guarantee statistical
   independence between observations.
10. Training and testing use the same simulated microgrid
    and sensor calibration settings.
11. Not every corruption category or measurement channel
    is guaranteed to appear in every split.
12. Performance on this benchmark does not establish
    real-world deployment performance.

## 18. Reproducibility

Master random seed: 202601

FDI configuration seed: 202801

Event scheduling seed: 202802

Synthetic corruption seed: 202803

Python version: 3.14.6

NumPy version: 2.4.6

Pandas version: 2.3.3

The original notebooks, network model, operating profiles,
simulation configuration and validation reports are retained
separately by the dataset developer.

Dataset generation is independent of the eventual ML
architecture selected by the model developer.

## 19. Validation Status

Structural audit checks passed:
29

Structural audit checks failed:
0

Chronological export verification: Passed

Source dataset preservation: Verified

These checks establish internal dataset consistency,
not empirical validation against field measurements.
