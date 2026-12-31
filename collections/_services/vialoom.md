---
title: "ViaLoom"
description: "VCANUS Integrated Machining & Measurement CAM Platform"
date: 2026-12-31
weight: 4
header_transparent: false
fa_icon: false
icon: "assets/images/icons/vialoom-icon.svg"
thumbnail: "/assets/images/gen/services/vialoom-thumb.webp"
image: "/assets/images/gen/services/vialoom-hero.webp"

hero:
  enabled: true
  heading: "ViaLoom"
  sub_heading: "From Geometry to Path. From Measurement to Geometry."
  text_color: "#ffffff"
  background_color: ""
  background_gradient: true
  background_image_blend_mode: false
  background_image: "/assets/images/gen/services/vialoom-hero.webp"
  fullscreen_mobile: false
  fullscreen_desktop: false
  height: 660px
  buttons:
    enabled: false
    list: []
---
## ViaLoom — Integrated Machining & Measurement CAM Platform

**ViaLoom** generates machining paths and measurement paths from the design geometry, and computes geometry and deviation back from the measured points. Generating the path and carrying out the measurement sit inside one program.

---

## The work that keeps repeating

The machining path is written in CAM, the measurement in the metrology software, and the robot motion in yet another program. The same design model is prepared three times, and the coordinate system is aligned three times.

Comparing a measured result against the design is mostly done by hand. Collecting the measured points into a geometry, overlaying it on the original and computing where and by how much it deviates is repeated at every measurement.

Mounting a sensor on a robot makes the path harder to build. A sensor only returns values within its measuring range, and it has to face a defined direction relative to the surface. Which surfaces have to be passed, in what pose and how many times, to cover all of them differs with every geometry.

And before anything is actually machined or measured, it is hard to confirm whether the tool gouges the design surface or the robot arm touches a fixture.

---

## Six core capabilities

- **Machining Path Generation** — generates the cutting tool's path from the design geometry. From roughing through finishing, including the 5-axis poses where the tool has to be tilted. Laser machining paths sit on the same path structure
- **Measurement Path Generation** — generates the path from the surfaces to be measured, and sets the direction the sensor faces and the spacing to suit the sensing method. The sensor pose is computed from the surface normal, and where the sensor is mounted on a robot or a multi-axis machine, that pose is computed along with it
- **Simulation Verification** — the material being removed along the path is shown on screen. Sections where the tool gouges the design surface or meets an obstacle, and poses the robot cannot reach, are found before production
- **From Measurement to Geometry** — generates a three-dimensional geometry from the points collected by the sensor. Where the original design is available, the difference from it is computed as well, showing where and by how much the part deviates
- **Pose Determination** — computes unknown values back from the difference between the measured result and the design geometry: how the sensor is mounted, how the cell actually stands, or — with those known — the pose the measured object is in right now. Path computation takes these values as given, so values that differ from reality throw the whole measurement off with them
- **One Workspace** — machining and measurement are handled on the same screen and in the same work tree. Model import (STEP · IGES · STL · CATPart), coordinate system setup, and the tool and sensor libraries are common to both

---

## From geometry to path

The cutting path runs from roughing through finishing. It is generated against a tolerance so the tool does not gouge the design surface, and surfaces the tool can only reach when tilted are computed as 5-axis poses. Laser machining paths sit on the same path structure.

A measurement path is different in nature. A sensor only returns values when it measures a surface from a defined distance and direction, so the sensor pose is computed from the surface normal and the distance is set to place the surface within the measuring range. A sensor that measures a line travels along the surface; one that measures an area stops at each position. Where the sensor is mounted on a robot or a multi-axis machine, that pose is computed along with it.

---

## Confirm on screen before production

The material being removed along the path is replayed on screen. Sections where the tool gouges the design surface, sections where the robot arm touches a fixture or a jig, and poses the robot cannot reach are found before production.

For a measurement path, how much is covered is confirmed as well. Surfaces the sensor cannot measure and surfaces that are occluded are shown in distinct colors.

---

## From measured points to geometry

A three-dimensional geometry is generated from the points collected by the sensor. Where the original design is available, the difference from it is computed as well, showing where and by how much the part deviates. Measurements taken in several passes are aligned on their overlapping regions and merged into a single geometry.

---

## Measurement settles the unknown values

To compute a path you have to know how the sensor is mounted and how the cell actually stands. Where the drawing and reality differ, the whole path is off.

ViaLoom computes these values back from the difference between the measured result and the design geometry. Conversely, with those values known, it determines the pose the measured object is in right now. What is determined here becomes the basis of the next path computation.

---

## Machining and measurement on one workspace

The model is imported once and the coordinate system is set once. The tool and sensor libraries, the work tree and the display of computed results are common to machining and measurement.

The geometry and deviation produced by measurement become the input to a machining path in turn. The direction from geometry to path and the direction from measurement to geometry meet in one place.

---

## Where it pays off most

- When machining and measurement are carried out in the same cell
- When a sensor or tool is mounted on a robot or multi-axis machine, so path and pose have to be computed together
- When measured results are compared against the design again and again
- When the geometry is complex enough to make building a path by hand difficult
