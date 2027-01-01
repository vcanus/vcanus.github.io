---
title: "Anomaly Detection & Forecasting"
description: "See changes in equipment and quality in the data first — ingestion resolution, replaceable algorithms, and a recorded basis for every judgment"
date: 2026-12-31
weight: 1
header_transparent: false
thumbnail: "/assets/images/gen/solutions/thumb-anomaly-forecasting.svg"
image: "/assets/images/gen/solutions/hero-anomaly-forecasting.svg"
client: ""

hero:
  enabled: true
  heading: "Anomaly Detection & Forecasting"
  sub_heading: "See changes in equipment and quality in the data first."
  text_color: "#ffffff"
  background_color: ""
  background_gradient: false
  background_image: "/assets/images/gen/solutions/hero-anomaly-forecasting.svg"
  background_image_blend_mode: false
  fullscreen_mobile: false
  fullscreen_desktop: false
  height: "600px"
  buttons:
    enabled: false
---

You are most likely already accumulating data. The difficulty is that the accumulated data does not reveal the change. We ingest what the equipment emits without aggregating it, compose algorithms so they can be replaced, and attach a basis to every result so the responsible engineer can decide.

## What keeps happening on the floor

Equipment already emits dense data. When the receiving side cannot keep up, the interval is widened or the values are aggregated before storage — and the change that occurred in between never reaches the record. Later, when the cause has to be established, there is nothing left to analyze.

Setting a threshold requires data to accumulate first. New products and newly installed equipment stay outside monitoring until a baseline exists.

Existing tools are built around thresholds and rules, so applying a new method means replacing the whole tool.

Root-cause analysis produces contribution figures, but what a variable physically is and which equipment it belongs to is interpreted by the engineer. That interpretation is scattered across documents and does not reach a successor.

![Ingest without reduction and the change remains](/assets/images/gen/solutions/tsloom-resolution.svg)

## How it is applied

### 1. Ingest without reduction

What the equipment emits is stored as it arrives and displayed on screen immediately. **A single PC-class machine takes in more than 700,000 points per second**, so there is no reason to widen the interval or aggregate. The raw waveform is retained, which makes later re-analysis possible.

### 2. Replace the algorithm

Anomaly detection that starts from normal intervals alone, models that forecast the next interval, and virtual metrology for processes where measurement lags — all composed from nodes. Changing the method does not mean changing the product. Equipment condition and quality indicators are handled together on the same screen.

### 3. Attach a basis

Which rule was violated at which value, and how the other variables stood at that moment, are recorded together. Results are explained in sentences, with how to verify them and what action to consider.

### 4. The engineer decides

Alerts are received, criteria are adjusted, work orders are issued in bulk. On what basis, by whom, and what action was taken remains as history and carries through to the report.

## It complements the analysis you already run

| Already in operation | Limit | What we add |
|---|---|---|
| FDC | Throughput limits force aggregation before storage, so the change in between is lost | **Resolution** — what the equipment emits is stored unaggregated. Starts without a pre-built threshold |
| PdM | Built around thresholds and rules, so the algorithm is hard to replace | **Algorithms** — swap a node to apply a current method. Equipment and quality at the same time |
| RCA | Contribution figures only. What a variable is and where it belongs is interpreted by the engineer | **Interpretation** — an AI service that knows the structure explains in sentences and gives verification steps. The basis stays in a registry and a history |

We add three things: resolution, algorithms, interpretation. Where a dedicated tool goes deeper in its own domain, that stays as it is and this builds on top of it.

## Going further

### Virtual metrology

In processes where metrology results arrive hours later, process data estimates the measured value and fills that interval. A decision can be made without waiting for the result.

![While metrology results are pending, process data estimates the value and fills the interval](/assets/images/gen/solutions/tsloom-virtual-metrology.svg)

### Responding to model performance degradation

The judgments of a model in operation are evaluated continuously, compared against new candidates, and reverted to a previous version when performance declines. The workflow stays as it is; only the model version changes.

![Training, deployment, performance monitoring and version change in one cycle](/assets/images/gen/services/tsloom-edgeai.svg)

### The basis of a judgment remains

The applied rule and the value at that moment remain in a registry and a history, and carry through to the report. In processes that must answer an audit, the basis does not have to be reassembled.

### Results are explained in sentences

Beyond figures and graphs, what is abnormal and why, and how to verify it, is stated in sentences.

## Beyond manufacturing

Using public flight data, we built an example that receives aircraft positions in real time and diagnoses abnormal states. Coordinates arriving continuously are shown on a map and an altitude graph immediately.

![Live flight tracking board — tracks on a map, anomaly event list, altitude graph](/assets/images/gen/solutions/tsloom-flight-monitoring.webp)

Route deviation, altitude loss in a turn, excessive bank and erratic heading are judged by type, divided by severity, and queued as unreviewed. Intervals where data stopped or the source changed are kept separately as a data-quality type, so it is clear whether a judgment concerns the data or the subject.

![Anomaly event list — severity, type, category, review state](/assets/images/gen/solutions/flight-events-list.png)

*Queued as unreviewed, divided by type and severity*

Open one and the material behind the judgment is there: on which criterion, at which value, for how long. The engineer records the review as observation error, normal operation, or confirmed. The product does not decide in their place; it keeps the material for the decision and the history of that decision.

![The basis of the selected event and the review entry](/assets/images/gen/solutions/flight-events-detail.png)

*The basis of the judgment and the engineer's review stay in the same place*

Equipment data has the same structure. Equipment takes the place of the aircraft, and process anomaly types take the place of the event types. Because the raw data is retained, the same interval can be replayed and checked again — that is the same too.

## Products involved

TSLoom is the foundation. Where judgment has to come from images, DeepVi joins; where equipment has to move after detection, VURT-X does.

## Three things are ours to hold in this field

**From ingestion through to the report it runs as one flow**, so the gaps between stages are not filled with integration work. **Change comes from composition**, so changing the method does not mean changing the product. **A basis remains with every judgment**, so why it was judged that way can be checked afterwards.
