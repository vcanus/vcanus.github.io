---
title: "Robotics & Control"
description: "Robots and devices grouped into one cell and moved as one sequence — direct control, calibration by measurement, verification before the run"
date: 2027-01-02
weight: 4
header_transparent: false
client: ""

hero:
  enabled: true
  heading: "Robotics & Control"
  sub_heading: "Robots and devices grouped into one cell and moved as one sequence."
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

Robots, stages, lasers and measuring systems each have their own controller and their own program. We group them into one cell, move them as one sequence, and calibrate by measurement so the work lands where it was intended.

## What keeps happening on the floor

Each device has its own program. The work moves between the place where paths are generated, the place where the robot is driven, and the place where measurements are gathered.

When the product changes, positions that are already in the drawing are taught again. When equipment is newly composed, its operating software is built again.

The pose a robot reports and its actual pose differ. That difference pushes the whole of the measurement and the work in the same direction.

What posture the equipment is in, and what it is doing, can be confirmed only by going to the floor.

## How it is applied

### 1. Move the robot directly

Poses and paths are sent to the robot directly. A path composed on screen runs as it is, with no step of generating code and uploading it. Several moves are joined into one path and carried through without stopping between points, which suits work that has to follow a path steadily. The supported range depends on the robot model.

### 2. Group devices into a cell

Equipment is gathered into a single process. Equipment with its own controller is called as one step of a sequence, while modules that take poses and signals directly are moved by VURT-X. Machining, measuring and transfer fit inside one cycle.

![One sequence holding sorting, measuring and deburring sections](/assets/images/gen/services/vurtx-sequence.webp)

*One sequence holds several sections*

### 3. Calibrate the cell by measurement

The difference between the pose a robot reports and its actual pose is narrowed by measurement. The calibration stays with the cell and is used in later measurement and path computation.

### 4. Check on screen before the run

A sequence is verified in simulation and then run from the same screen. During the run, the state of the robots, equipment and sensors appears on screen as it is.

## Where it is applied

- **Machining and finishing** — work that follows a path, such as deburring, polishing and coating
- **Laser patterning** — work in which a robot carries a laser head along the form of the subject. Used for sintering metal ink and for removing material
- **Robot measurement** — RoboScan. A robot carries a measuring sensor and moves to the measuring pose. The robot is either fixed in place or mounted on a mobile robot that travels to the subject
- **Logistics and handling** — pick and place, packing, labeling, transfer
- **High-mix, low-volume** — production where the product changes often and paths are composed anew

Where the path has to come from the form of the subject, this is used together with [Form & Path](/projects/form-path/).

## Products involved

VURT-X handles cell composition and execution. Paths are generated from the form by ViaLoom and handed over, and robot measurement is handled by RoboScan. TSLoom joins where the data received during execution is to be accumulated and reviewed.

## Three things are ours to hold in this field

**The robot is moved directly**, so there is no step of generating code and uploading it. **Devices sit in one sequence**, so no one moves between programs. **The cell is calibrated by measurement**, so the gap between the pose a robot reports and its actual pose is narrowed.
