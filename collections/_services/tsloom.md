---
title: "TSLoom"
description: "An industrial workflow platform, built to run — assembled from field-proven nodes"
date: 2023-12-15
weight: 1
header_transparent: false
fa_icon: false
icon: "assets/images/icons/tsloom-icon.svg"
thumbnail: "/assets/images/gen/services/tsloom-thumb.webp"
image: "/assets/images/gen/services/tsloom-hero.webp"

hero:
  enabled: true
  heading: "TSLoom"
  sub_heading: "Acquisition to decision to keeping the models right — assembled from field-proven nodes, and run on the line"
  text_color: "#ffffff"
  background_color: ""
  background_gradient: true
  background_image_blend_mode: false
  background_image: "/assets/images/gen/services/tsloom-hero.webp"
  fullscreen_mobile: false
  fullscreen_desktop: false
  height: 660px
  buttons:
    enabled: false
    list:
      - text: "Buy Now"
        url: "https://www.zerostatic.io/theme/jekyll-advance/"
        external: true
        fa_icon: false
        size: large
        outline: false
        style: "primary"
---

**TSLoom gathers data from the factory floor, analyzes it, catches trouble before it surfaces, and turns the result into live views and inspection reports.** When a model goes stale, it notices and retrains.

You can build every piece of that from scratch. But connecting nodes that already run in production is faster, simpler, and gets it right more often.

**You don't buy a separate analytics tool and a separate dashboard tool.** Acquisition, decision, views and reports sit in one product, so adding a process means building in the same place.

![One canvas carries you from acquisition to inspection report](/assets/images/gen/services/tsloom-pipeline.svg)

---

## The problem on the floor — data piles up, decisions don't follow

Most plants get stuck at the same point. It breaks in **three places** — gathering the data, analyzing it, and getting the answer back to the floor.

| | |
|---|---|
| **The data** | Averaged and summarised on the way in, so whatever happened in between never reaches the record |
| **The analysis** | Every new process starts from a specification again, and a changed machine or product puts the tuning out. Even a tuned model loses accuracy over time |
| **The connection** | It doesn't reach the MES and FDC you already run, so someone carries the numbers across — and what the decision was based on isn't kept |

Where it breaks differs by plant — a smaller manufacturer has nobody to own it, a large one struggles to widen it process by process, and semiconductor and display need resolution and traceability.

---

## It doesn't stop at assembly — it runs the line

Tools that assemble workflows from nodes have been around for years. But those tools **hand you a model** and stop there; attaching it to the equipment, building the screens and keeping the records is still your job. What sets TSLoom apart is that **what you build becomes the operation.**

- **It all comes in one product** — no separate BI tool, no separate reporting tool to buy. Acquisition, decisions, screens and records live in the same product, with nothing to wire together
- **What you build goes live** — the workflow you validated on the canvas is the one that runs the line. There is no separate production copy
- **It takes a higher spec too** — vibration and acoustics come in at kHz as they are, and the variables the equipment emits are not averaged or summarized away. Decisions are made fast beside the machine rather than via the cloud, and it stays complete on an air-gapped network
- **Accuracy holds** — it finds the drift itself, retrains, measures against the version in use, and switches only when the new one is better

TSLoom takes **700,000 points per second** on a single PC-class machine — enough for **a dozen or so pieces of equipment.** Move to higher-spec equipment and the receiving side stays as it is, and **when you need more capacity, scale out across several machines.**

When acquisition, real-time processing, screens and records are bought separately and wired together, **every seam needs a person and every seam fails.** Inside one product there are no seams.

## Six things, inside one product, that follow from each other

> Assemble. Connect. Decide. Show. Keep the models right. Run it anywhere.

![Collection, analysis, decision, screens and records sit on one foundation](/assets/images/gen/services/tsloom-architecture.svg)

### 1. Workflow assembly

**Build it by connecting nodes. Let AI write the first draft.**

You lay out the path from acquisition to decision as nodes on a canvas. Those nodes already run in the field, so the work is **choosing and connecting** rather than building.

- Connect nodes on a canvas, from a library of field-proven nodes and a marketplace
- AI drafts the workflow for you — **optional** (needs a language model)
- Missing a node? Write and test one in the browser editor

![A TSLoom canvas holding an equipment condition analysis workflow](/assets/images/gen/services/tsloom-workflow-canvas.jpg)

### 2. Connectivity and data

**It reads from the equipment and talks to the systems you already run.**

PLCs, CNCs, motion controllers, robots, DAQ, vision cameras and metrology arrive the same way wherever they sit. Time-series ingest runs at **700,000 points a second or more on one PC-class machine** — raise the spec or add machines and it grows with them.

Outward, TSLoom connects both ways to the **FDC, EDS, VM, APC, MES and ERP** you already run, **extending what they do.** Prediction and judgment results leave the workflow as an HTTP service, so process control (APC) can take them and fold them into the recipe. Where your MES has not reached a process, a built-in MES layer covers that part alone.

![Equipment, devices and sensors arrive the same way wherever they sit](/assets/images/gen/services/tsloom-multisource.svg)

*On the scope of integration — those systems differ by product and by site, so **an integration node is built against your interface** and that work comes with the project. The scope of it is one node, and workflows already running are left alone.*

### 3. Prediction and diagnosis

**Know early. Say why.**

You don't need a library of past failures. The models **learn what normal looks like** and flag departures from it. Where the quality measurement won't come back for hours, they predict the result before it arrives.

- Anomaly detection — trains on normal data alone, scores continuously, adapts thresholds
- Operating events and timing — state transitions and elapsed time, for diagnosing the machine itself
- Process and quality prediction — the measured value predicted before it is measured (virtual metrology); ground truth folds back in to correct the next one
- Decision context — rule registry, decision history, asset structure, physical units
- Cause analysis — candidate causes **ranked**, each with a way to check it, then remediation guidance — **optional** (needs a language model)
- Combined decisions — time series and imagery judged together in one workflow

**You can start without adding a single sensor.** The process data and operating events your controllers already publish are enough to catch wear, clogging and leakage early — state transitions and elapsed time shift before the waveform does.

**It analyses in numbers and explains against the equipment.** The workflow nodes judge from the data; a language model is added to read that against the equipment and the physics. That turns into a sentence: "Dryer zone 3 ran 3.3 °C over its limit while line speed dropped, so dwell time rose 1.6×. Those two variables account for 70 % of the contribution to this run's thickness deviation. Longer dwell driving off more solvent is the first thing to suspect — check it against weight loss across the drying section. Try lowering zone 3 by 2 °C and see whether the next roll's deviation narrows, before you go back for the speed." — the contributions come from the nodes; reading them against the equipment and turning them into **a hypothesis with a way to check it** is the language model's job. It does not declare a cause. **Moving the machine is for people.**

The language model can sit on your own servers. Skip it and **the decision context is still there** — rules and history remain for people to read.

**Remaining useful life (RUL) runs on the same node structure — not "so many days left", but how urgently it needs attention.**

![Anomaly score and alarm threshold on one widget](/assets/images/gen/services/tsloom-dashboard.jpg)

*Not one number, but the grounds for it — threshold, operating mode, clustering.*

### 4. Composable views and reporting

**Views assemble the way workflows do. You won't need a separate BI tool.**

You aren't picking from a fixed set of widgets — **you compose the widget itself from primitives.** Drop measurement points onto a process drawing and bind data to them.

**Data binds straight to the workflow's output.** Nothing is moved or reshaped to get it onto a board.

- Real-time charts over large time-series, analysis charts by type
- Callout — compose widgets from primitives
- Edit report forms, show tolerances, export

![The Callout editor: measurement points placed on the process drawing at left, data and scene bound at right](/assets/images/gen/services/tsloom-callout-edit.jpg)

*Points go on the drawing at left and are bound to a table and a scene at right. Only dryer zone 3 is flagged.*

### 5. Model operations

**Still right six months from now.**

Accuracy decays. Machines are changed, materials are changed, seasons turn. TSLoom **notices the decay itself** and trains a fresh version. What it does not do is **put that version straight into production** — it runs on the same data as the live one first, and becomes a candidate only if it does better.

**Watch → notice → retrain → compare → swap → roll back.** The swap is automatic or on your engineer's approval, chosen per process. It is applied to the node already running, and **the workflow is not rebuilt.**

![Training through deployment, performance watch and version swap, as one cycle](/assets/images/gen/services/tsloom-edgeai.svg)

### 6. Deployment, operations and security

**From one machine to many plants — grown as far as you need.**

For a single machine or one line, **decisions, training, views and records all sit on one server.** When a decision has to be fast, **only the deciding moves out** to the equipment; grow further and both floor and centre grow.

Where the deciding sits is what sets the latency — **the data round trip is about 1 ms beside the equipment, a few ms on a floor server, tens of ms over the cloud** depending on the network (inference time is separate and varies by model). Where the process has to be kept up with, how close you put it decides whether it can be adopted at all.

**Growing never means rebuilding the workflow.** The workflow, the views and the access rules are the same in all three. Install every component on your own servers and run with no outbound connection, or run it in the cloud.

![You only choose where the same workflow runs](/assets/images/gen/services/tsloom-deployment.svg)

- Edge inference, training servers and operations servers deployed separately
- On-premises, cloud, or air-gapped operation

- Per-role page access, append-only audit history, access credentials kept scoped and time-bound
- Security packs — control network, plant IT logs, response tiers (observe, block, isolate)

![Role-based access control and audit logs](/assets/images/gen/services/tsloom-security.svg)

---

## Results you can verify yourself

These results come from public evaluation datasets. Anomaly detection exceeds the best reported challenge result. Field data belongs to the customer; we do not retain it, so those results are not published.

| Dataset | Result |
|---|---|
| **Anomaly detection** — DCASE 2020 Task 2 (fan) | Mean AUC **0.837** across machine IDs. Official baseline 0.658, best reported challenge result 0.823 |
| **Prediction** — public run-to-failure datasets (XJTU-SY, FEMTO) | Data from machines actually run to failure. **In most cases the sign appeared well before half the service life had elapsed** |

Every algorithm used in that validation **ships as a production node**, so we can reproduce the same result on your data.

---

## What changes

![The span between the first sign and failure is your time to act](/assets/images/gen/services/tsloom-earlywarning.svg)

| | Before | After |
|---|---|---|
| **The data** | Averaged and summarised on the way in | Full signal resolution — **700,000 points per second** |
| **Building it** | A development project per process, starting from a specification | Connect field-proven nodes; your own engineers can change it afterward |
| **Process anomalies** | Find the cause after the line has stopped | Catch the departure from normal early, and keep time to act |
| **Process outcomes** | Wait for the measurement before responding | Predict the result and adjust conditions ahead of it |
| **Cause analysis** | A hypothesis formed from numbers and charts | Equipment structure and physics are read, causes ranked with a way to check each |
| **Keeping models current** | Someone has to notice, and the swap is done by hand | Decay detected automatically, retraining follows, swap automatic or on approval |
| **Views and reports** | Buy an analysis tool, then develop the integration | Boards, widgets and inspection reports from the same platform |
| **Existing systems** | A new system collides with what you already run | It integrates with your existing systems and extends them (MES, FDC, EDS, VM, APC and the like) |
| **System topology** | A change in topology means building it again | Start on one machine and grow as far as you need — the workflow stays the same |

**Your existing analytics stay where they are.** FDC, VM, PdM and RCA are not torn out; what goes on top of them is **resolution, algorithms, interpretation and upkeep**.

---

## Where it's used

What a decision applies to differs by process — a lot of wafers, a single part, a single batch, or a stretch of something flowing. All four are handled.

| Process type | Unit of decision | Example |
|---|---|---|
| **Semiconductor and display** | Lot, wafer, die | Metrology is hours away, so thickness is predicted from chamber sensors alone and the next lot is corrected before it runs |
| **Discrete assembly** — automotive, electronics | Part, work order | Door panel measurement points sit on the drawing, are judged against tolerance, and print as a report |
| **Batch** — food, pharmaceutical, chemical | Batch, control plan | Control items are recorded per batch, and a deviation carries through to corrective action and a signature |
| **Continuous and roll-to-roll** — battery, materials | Roll, time interval | Electrode coating loading drifts toward the tolerance limit, so the die gap is adjusted before the next roll |

Whatever the process type, the same structure also carries **equipment health and prognostics**, **unified equipment and process data**, and **security monitoring**.

**Semiconductor and display** — equipment data acquisition (EDA) typically runs at ten to twenty thousand points per second; TSLoom ingests 700k on one PC-class machine. Lot splits and merges are kept as genealogy for walking a problem back, judgment happens on substrate coordinates and prints as a report, and when process control (APC) changes a condition on the strength of a prediction, that fact is kept in history that cannot be erased — the measurement, once it arrives, sits beside the prediction so it can be checked afterward. Records that matter carry an electronic signature, and where real metrology is used alongside, a calibration register is kept.

---

## Products that work with it

| | When you add it |
|---|---|
| **VURT-X** | The diagnosis has to move the equipment |
| **DeepVi** | The judgment is on images or video |

All three share **one sign-in, one set of permissions, one board.** Adding visual judgment to a time-series decision, or acting on it with the machine, takes no additional development. Taken together they form the **VCANUS Suite** — start with what you need and add the rest later without changing the setup.

---

## Next steps

You do not have to change everything. The workflow you prove on one process is the one that moves to the next.

| | | |
|---|---|---|
| **1** | **Fit review** | We work out together what each machine can give you, and how far the integration reaches |
| **2** | **Trial run** | On your own data, collection through to judgment — one full cycle, run as it is |
| **3** | **One process live** | The proven workflow goes into operation, and you widen it process by process |

To arrange a trial run — **sales@vcanus.com**

Architecture, integration scope, measured performance and validation are available as a separate document on request.
