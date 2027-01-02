---
layout: post
title: "HACCP control standards by food category"
date: 2027-01-02T00:00:00+09:00
authors: ["SG Lee"]
categories: ["Application"]
solutions: [process-types, inspection-assessment]
description: "Foods differ, but the processes to be controlled repeat — how standards are prepared by process, confirmed for each product and operated in TSLoom"
---

HACCP control in a food plant begins with setting standards. For each product, hazards are analyzed, critical control points (CCPs) are determined, and critical limits, monitoring methods and corrective actions are documented. Every time a product is added, this work starts again from the beginning.

VCANUS prepares standards by **process**, not by product. There may be dozens of products, but the processes that become critical control points repeat. Standards are prepared for each process in advance, the processes that match a product are chosen and their standards confirmed, and those standards are then operated in TSLoom as they are.

## Different products pass through the same processes

Ready-to-eat meals, salads and milk are entirely different products. Seen by their critical control points, however, they pass through the same places.

{% include theme/solution-diagram.html name="haccp-lines" %}

The processes that typically become critical control points in each food category are as follows.

| Food category | Processes that become CCPs | Focus of control |
|---|---|---|
| Ready-to-eat and ready-to-cook foods | Washing and sanitizing, heating, metal detection | Heating temperature and time, chilled temperature afterward |
| Retort foods | Sterilization, metal detection | Product core temperature and holding time |
| Frozen foods | Washing, heating, quick freezing, metal detection | Heating conditions and freezing temperature |
| Ham and sausage | Heat pasteurization, smoking, metal detection | Product core temperature and holding time |
| Milk and fermented milk | Pasteurization, filtration | Pasteurization temperature and time, cooling immediately afterward |
| Fruit and vegetable beverages | Washing and sanitizing, pasteurization, filtration | Pasteurization conditions and the state of the filter |
| Kimchi and pickled foods | Washing, metal detection | Washing time and replacement of wash water |
| Noodles, rice cakes and bread | Steaming or baking, drying, metal detection | Heating and drying conditions |
| Tofu | Washing, heat pasteurization, metal detection | Heating temperature and time |

Within one category, critical control points still vary with the manufacturing method. The final decision comes from the process flow diagram and hazard analysis of the plant itself. The table above is where that analysis begins.

## Processes fall into four groups

Processes are divided into four groups by the nature of the values they control. Within a group, the methods of collection and judgment are the same.

| Group | Processes | Control items | Collection and judgment |
|---|---|---|---|
| Temperature and time | Heating, pasteurization, sterilization, steaming, baking | Product core temperature, holding time | Temperature is collected continuously, and the time held at or above the reference temperature is calculated |
| Washing and sanitizing | Washing, sanitizing, rinsing | Time, flow rate, sanitizer concentration, water replacement interval | Flow rate and concentration are collected continuously, and the replacement point is calculated from the amount processed |
| Foreign matter | Metal detection, X-ray, filtration, magnets | Detection sensitivity, filter condition, magnetic strength | Test piece results and reject operation are checked, and the pressure difference across the filter is collected |
| Storage temperature | Cooling, chilling, freezing, quick freezing | Product temperature, room temperature, time to reach target | Temperature is collected continuously, and judged with defrosting and door opening told apart |

## Critical limits start from the food code

Critical limits are set within the range that satisfies the legal standard. For plants in Korea, that standard is the Korean Food Code, the standards and specifications for foods issued by the Ministry of Food and Drug Safety. Its values are registered in the process standards first.

| Subject | Korean Food Code |
|---|---|
| Pasteurized products | Core temperature of 63 °C or higher for 30 minutes, or equivalent effect or better |
| Sterilized products | After sealing, core temperature of 120 °C or higher for 4 minutes or longer, or equivalent effect or better |
| Pasteurization of dairy products | 63–65 °C for 30 min, 72–75 °C for 15–20 s, 130–150 °C for 0.5–5 s |
| Cooling of dairy products after pasteurization | Immediately to 10 °C or lower |
| Chilled and frozen products | Chilled 0–10 °C, frozen -18 °C or lower |
| Chilled meat and processed meat | -2–10 °C; ground meat, poultry and ground meat products -2–5 °C |
| Chilled fresh-cut foods (salads) | 0–5 °C |
| Metallic foreign matter | None of 2 mm or larger; iron powder below 10.0 mg/kg |

The critical limit of a product is confirmed by testing on top of these values. For a heating process, the position in the equipment where temperature rises last is located, and the conditions under which the product core at that position reaches the standard become the equipment settings. When product size or load changes, these conditions are confirmed again.

## One standard is one complete set

A process standard is not a single number but a set of six items. For a heating process, the set is as follows.

| Item | Standard for the heating process |
|---|---|
| Hazard | Pathogenic microorganisms surviving because heating temperature or time is insufficient |
| Critical limit | Product core temperature and holding time |
| Operating limit | A line placed inside the critical limit. Action is taken here first |
| Monitoring | Equipment temperature collected continuously; product core temperature measured for each batch |
| Corrective action | Hold the batch, decide on reheating or disposal, confirm the cause, sign-off by the person in charge |
| Verification | Calibration of temperature sensors, comparison of measured core temperature with records, microbiological testing of the product |

Keeping an **operating limit** separate from the critical limit matters. Once the critical limit is exceeded, the product has to be held. When action is taken at the operating limit, the product remains normal.

The monitoring interval changes as well. A plant run on check sheets writes down the temperature at the start and end of work, and once or twice in between. When equipment temperature is collected continuously, all the time in between is recorded too, and the moments a deviation began and ended are clear. Those moments determine which products are held.

## Operating the standards in TSLoom

{% include theme/solution-diagram.html name="haccp-standard" %}

1. **Choose the processes** — the prepared process standards are chosen to match the product's process flow. Control items, collection methods and corrective action procedures are configured together
2. **Confirm with the product's values** — the critical and operating limits confirmed by testing are entered. Who set them, when and on what basis stays with the standard
3. **Connect to the line** — thermometers, flow meters, metal detectors and refrigeration controllers are connected through collection nodes. Judgment follows the registered standards
4. **Act on deviations** — when an operating limit is reached, the person in charge is notified; when a critical limit is exceeded, the batch is put on hold. The corrective action and the electronic signature stay in the history of that batch
5. **Verify from the records** — the number of deviations and the margin to the operating limit are gathered for each process. Processes whose margin is shrinking are checked first, and the standards are revised from the result

When a product is added, only steps 1 and 2 are carried out. Collection, judgment, screens and records are already in place.

## Records are made while the line runs

Korea's HACCP notification requires control records to carry the date and time, the name of the person and a signature, and to be kept for two years. Electronic records are accepted when their identity is assured. Plants that collect and manage CCP records automatically register under Smart HACCP and receive preferential treatment in assessment.

In TSLoom, the collected values, judgments, actions and signatures are linked by batch. Audit material is not written separately; it is retrieved by period, product and process, and submitted.

## Extending to the whole food plant

Once the process standards are in place, the following are added on the same foundation.

- **Packaging and label inspection** — seal condition, foreign matter and use-by date printing are checked by image inspection in [DeepVi](/services/deepvi/), and the results are recorded in the history of the same batch
- **Prediction of deviations** — the progress of heating and cooling is used to judge in advance whether the standard will be reached. It is covered, together with daily, weekly and monthly status, in [Operating HACCP control with TSLoom](/blog/2027-01-02-haccp-operation/)
- **Linking batch and continuous processes** — the section where batch-heated product moves into continuous cooling and packaging is linked as described in [Solutions by Process Type](/projects/process-types/)

Everything from collection to judgment and records is configured in [TSLoom](/services/tsloom/) alone.

Tell us the products you make and your current critical control points, and we will propose a configuration that starts from the process standards. [Contact us](/contact/)
