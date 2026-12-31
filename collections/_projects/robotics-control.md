---
title: "Robotics & Control"
description: "Measure the form, generate the path, carry it out — for parts with no drawing and forms that differ piece by piece"
date: 2026-12-31
weight: 3
header_transparent: false
thumbnail: "/assets/images/gen/solutions/thumb-robotics-control.svg"
image: "/assets/images/gen/solutions/hero-robotics-control.svg"
client: ""

hero:
  enabled: true
  heading: "Robotics & Control"
  sub_heading: "Measure the form, generate the path, carry it out."
  text_color: "#ffffff"
  background_color: ""
  background_gradient: false
  background_image: "/assets/images/gen/solutions/hero-robotics-control.svg"
  background_image_blend_mode: false
  fullscreen_mobile: false
  fullscreen_desktop: false
  height: "600px"
  buttons:
    enabled: false
---

Where a design drawing exists and the form is consistent, the path can be prepared in advance. The difficulty is a subject with no drawing, or a form that differs piece by piece. We measure what is in front of us, generate the path from that form, and either the robot carries it out or the path goes to machining equipment.

## What keeps happening on the floor

With no drawing, or a form that differs piece by piece, the path cannot be prepared in advance. Repair and remanufacturing subjects, and parts that have passed through a manual process, are like this.

Measurement lives in the measuring tool and paths live in the path tool. Moving the measurement into a path takes the engineer's hand, and that step repeats on the next part.

Whether a path can actually be carried out is discovered in front of the equipment. Sections where the tool gouges the design surface, or poses the robot cannot reach, are hard to find beforehand.

The pose a robot reports and its actual pose differ. That difference pushes the whole measurement in the same direction.

![Measure the form, generate the path, carry it out — four stages](/assets/images/gen/solutions/solution-robotics-flow.svg)

## How it is applied

### 1. Measure the form

The present form is captured by a 3D measuring system, a robot-mounted sensor, or a laser scanner. With the sensor on a robot, the subject does not have to be brought to the measuring system — the sensor moves — so large parts and fixed subjects come within range.

### 2. Build a form from the measured points

A 3D form is built from the points the sensor collected. Where an original design exists, the deviation from it is computed alongside, showing where and by how much. Where there is no design, the measurement alone becomes the form.

### 3. Generate the path

Machining paths and measuring paths are generated on that form. Multi-axis orientation, where the tool has to be tilted, is handled, and the material being cut away is checked on screen before production.

### 4. Carry it out, or hand it over

A tool on the robot carries it out directly, or the path is exported as G-code. A cutting machine and a DED machine receive it in the same form, so it passes straight through.

![From measured points to the path](/assets/images/gen/solutions/solution-measure-to-path.svg)

## Going further

### Group equipment into a cell

Equipment is gathered into a single process. Equipment with its own controller is called as one step of a sequence, while modules that take poses and signals directly are moved by VURT-X. Machining, measuring and transfer fit inside one cycle.

![One sequence holding sorting, measuring and deburring sections](/assets/images/gen/services/vurtx-sequence.webp)

*One sequence holds several sections*

### Calibrate the cell by measurement

The difference between the pose a robot reports and its actual pose is narrowed by measurement. The calibration stays with the cell and is used in later measurement and path computation.

### Check on screen before production

The material being cut away along the path is checked in advance. Sections where the tool gouges the design surface, where it meets an obstacle, or poses the robot cannot reach are found before production.

## Products involved

ViaLoom handles form generation and path generation; VURT-X handles cell composition and execution. Geometric measurement is handled by RoboScan250, and TSLoom joins where the data received during execution is to be accumulated and reviewed.

## Three things are ours to hold in this field

**We developed the engine ourselves**, so the path comes straight out of the measurement. **The four stages sit on one work tree**, so no one carries work between them. **It is checked before production**, so the equipment is not where you first find out.
