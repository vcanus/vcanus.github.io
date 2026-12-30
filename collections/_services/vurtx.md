---
title: "VURT-X"
description: "VCANUS Integrated Manufacturing Cell Control Platform"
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
  sub_heading: "Integrated Manufacturing Cell Control Platform"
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
## VURT-X — Integrated Manufacturing Cell Control Platform

**VURT-X** controls robots, metrology devices and motion stages directly, from a 3D screen. **One robot is enough to start** — build the path, run it, and follow the pose and state on screen. As devices are added they join one cell on the same screen, with order and conditions managed together.

You no longer move between a separate program for each device. Write the sequence, verify it in simulation and run it from the same screen.

Machining, measurement and handling fit into a single cycle.

<img src="/assets/images/gen/services/vurtx-screen.webp" alt="VURT-X: the 3D view of an eleven-robot cell with its sequence tree." style="display:block; width:100%; height:auto; max-width:820px; border-radius:6px; margin:0 auto;">

---

## The work that keeps repeating

The same work repeats at the plants that run cells and at the firms that build them.

- **Time spent on preparation** — positions that the drawing already holds are taught again every time the part changes, leaving less time for the fine adjustment that matters.
- **Tools that sit apart** — generating the path, driving the robot and collecting the measured values each happen in a different program.
- **A floor you cannot see** — you have to walk to the cell to know what pose the equipment is in and what it is doing.

When the part changes the path is generated again; when a new machine is developed the operating software is developed again. Even a line that repeats the same work can lose accuracy over time and will need calibration.

---

## Six core capabilities

- **Path Building & Direct Device Control** — bring in a measurement path generated from the geometry, or build one on screen by setting poses, and run it with no code generated and uploaded first. Several moves can be grouped into one path and run without stops
- **Real-Time Digital Twin** — not robots alone: the state and readings of equipment, sensors and cameras show the cell in real time
- **Integrated Workspace** — 3D model registration, scene composition, sequence authoring, simulation and operation in one program
- **Composable Unit Actions** — the unit actions each machine offers are composed into one sequence of order and conditions, so machining, measurement and handling sit within the same cycle, and the way they are composed stays the same across makes
- **Concurrent Branches with Join** — a section splits into branches that run on their own devices, and the sequence moves on once every branch has finished
- **Calibrated Robot Accuracy** (option) — the origin and the reference plane are set when the cell is built, and the mechanical calibration values that differ from robot to robot are carried into the path calculation. Please ask us about the scope that applies to your cell

<img src="/assets/images/gen/services/vurtx-workspace-flow.svg" alt="From registration to operation, inside one program — build the cell, write the sequence, verify in simulation, operate." style="display:block; width:100%; height:auto; max-width:1100px; margin:0 auto;">

---

## Building the path, and moving the robot directly

VURT-X **sends poses and paths straight to the robot**. It computes the inverse kinematics and sends the result to the robot controller. There is no code to generate and upload. The real-time interpolation of unit motion, the interlocks and the safety stay with the controller.

<img src="/assets/images/gen/services/vurtx-robot-control.webp" alt="VURT-X control panel — a pose is set by joint angles or XYZ coordinates." style="display:block; width:100%; height:auto; max-width:820px; border-radius:6px; margin:0 auto;">

**Continuous-path motion** — several moves can be grouped into one path and run without stopping between points. It is used on stretches that have to follow a path evenly. What is supported varies by robot model.

A machining or metrology machine with its own program has that program called as a single sequence step, and clamps and fixtures without a controller are driven by VURT-X itself. All three are used inside one cell.

<img src="/assets/images/gen/services/vurtx-control-layers.svg" alt="What VURT-X takes on, for modules and for machines" style="display:block; width:100%; height:auto; max-width:1100px; margin:0 auto;">

---

## Unit actions composed into one cycle

The unit actions each machine offers are composed by order and condition. Rotating, picking, clamping, opening a door, calling a machining program, moving into a measurement pose and scanning all sit **inside one sequence**. The way they are composed stays the same across makes.

<img src="/assets/images/gen/services/vurtx-unit-actions.svg" alt="Unit actions composed into one cycle — how each machine's unit actions meet one sequence." style="display:block; width:100%; height:auto; max-width:1100px; margin:0 auto;">

- **One cycle for a combined process** — machining, measurement and handling steps go in together. Work of different kinds is not built separately.
- **I/O works the same way** — a clamp, chuck or fixture driven over PLC signals goes in as a single signal-write step; the sequence waits for the confirming signal before moving on, with a wait limit set alongside it.
- **Concurrent branches with join** — a section splits into several branches, each branch is assigned its own devices, and the sequence moves on once every branch has finished.

We hold the technology to follow a moving target and measure or machine it without stopping the line.

<img src="/assets/images/gen/services/vurtx-sequence.webp" alt="One sequence holding three stretches — reject removal, measurement and deburring." style="display:block; width:100%; height:auto; max-width:820px; border-radius:6px; margin:0 auto;">

---

## Modules and machines

**Modules** — VURT-X sends poses and signals to these directly. Gathered together, they make one machine.

- **Articulated robots** — follow a path through machining, measurement and handling poses
- **Stages and rotary axes** — change the pose of the workpiece
- **Grippers and tools** — pick the workpiece up and put it down
- **Clamps and jigs** — hold and release on a signal
- **Cameras and sensors** — used alongside for alignment and status

**Machines** — these have a controller and a program of their own, called as one step in the sequence.

- **Laser and machining equipment** — the controller's program is called
- **3D metrology devices and scanners** — take the measuring pose and send the values
- **Transport robots** — move the workpiece in and out of the cell

Whatever the device, **the screen and the way it is operated stay the same on the floor**. Axis names and signs, motion limits and whatever else differs by model are absorbed by the product. A kind not on the list is connected through the general-purpose interface.

---

## Applications

- **Machining and finishing** — deburring, polishing, coating and other path-following work
- **Measurement and inspection** — carrying a 3D scanner and moving into measurement poses
- **Logistics and handling** — pick and place, packing, labeling, transfer
- **High-mix low-volume** — production where the part changes often and paths are generated anew often

The gain is largest where both the paths and the requirements keep changing.

<img src="/assets/images/gen/services/vurtx-applications.webp" alt="Applications — deburring and polishing paths, measurement, a small cell of two machine tools and one robot, and four robots from different makers." style="display:block; width:100%; height:auto; max-width:820px; border-radius:6px; margin:0 auto;">

**Large parts that are hard to move stay where they are.** For long, heavy objects such as blades or wings, a measuring head rides on a mobile robot that moves along the part and measures it section by section. Stopping positions and measurement poses are checked in 3D.

<img src="/assets/images/gen/services/vurtx-mobile-measurement.webp" alt="A mobile robot carrying a measuring head alongside a wind turbine blade, measuring it section by section, in the 3D view" style="display:block; width:100%; height:auto; max-width:820px; border-radius:6px; margin:0 auto;">

---

## For machine builders

From modules to a machine, from machines to a cell. Stopping at one machine is a complete answer.

- **Modules make a machine, machines make a cell** — gather modules such as the robot arm, the axes, the gripper and the sensors into one machine, then gather machines into a cell. Each machine's sequence is verified on its own.
- **Stopping at a single machine is fine** — register the modules and the jog screen, the sequence editor and the 3D view are there. The same holds when you build and deliver just one machine.
- **No operating software to write again** — screens, sequence editing, simulation and operation are already in place. Writing one from scratch for each machine goes away.
- **Respond to changes quickly** — when a customer requirement changes, edit the sequence and the next run reflects it. Changes after delivery work the same way.

---

## How it is deployed

- **Opened in a browser** — nothing is installed on the floor PC. With the address alone the same screen is available from the office.
- **Runs inside the plant** — the product runs inside the plant. Measurements and records do not leave it. Devices can each be assigned an owner, and roles come in four levels.
- **Starting from a single machine** — register one robot and you can already build a path and run it. Add devices and they join one cell on the same screen.

We work alongside you through device selection and layout, 3D model registration and the first sequence. Scope and licensing are settled in consultation, according to how the cell is built.

---

## Connected before and after

- **[ViaLoom](/services/vialoom/)** — a measurement path built from the geometry is brought in and turned into sequence steps.
- **[TSLoom](/services/tsloom/)** — measured values are stored automatically; judgment and the inspection report are TSLoom's part.

All three products are VCANUS's own technology. No integration program has to be written between them. Installation, permissions and item registration are still set up at the start.
