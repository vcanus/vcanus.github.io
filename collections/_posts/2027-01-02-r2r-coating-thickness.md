---
layout: post
title: "Predicting roll-to-roll coating thickness — starting from the process principle, selecting variables with data"
date: 2027-01-02T00:00:00+09:00
authors: ["SG Lee"]
categories: ["Application"]
solutions: [anomaly-forecasting, process-types]
description: "Thickness in slot-die coating, predicted from process data and meniscus images — how the process principle decided what to collect, and correlation and contribution analysis selected the variables"
---

In roll-to-roll coating, thickness is confirmed after the coating is done. The thickness gauge sits at a distance from the coater, so there is a time difference between the moment the coating liquid meets the web and the moment that position is measured. By the time a change in conditions shows up in the measurement, the length that passed in between has already been produced.

This post is an application case in which **coating thickness was predicted from process data and meniscus images** in a slot-die coating process. It concentrates less on the model than on what comes before it: **deciding what to collect from the process principle and selecting the variables through data analysis**.

## What the prediction is based on

Three kinds of data are used.

{% include theme/solution-diagram.html name="coating-setup" %}

The meniscus is the liquid surface the coating liquid forms between the lips of the slot die and the web. The liquid filling the space between the die and the web is called the coating bead, and its boundaries on either side are the upstream meniscus and the downstream meniscus. A camera installed at the side of the coater shows this cross-section as an outline.

{% include theme/solution-diagram.html name="meniscus-profile" %}

## The variables that set thickness

Before collecting data, the principle of the process is established first. It decides what needs to be collected. Slot-die coating is a pre-metered method. All the liquid sent to the die is carried onto the web, so the average thickness of the wet film is set by three values.

> **Wet film thickness = flow rate ÷ (coating width × web speed)**

Thickness after drying follows from this together with the solids content of the coating liquid. The coating gap and the viscosity of the liquid do not change the average thickness. They govern the range of conditions in which the coating bead stays stable, and the variation of thickness along and across the web. In operation, the coating gap and web speed are set within the range where the bead is stable and then held, and thickness is adjusted mainly through the flow rate.

The set values of flow rate and speed only fix the average. Pump pulsation, changes in the state of the coating liquid and gap variation from the rotation of the roll do not appear in the set values; their result appears first in the shape of the bead. This is why meniscus images are added to the process data.

By this principle, the data to collect falls into three groups.

| Role | Variables | Relation to thickness |
|---|---|---|
| Set the average thickness | Flow rate (pump speed), web speed, coating width, solids content | The pre-metering relation as it stands |
| Set bead stability and uniformity | Coating gap, viscosity of the liquid | Leave the average unchanged; govern thickness variation and defects |
| Show the result first | Meniscus shape | The balance of the variables above appears as shape |

## Collecting the data

Collection is built around a message broker. Modules that produce data and modules that receive and process it are set up as publishers and subscribers, and each kind of data is assigned a topic. Adding collection devices does not change the processing side.

| Source | Collection | Storage |
|---|---|---|
| Process data | From the equipment controller, every 0.1 s | Time-series database |
| High-speed signals | From a data acquisition device at 10 kHz (10,000 points per second per channel) | Time-series database |
| Meniscus images | Camera images analyzed and converted to feature values | Time-series database |
| Equipment and process information, events | Recorded as the process runs | Relational database |

Time-series data can be searched by a time condition or by events that occurred on the equipment. Data that arrives quickly is gathered in a buffer and stored in batches.

## Converting images to numbers

Images taken from the side cannot be used as they are. Fixtures outside the focal range appear blurred, and reflections from metal surfaces, the rotation of the roll and changes in ambient light enter as noise. The meniscus region is isolated in the following order.

1. **Binarization** — regions are separated by brightness
2. **Noise removal** — small regions caused by reflection and blur are removed
3. **Background removal** — the fixed shapes of the die and the roll are excluded. The background is built by averaging images taken before the coating liquid is supplied and fitting them to the drawing dimensions of the fixtures
4. **Meniscus region extraction** — the contour of the remaining region is obtained

<figure>
<div style="display:flex; gap:12px;">
<img src="/assets/images/gen/projects/r2r1.webp" alt="Raw image taken from the side of the coater" width="521" height="335" loading="lazy">
<img src="/assets/images/gen/projects/r2r2.webp" alt="Meniscus region extracted after background removal" width="521" height="335" loading="lazy">
<img src="/assets/images/gen/projects/r2r3.webp" alt="Angles calculated at the feature points of the contour" width="521" height="335" loading="lazy">
</div>
<figcaption>Raw image, extracted meniscus region, and angles calculated at the feature points of the contour</figcaption>
</figure>

The extracted region is divided into **upstream** and **downstream** with the die as the reference, and angles, distances, areas and centroid positions are calculated in each. A single instantaneous value is not used as it is; values over a set period are gathered, and their mean, variance, maximum and minimum are taken together as features. This makes the features less sensitive to image noise and to changes in the state of the roll.

This processing runs on the device that captures the images, and only the feature values are sent to the message broker. The images become time-series data and sit in the same store as the process data.

## Aligning the data in time

The three kinds of data do not line up as they are. Two differences are corrected.

- **Different collection intervals** — the data with the longest interval is taken as the reference, and the rest is averaged over each of its intervals
- **Different measurement positions** — the path length between the coater and the thickness gauge is divided by the web speed to obtain the time difference, and the thickness data is shifted earlier by that amount to pair it with the process data and image features

The calculated time difference is checked against the point at which the measurement actually stabilizes, and the start of the section used for training is set from both.

## Selecting the variables with data

The inputs of the prediction model (independent variables) are process data and meniscus features; the output (dependent variable) is coating thickness. Which of the collected variables become inputs is decided by data analysis. Correlation analysis sorts out the variables that overlap, and contribution analysis selects those with a large influence on the thickness prediction.

{% include theme/solution-diagram.html name="variable-selection" %}

### Correlation analysis — finding variables that overlap

The correlation coefficients between independent variables are computed as a matrix, and two things are checked.

- **Variables carrying the same information** — for example, the horizontal and vertical change of the upstream meniscus centroid had a correlation coefficient of 0.98 or higher. The two are effectively the same information, so only one is kept
- **The relation between process variables and shape** — the data confirmed that meniscus features change together with process conditions. This agrees with the principle that the balance of the process variables appears as shape

There is a reason to sort out overlapping variables first. When several variables carry the same information, contribution is divided among them, and the ranking in the next step becomes unstable. The effect on prediction performance is small. In this case, the difference in prediction performance before and after removing highly correlated variables was under 2 %. Prediction holds with fewer variables, and interpretation and the later optimization become easier to that extent.

### Contribution analysis — finding variables that affect thickness

How much each variable contributes to the thickness prediction is ranked by the mean magnitude of its SHAP value. In the model given both process data and meniscus features, pump speed ranked highest; in the model given meniscus features only, the angle of the downstream meniscus ranked highest. In both models, downstream features took the upper ranks.

This result, obtained from the data, agrees with the process principle. Pump speed is the flow rate, and flow rate sets wet film thickness. The downstream meniscus is where the coated film leaves the die, and its curvature is tied to film thickness.

## Building the models

XGBoost was used as the prediction algorithm. The data was split at random into 80% for training and 20% for testing. Three models with different input compositions were compared.

| Composition | Input | Test error (MAPE) |
|---|---|---|
| Integrated model | Process data + meniscus features | 1.42 % |
| Meniscus-only model | Meniscus features | 1.72 % |
| Sequential model | Process data → predicted meniscus features → predicted thickness | About 6 % |

Meniscus features alone gave an error close to that of the integrated model. The balance of flow rate, speed and gap is already contained in the shape. The sequential model has a larger error because the errors of two models accumulate, but it runs from process conditions through to thickness and so becomes the basis of the next step.

## From target thickness to control variables

Reversing the direction of prediction gives a recommendation. Given the thickness to be reached, the value of a process variable that can be changed (a control variable) is calculated by optimization. The control variable used to adjust thickness is mainly the flow rate.

{% include theme/solution-diagram.html name="coating-loop" %}

On screen, the control variable to be recommended is selected and the target thickness is entered. The remaining process values are retrieved from the database. The result shows the recommended value together with the expected difference from the target.

The variable selection matters again here. The fewer variables an optimization handles, the less likely it is to settle in a local minimum. The thickness prediction model is not given every meniscus feature, only those selected by contribution.

## What remains

- The meniscus takes many shapes depending on conditions. Predicting from images alone requires training on a wider range of shapes
- Coating thickness can vary with the material and composition of the coating liquid. This information needs to be added to the input variables for performance to hold with other materials
- One side camera observes a single cross-section. Where the thickness distribution across the web matters, cameras are added or other measurements are combined

## Applying this to other processes

The structure of this case is not limited to coating. The same order applies wherever measurement results arrive later than the process, or wherever the state of the process appears in images first: decide what to collect from the process principle, collect it without reducing it, align it in time, select the variables by analysis, then build the model.

Collection and storage, feature extraction and model execution are configured as workflows in [TSLoom](/services/tsloom/). Virtual metrology for processes where measurement is delayed is covered in [Anomaly Detection & Forecasting](/projects/anomaly-forecasting/), and judging a continuous process by segments in [Solutions by Process Type](/projects/process-types/).

Tell us the type of process and the data you currently collect, and we will propose a configuration that fits. [Contact us](/contact/)
