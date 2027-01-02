---
title: "Form & Path"
description: "Measure the form and generate the path from it — for parts with no drawing and forms that differ piece by piece"
date: 2026-12-31
weight: 3
header_transparent: false
client: ""

hero:
  enabled: true
  heading: "Form & Path"
  sub_heading: "Measure the form and generate the path from it."
  text_color: "#ffffff"
  background_color: ""
  background_gradient: false
  background_image: false
  background_image_blend_mode: false
  fullscreen_mobile: false
  fullscreen_desktop: false
  height: "600px"
  buttons:
    enabled: false
---

Where a design drawing exists and the form is consistent, the path can be prepared in advance. The difficulty is a subject with no drawing, or a form that differs piece by piece. We measure what is in front of us, generate the path from that form, and hand it to a robot or to equipment.

## What keeps happening on the floor

With no drawing, or a form that differs piece by piece, the path cannot be prepared in advance. Repair and remanufacturing subjects, and parts that have passed through a manual process, are like this.

Measurement lives in the measuring tool and paths live in the path tool. Moving the measurement into a path takes the engineer's hand, and that step repeats on the next part.

Whether a path can actually be carried out is discovered in front of the equipment. Sections where the tool gouges the design surface, or poses the robot cannot reach, are hard to find beforehand.

{% include theme/solution-diagram.html name="form-path-flow" %}
## How it is applied

### 1. Measure the form

The present form is captured by a 3D measuring system, a robot-mounted sensor, or a laser scanner. With the sensor on a robot, the subject does not have to be brought to the measuring system — the sensor moves — so large parts and fixed subjects come within range.

### 2. Build a form from the measured points

A 3D form is built from the points the sensor collected. Where an original design exists, the deviation from it is computed alongside, showing where and by how much. Where there is no design, the measurement alone becomes the form.

### 3. Generate the path

Machining paths and measuring paths are generated on that form. Multi-axis orientation, where the tool has to be tilted, is handled, and the material being cut away is checked on screen before production.

### 4. Hand it to a robot or to equipment

A tool on the robot follows the path as it is, or the path is exported as G-code. Cutting, printing and dispensing equipment receive it in the same form, so it passes straight through.

{% include theme/solution-diagram.html name="measure-to-path" %}
## Going further

### Check on screen before production

The material being cut away along the path is checked in advance. Sections where the tool gouges the design surface, where it meets an obstacle, or poses the robot cannot reach are found before production.

### Measuring paths come from the same form

A path is generated on the surface to be measured, and the direction and spacing of the sensor are set to suit the sensor type. Where the sensor is mounted on a robot or multi-axis equipment, that pose is computed as well.

## Where it is applied

- **Repair and remanufacturing** — subjects with no drawing, or whose form has changed in service
- **Cutting** — roughing through finishing, including multi-axis work where the tool is tilted
- **Printing and dispensing** — work that builds up or applies material along the form
- **Measurement** — work that moves a sensor along the surface to be measured

## Products involved

ViaLoom handles form generation and path generation. Geometric measurement is handled by RoboScan, and VURT-X takes over carrying the path out. How robots and devices are moved together is covered in [Robotics & Control](/projects/robotics-control/).

## Three things are ours to hold in this field

**We developed the engine ourselves**, so the path comes straight out of the measurement. **The four stages sit on one work tree**, so no one carries work between them. **It is checked before production**, so the equipment is not where you first find out.
