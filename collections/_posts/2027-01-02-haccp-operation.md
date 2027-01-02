---
layout: post
title: "Operating HACCP control with TSLoom"
date: 2027-01-02T00:00:00+09:00
authors: ["SG Lee"]
categories: ["Application"]
solutions: [process-types, anomaly-forecasting]
description: "How to tie work orders and HACCP records into one batch, follow the status by day, week and month, and act on deviations before they occur"
---

HACCP control succeeds or fails in the daily work that follows once the standards are set. Were all of today's batches within the standard? Did the process that deviated last week deviate again this week? What needs attention before next month's audit? These questions need immediate answers.

[HACCP control standards by food category](/blog/2027-01-02-haccp-standards/) covered how standards are prepared by process. This post covers how those standards are operated in TSLoom, in three steps: tie production and HACCP records together, follow the status by period, and on that basis know of deviations in advance.

## Tying production and HACCP records into one batch

When production results are in the MES and HACCP records are on check sheets, someone has to match the two whenever a deviation occurs. Which work order and which batch it was, which ingredients went in, and whether it has already shipped are each looked up separately.

In TSLoom, a batch is created when the work order is issued, and every record that follows is attached to that batch.

{% include theme/solution-diagram.html name="haccp-batch" %}

| Step | Production record | HACCP record |
|---|---|---|
| Work order | Product, quantity, equipment, operator | The process standards for the product are loaded |
| Ingredient input | Ingredient lot, input quantity | Receiving inspection result, storage temperature history |
| Heating and cooling | Start and end time, throughput | Core temperature and holding time, time to reach the cooling target |
| Foreign matter inspection | Accepted and rejected quantity | Test piece results, handling of rejects |
| Packaging and shipping | Packed quantity, destination | Only batches with completed judgment move on to shipping |

Plants already running an MES receive work orders and results from it, and HACCP judgments are returned to it by batch. Processes without an MES start with the work order and result functions of TSLoom.

Once records are tied by batch, tracing is done in one pass. Starting from an ingredient lot, the batches that used it and their destinations are found; starting from a shipped product, its heating temperature and operator are confirmed.

## The line sees the state now

The line screen places the critical control points on the process drawing and divides the state of each point into three.

- **Normal** — within the operating limit
- **Caution** — the operating limit has been reached. The person in charge checks the settings and acts
- **Deviation** — the critical limit has been exceeded. The batch is held and corrective action begins

Items to check and their times appear on the same screen. Checks made by people, such as measuring core temperature or passing test pieces through the metal detector, are notified at the scheduled time and marked as missed once it has passed. A missing record comes to light on the spot, not after the day is over.

## Following the status by day, week and month

The same records are read with a different question for each period. A day is the unit for deciding on shipment, a week for judging the state of the processes, and a month for judging the control system.

| Period | Question | Items | Decision |
|---|---|---|---|
| **Daily** | Can today's batches be shipped? | Judgment by batch, deviations and held batches, missed checks, pending signatures | Shipment approval, handling of held batches |
| **Weekly** | Which process is becoming unstable? | Deviations and cautions by process, trend of the margin, comparison by equipment and shift | Equipment checks, setting adjustment, operator training |
| **Monthly** | Is the control system working? | Causes and recurrence of deviations, completion of corrective actions, sensor calibration schedule, standard revision history | Standard revision, equipment investment, audit preparation |

The daily status is produced when production ends and is signed by the HACCP team leader. The weekly and monthly status gather those daily records, so the numbers never disagree. Selecting a single deviation in the monthly status leads down to the temperature curve and corrective action of that batch.

### Comparing processes by margin

Judged by the number of deviations alone, all processes without one look the same. To tell a process running close to its limit from one running with room to spare, the distance remaining to the critical limit is used.

> **Margin = (measured value − critical limit) ÷ (target value − critical limit)**

In a heating process with a target of 80 °C and a critical limit of 75 °C, a batch whose lowest temperature was 76 °C has a margin of 20%. It is not a deviation, but it is the process to check first. Chilled temperature, which is controlled by an upper limit, is calculated in the same way, so processes with different units are compared on one screen.

The **HACCP index** of the whole line is the lowest margin among its critical control points. An average would hide one process at risk behind the sound ones. With the lowest value, the day the index falls also shows which process to look at.

## A deviation closes only when the action is complete

When a deviation occurs, TSLoom proceeds in the following order.

1. **Set the scope** — the batches concerned are found from the moments the deviation began and ended, and held
2. **Notify the person in charge** — the corrective action procedure registered in the process standard is sent along
3. **Record the action** — reheating, disposal, equipment repair or other action is entered with its result
4. **Record the cause** — the cause is classified as equipment, setting, ingredient or work method. It is used for the recurrence analysis in the monthly status
5. **Approve and close** — when the HACCP team leader approves with an electronic signature, the batch is released or its disposal confirmed

A deviation that has not been closed keeps appearing in the daily status. No action is forgotten.

## Knowing of deviations in advance

Once records and status are in place, the accumulated data becomes the material for prediction. The purpose of prediction is to secure time to act.

{% include theme/solution-diagram.html name="haccp-margin" %}

| Subject | Data used | Known in advance | Action |
|---|---|---|---|
| **Core temperature in heating** | Equipment temperature, load, product temperature at input, heating time | Whether this batch will reach the required temperature and time | Extend heating, adjust the load |
| **Time to reach the cooling target** | Temperature curve at the start of cooling, cooling water temperature, load | Whether the target temperature will be reached within the set time | Spread the load, change cooling conditions |
| **Chilling and freezing equipment** | Room temperature, compressor current and duty cycle, defrost history | Signs of equipment trouble that appear before the temperature rises | Check the equipment, move the product |
| **Washing and filtration** | Flow rate, pressure difference, amount processed | When the filter and wash water need replacement | Replace at a planned time |

- **Core temperature is estimated by virtual metrology.** Core temperature is measured at only a few points per batch. The core temperature of the remaining product is estimated from equipment data, and compared with measurements as they arrive to correct the model. Judgment against the critical limit is made on measurements; the estimate is used to bring the moment of action forward
- **Cooling is judged while it is under way.** If an overrun is discovered after cooling has finished, there is no way to recover the product. With the arrival time predicted from the early temperature curve, conditions are changed in the time that remains
- **Equipment is learned from its normal state.** Training uses data from normal operation, without collecting failure cases, and movement that differs from usual is found. Defrosting and door opening are separated as operating modes, so a normal rise in temperature is not judged as an anomaly

Predictions are part of the status as well. Batches acted on by prediction, the measurements that followed and the difference between the two are reviewed together in the weekly status.

## Starting from control, extending to prediction

| Stage | What is configured | What changes |
|---|---|---|
| **1. Records** | Connect sensors at the CCPs, register process standards, link work orders and batches | Check sheets become automatic records |
| **2. Status** | Line screen, daily, weekly and monthly status, deviation and corrective action management | Shipment decisions and audit preparation are done by retrieval |
| **3. Prediction** | Core temperature estimation, cooling prediction, equipment anomaly detection | Action after a deviation becomes action before it |

The three stages are built on the same workflow. The sensors and batch records connected in stage 1 are used as they are by the status in stage 2 and the prediction in stage 3.

Collection, judgment, status and records are configured in [TSLoom](/services/tsloom/). Prediction and equipment anomaly detection are covered in [Anomaly Detection & Forecasting](/projects/anomaly-forecasting/), and the handling of batches and work orders in [Solutions by Process Type](/projects/process-types/).

Tell us about your current check sheets and the MES you use, and we will propose a configuration starting from stage 1. [Contact us](/contact/)
