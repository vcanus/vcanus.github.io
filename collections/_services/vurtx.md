---
title: "VURT-X"
description: "VCANUS Manufacturing Cell Operation Platform"
date: 2019-10-03
weight: 3
header_transparent: false
fa_icon: false
icon: "assets/images/icons/vurtx-icon.svg"
thumbnail: "/assets/images/gen/services/vurtx-thumb.webp"
image: "/assets/images/gen/services/vurtx-hero.webp"

hero:
  enabled: true
  heading: "VURT-X"
  sub_heading: "Manufacturing Cell Operation Platform"
  text_color: "#ffffff"
  background_color: ""
  background_gradient: true
  background_image_blend_mode: false
  background_image: "/assets/images/gen/services/vurtx-hero.webp"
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
## VURT-X — Manufacturing Cell Operation Platform

**VURT-X** brings robots, metrology devices, motion stages and controllers together on one screen, so that a cell is **assembled and then operated in the same place**. Instead of moving between a separate program for each device, you build the cell in 3D, write the sequence, verify it in simulation and run it from the same screen.

Machining, measurement and handling fit into a single cycle.

**Six core capabilities**

- **Path Building & Instant Execution** — bring in a measurement path generated from the geometry, or build one on screen by setting poses, and run it with no code generated and uploaded first
- **Real-Time Digital Twin** — not robots alone: the state and readings of equipment, sensors and cameras show the cell in real time
- **Integrated Workspace** — object registration, scene composition, sequence authoring, simulation and control in one program
- **Composable Unit Actions** — the unit actions each machine offers are composed into one sequence of order and conditions, so machining, measurement and handling sit within the same cycle, and the way they are composed stays the same across makes
- **Concurrent Branches with Join** — a section splits into branches that run on their own devices, and the sequence moves on once every branch has finished
- **Calibrated Robot Accuracy** (option) — the origin and the reference plane are set when the cell is built, and the mechanical calibration values that differ from robot to robot are carried into the path calculation. Please ask us about the scope that applies to your cell

---

## Where VURT-X sits in the control stack

VURT-X **does not replace the machine controller**. Unit motion, real-time interpolation, interlocks and safety stay exactly where they are.

<img src="/assets/images/gen/services/vurtx-control-layers.svg" alt="Where VURT-X sits in the control stack" style="display:block; width:100%; height:auto; max-width:1100px; margin:0 auto;">

A device that has its own controller is driven by calling that controller's unit motions as a single sequence step. A device without one is controlled directly by VURT-X. Both appear side by side inside the same cell.

---

## Devices that make up a cell

- **Articulated robots** — Cartesian and joint motion, controller program calls
- **Mobile robots** — material transfer, loading and unloading
- **3D metrology and laser devices** — moving into measurement poses to capture geometry
- **Stages and motion devices** — position and speed control
- **Machine cameras** — alignment and verification
- **End effectors and auxiliary devices** — tools, grippers, signal I/O
- **Generic integration** — devices that do not fall into the categories above

When a device changes, **the screen and the operating steps the floor sees stay the same**. What differs between makes — axis naming, sign conventions, motion limits — is absorbed by the product.

---

## Applications

- **Machining and finishing** — deburring, polishing, coating and other path-following work
- **Measurement and inspection** — moving into measurement poses to capture geometry
- **Logistics and handling** — pick and place, packing, labeling, transfer
- **High-mix low-volume** — production where the part changes often and paths are reworked often

---

## For machine builders

Operating software does not have to be written from scratch for every new machine.

- **The slot already exists** — robots, transfer, metrology, motion, signals and generic integration each have their own place inside the product, and each category has a defined command contract.
- **What you add is the integration layer** — adding a machine means writing one integration layer for it, modeled on an existing machine of the same category.
- **The rest follows** — screens, sequence authoring, simulation, operation and history are used as they are.

The effort concentrates in one place: the control integration.

---

## Connected before and after

- **[ViaLoom](/services/vialoom/)** — a measurement path built from the geometry is brought in and turned into sequence steps.
- **[TSLoom](/services/tsloom/)** — measured values and execution history are passed on to equipment operation and inspection reports.

The chain holds together without buying separate software and wiring it up.
