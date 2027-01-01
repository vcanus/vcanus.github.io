---
layout: basic
title: "About"
date: 2018-11-28T15:15:34+10:00
header_transparent: false
permalink: "/about/"
description: "Turning Data into Intelligent Solutions"
image: "/assets/images/gen/content/content-5.webp"

hero:
  enabled: false
  heading: "About VCANUS"
  sub_heading: "Turning Data into Intelligent Solutions"
  background_image: false
  background_image_blend_mode: false
  full_height_mobile: false
  buttons:
    enabled: false
    list:
      - text: "Buy Now"
        url: "https://www.zerostatic.io/theme/jekyll-advance/"
        external: true
        fa_icon: false
        size: large
# 본문 첫 문단을 큰 글씨로
lead_paragraph: true

# 연혁 노선 — 기록은 _data/history.yml
history:
  enabled: true
  heading: "History"

# 연혁 아래의 작은 링크 (눈에 띄지 않게 한 줄)
related:
  text: "Message from the CEO"
  url: "/team/"

# 끝의 문의 띠 (버튼 글자는 i18n.yml 의 ui.contact)
outro:
  heading: "From concept to reality, we build intelligent solutions together with you."
  button_url: "/contact/"
---

VCANUS develops products in which data collection, preprocessing, judgment and equipment control are provided as nodes. The required functions are selected and connected, and the result runs on site as assembled; when the scope is widened, the original configuration does not have to be redesigned.


## Core Capabilities

Our capabilities are organized by what each product handles.

### 1. Time Series — From Collection to Judgment
- **High-resolution data collection and processing**: Signals from PLCs, CNCs, DAQ devices, robots and measuring instruments are received as they are, without aggregation. A single PC-class machine processes and analyzes 32 channels of 20 kHz data in real time, and ingests 700,000 points per second or more. ([TSLoom](/services/tsloom/))
- **Prediction and diagnosis**: Anomalies are detected by learning the normal state alone, and results are predicted in advance for processes in which measurement is delayed. The basis for each judgment is preserved on record.
- **Model operation**: The performance of models in operation is evaluated continuously, and only a version that has passed comparative verification becomes a candidate for replacement.

### 2. Images — From Judgment to Interpretation
- **Measurement, alignment and anomaly detection**: Judgment is made against images of conforming parts, so inspection can begin before defect samples have been accumulated. ([DeepVi](/services/deepvi/))
- **Classification, detection and segmentation**: Models are trained on site data, and the training configuration is changed in the workflow without modifying code.
- **Vision-language models**: Without additional training, an image is received as a description and compared with conditions defined in advance.

### 3. Shape and Motion — From Measurement to Control
- **Path generation**: Machining paths and measurement paths are generated from the design geometry and verified on screen before production. ([ViaLoom](/services/vialoom/))
- **Shape generation and comparison**: A 3D shape is generated from measured points, and its deviation from the design is calculated.
- **Integrated cell control**: Robots, measuring instruments and motion devices are controlled directly from a 3D view, and unit motions are combined into a single sequence. ([VURT-X](/services/vurtx/))
- **Real-time digital twin**: The state of equipment and sensors is displayed in real time, and sequences are verified by simulation before they are executed.

### 4. Measurement and Inspection Equipment
- **3D shape measurement**: High-density 3D digitization with ZEISS ATOS optical scanners and 3D profile sensors.
- **3D displacement and strain measurement**: Full-field 3D displacement and strain measurement with ZEISS ARAMIS.
- **In-situ shape inspection**: Robot- and AMR-based measurement directly on the production floor, with data stitching and registration to inspect the full shape of large objects. (RoboScan)
- **High-speed image processing**: High-speed image processing with FPGA-based frame grabbers (Gidel).


## Why VCANUS
- **Functions already in place are combined**: Functions from collection through control are prepared as nodes; they are selected and connected rather than developed anew.
- **The configuration holds as the scope widens**: Whether the work begins with a single machine or extends to several plants, the original configuration is not redesigned.
- **AI is optional**: Operation is possible on rules alone, and AI can be added where it is needed.
- **People decide, and the basis is recorded**: The criteria applied, the values at that moment and the history of actions are preserved together.
- **We add to the existing framework**: Our products connect bidirectionally with systems already in operation and extend their functions.
- **Proven expertise**: Our products are deployed and in operation in manufacturing, robotics and industrial automation.


## Products

Each of the four products can be used on its own, or together with the others.

| Product | Description | What it handles |
|---|---|---|
| [TSLoom](/services/tsloom/) | Industrial workflow platform | Time series — equipment signals and process data |
| [DeepVi](/services/deepvi/) | Industrial vision platform | Images — measurement, inspection, interpretation |
| [VURT-X](/services/vurtx/) | Integrated manufacturing cell control platform | Motion — robots, measuring instruments, motion devices |
| [ViaLoom](/services/vialoom/) | Integrated machining and measurement CAM platform | Shape — machining paths and measurement paths |


## Beyond Manufacturing

The structure of the products is not bound to a particular industry. It is applied in the same manner in the following fields.
- **Aviation and flight data**: Using public flight data, we have built an example that receives aircraft positions in real time and diagnoses route deviation and abnormal states.
- **Safety and security monitoring**: Conditions such as missing protective equipment, intrusion and loitering are judged from video and recorded, and the same structure serves security monitoring.
- **Medical imaging**: Detection, classification and segmentation are applied to the analysis of medical images.
