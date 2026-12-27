---
title: "DeepVi"
description: "Industrial vision platform — from judgment to interpretation"
date: 2019-10-03
weight: 2
header_transparent: false
fa_icon: false
icon: "assets/images/icons/deepvi-icon.svg"
thumbnail: "/assets/images/gen/services/deepvi-thumb.webp"
image: "/assets/images/gen/services/deepvi-hero.webp"

hero:
  enabled: true
  heading: "DeepVi"
  sub_heading: "From judgment to interpretation — an industrial vision platform where measurement and AI work in one place"
  text_color: "#ffffff"
  background_color: ""
  background_gradient: true
  background_image_blend_mode: false # "overlay", "multiply", "screen"
  background_image: "/assets/images/gen/services/deepvi-hero.webp"
  fullscreen_mobile: false
  fullscreen_desktop: false
  height: 660px
  buttons:
    enabled: true
    list:
      - text: "Try DeepVi Beta"
        url: "https://www.deepvi.app/?utm_source=vcanus_home&utm_medium=product_hero"
        external: true
        fa_icon: false
        size: large
        outline: false
        style: "light"
---

**DeepVi** takes you from camera acquisition through to the verdict, and lets you **start on the floor right away**. Classification, detection and segmentation come with **a training setup already in place** — load your data and go — and dimensional measurement sits on the same screen. **It doesn't stop at a verdict** — reading what is visible as attributes and checking it against written conditions happens in the same platform. Six stages, from image collection through keeping the model right, run inside one product.

<img src="/assets/images/gen/services/deepvi-overview.svg" alt="DeepVi at a glance — three ways to analyze images, six stages, keeping the model right" style="display:block; width:100%; height:auto; max-width:1100px; margin:1.5rem auto; border-radius:10px;">

## What goes wrong today

- **People** — the ones who know the inspection criteria best are on the floor, yet the model gets outsourced.
- **Data** — training needs defect samples. Defects are rare, and a new part has none on file.
- **Time** — accuracy falls off as equipment and parts change. Knowing when to retrain is hard.
- **Measurement off to one side** — gauges and AI inspection are separate systems, so someone reconciles the two by hand.

## Three ways to analyze an image

What differs is **what the verdict rests on** — a reference image, a trained model, or a vision-language model. DeepVi has all three, and you **pick and combine them to suit the part and the process.**

### 1. Reference-image based — a good part is the standard

Judged against a **reference image of a good part**. **Measurement, alignment and anomaly detection** belong here.

- **Camera calibration** — shoot the target, enter the spec, pass the quality check, get the calibration. Pixels become real dimensions. It has to pass the quality check before you can use it. Kept as versions, with one designated for the floor
- **Align** — position and rotation corrected against fiducials. **How far off it sits comes out as a number**, and every test image has to clear the threshold to pass. Areas that interfere with alignment, such as text or glare, are marked as exclusions
- **Inspection tools** — distance, angle, radius and template-region measurements, judged OK/NG against a nominal with upper and lower limits. The nominal is taken from the reference image or entered directly
- **Code reading** — DataMatrix, QR and barcodes in the same place
- **Recipes** — measurement setups kept as versions. A recipe counts as verified once it passes pre-validation across the board

- **Anomaly detection** — **starts from good images alone.** No collecting defect samples
- **Area-based judgment** — defect area and location are gathered and judged as a ratio against an allowed area. The same tolerance idea as measurement
- **Together with alignment** — one workflow aligns first and then looks for anomalies, so a part that sits crooked is still judged against the same standard
<div style="display:flex; gap:1rem; flex-wrap:wrap; justify-content:center; align-items:flex-start; margin:1.5rem auto; max-width:780px;">
<img src="/assets/images/gen/services/deepvi-inspection.jpg" alt="Inspection recipe — each measurement has a nominal and a tolerance, judged OK/NG" style="flex:1 1 300px; max-width:380px; height:auto; margin:0; border-radius:8px;">
<img src="/assets/images/gen/services/deepvi-anomaly.jpg" alt="Anomaly detection — every part judged against an allowed area" style="flex:1 1 300px; max-width:380px; height:auto; margin:0; border-radius:8px;">
</div>

### 2. Learned models — trained on your own data

Judged by **a model trained on data from your floor**. **Classification, detection and segmentation** belong here.

- **Start now, change it as you go** — classification, detection and segmentation come with **a training setup already in place.** Pick a dataset and it runs; epochs, batch size, learning rate and early stopping are adjusted on screen. The setup itself is rearranged **in the workflow, without touching code** — add or swap nodes to build it differently.

<div style="display:flex; gap:1rem; flex-wrap:wrap; justify-content:center; align-items:flex-start; margin:1.5rem auto; max-width:780px;">
<img src="/assets/images/gen/services/deepvi-training.jpg" alt="Training — epochs, batch size, learning rate and early stopping adjusted on screen over a ready setup" style="flex:1 1 300px; max-width:380px; height:auto; margin:0; border-radius:8px;">
<img src="/assets/images/gen/services/deepvi-models.jpg" alt="Model management — trained models accumulate in a list with version, dataset and state" style="flex:1 1 300px; max-width:380px; height:auto; margin:0; border-radius:8px;">
</div>
- **Classification, detection, segmentation** — tell what it is, find where it is, extract the boundary. Model families to match the job, with more being added

<div style="display:flex; gap:1rem; flex-wrap:wrap; justify-content:center; align-items:flex-start; margin:1.5rem auto; max-width:780px;">
<img src="/assets/images/gen/services/deepvi-detection.jpg" alt="Detection — targets found in the camera stream, with preprocessing, inference and postprocessing times recorded" style="flex:1 1 300px; max-width:380px; height:auto; margin:0; border-radius:8px;">
<img src="/assets/images/gen/services/deepvi-segmentation.jpg" alt="Segmentation — defect boundaries extracted, with confidence and processing time recorded" style="flex:1 1 300px; max-width:380px; height:auto; margin:0; border-radius:8px;">
</div>

### 3. Vision-language models — checked against conditions you wrote down

Nothing is trained here: a **vision-language model (VLM)** is called as it is. The models in part 2 are taught on your data; a vision-language model is **used without being taught**. It takes what is visible as a description and checks it against **the conditions you wrote down.**

- **Read out as attributes** — the vision-language model reads the image and breaks it into **the state of each part**. For a person: head, glasses, top, bottom, shoes, what they carry
- **It can sit on your floor** — whether it runs on your own servers or on an **external service** is decided at deployment. Keep it in-house and the footage never leaves the plant.
- **It doesn't slow inspection down** — interpretation is handled separately from inspection and does not block the inspection flow.
- **Absence as a condition** — "a person not wearing a hard hat" is written **as the condition itself**. Three kinds: must be present, must be absent, and what it looks like
- **Revision history** — conditions are saved and tracked. Change a condition and the check runs again against it

<img src="/assets/images/gen/services/deepvi-interpretation.svg" alt="Vision-language analysis — targets are found and tracked, a representative frame is chosen, read out as attributes, then checked against written conditions" style="display:block; width:100%; height:auto; max-width:980px; margin:1.5rem auto;">

> **Dividing the work** — a model is not used where a reference image does the job, and a written description is not asked to do a model's work. Known dimensions are guaranteed by measurement, unknown appearance is covered by anomaly detection, and conditions that exist only as words go to the vision-language model. Rather than forcing one method to do everything, **the fitting method is chosen** for each job.

## Six stages that close into a loop

| Stage | What it does |
|---|---|
| Storage | Bulk upload and folder management from the web. Datasets reference the originals, so adding more doesn't add storage |
| Dataset | Classification, detection and segmentation labeling in one tool. AI-assisted segmentation and auto-labeling, standard formats in and out |
| Training | Run, pause and resume per node, adjust parameters. Loss curves and evaluation metrics on one screen |
| Align · Inspection | The measurement setup from part 1 above |
| Inference | Judged from a camera stream or from files. Result, coordinates, timestamp and processing time are recorded and searchable |
| Review | Results examined and relabeled. Approvals, rejections with a reason, and discards all enter the history |

- Data corrected in review goes back into the dataset and is used for the next training run — **a loop where a bad call becomes better training data**
- The verdict (OK/NG, class, coordinates, anomaly score) drives **equipment control, data logging and alerts** as a condition in the workflow

<div style="display:flex; gap:1rem; flex-wrap:wrap; justify-content:center; align-items:flex-start; margin:1.5rem auto; max-width:780px;">
<img src="/assets/images/gen/services/deepvi-labeling.jpg" alt="Dataset — classification, detection and segmentation labeling in one tool, down to the points that form a boundary" style="flex:1 1 300px; max-width:380px; height:auto; margin:0; border-radius:8px;">
<img src="/assets/images/gen/services/deepvi-review.jpg" alt="Review — results examined and approved or rejected; what you correct becomes the next training data" style="flex:1 1 300px; max-width:380px; height:auto; margin:0; border-radius:8px;">
</div>

## The model keeps its own accuracy up

- **Scoring** — the model in production is scored continuously against reviewed results. Recall and precision are read **per class**, so a case where the overall figure looks fine but one defect type is being missed still shows.
- **Automatic retraining** — starts on its own once a stretch below the set threshold continues
- **Candidate comparison** — the result does not go straight into production; it becomes a candidate. It is **compared against the current model on the same images** and promoted only if it is better
- **Rollback watch** — watched after promotion too. If accuracy drops, it reverts to the previous model.
- **History** — every transition recorded with its time, trigger, result and reason
- **Manual control** — automatic promotion and retraining can each be stopped. Promotion behind an approval step is supported as well

<img src="/assets/images/gen/services/deepvi-monitoring.jpg" alt="Model monitoring — recall recovers across generations, with promotions and retraining left in the history" style="display:block; width:100%; height:auto; max-width:760px; margin:1.5rem auto; border-radius:8px;">

## Deployment and operations

- **Inference next to the machine, training at the center** — only the judging sits on the floor; training and model management stay on the server
- **On-premises, cloud, air-gapped** — installed entirely in-house so footage never leaves the plant
- **Permissions and history by role** — screen permissions split by role; approvals, rejections and model transitions kept as history
- **NPU acceleration** — an NPU on a dedicated inference edge box handles more cameras from the same hardware. The vision-language model used for interpretation is **spread across several NPUs** to bring the response forward.
- **Equipment integration** — the verdict goes straight to equipment control, data logging and alerts

## What changes

| Today | With DeepVi |
|---|---|
| AI inspection needs someone who can handle models | A training setup is already in place — load your data and start |
| Training waits until defect samples pile up | Starts from good images alone |
| Dimensional inspection and AI inspection sit apart | Both judged inside one workflow |
| A model degrades and the drop is hard to spot | Scored continuously in production against reviewed results |
| Retraining waits for someone to schedule it | Starts automatically once it falls below the threshold |
| Swapping a model is hard to undo | Compared on the same images, and reverted if it gets worse |
| Labeling, training and inspection scatter across tools | Six stages run inside one product |
| Someone transfers the verdict by hand | The verdict becomes equipment control, a record, an alert |
| Conditions written in words are checked by eye | Read out as attributes and checked automatically |
| Footage leaves the premises | Installed on a plant server and finished inside the plant |

## Where it fits

- **Semiconductor and display** — surface defects on chips and packages, bonding condition, lead-pin dimensions and flatness, point and line defects and foreign matter on panels
- **Electronics assembly** — board assembly inspection, connector pin inspection, solder condition
- **Machining and metalwork** — form and position measurement on machined parts, assembly verification
- **Industrial safety** — protective equipment checks, dress-code compliance
- **Smart farming and logistics** — growth quantification, item sorting, tracking, counting, line crossing and dwell detection

## Works with

- **[TSLoom](/services/tsloom/)** — equipment signals and process data together with visual judgment in one workflow. The basis for a verdict is kept alongside its process context.
- **[VURT-X](/services/vurtx/)** — detected coordinates carried through to robot motion.

## Next steps

We suggest starting with images you already have.

- **Cloud beta** — upload and run labeling, training and judgment as they are
- **On-site installation** — including air-gapped networks; let's talk

Tell us what you want to look at and on which machine, and we'll start by working out which of the three approaches fits.
