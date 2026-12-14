---
title: "ZEST-Dex: Zero-Shot Stiffness-Guided Dexterous Manipulation"
weight: 30
summary: "Zero-shot grasp selection and compliant peg insertion with an underactuated RH56 hand and a Franka arm."
tags:
  - Dexterous Manipulation
  - Zero-Shot Manipulation
  - Impedance Control
  - Vision-Language Models
image:
  preview_only: true
---

## Demonstration

<div class="lab-project-showcase">
  <figure class="lab-project-showcase-item">
    <div class="lab-project-showcase-media lab-project-showcase-media--image">
      <a href="framework.png" aria-label="Open the full-size ZEST-Dex framework diagram">
        <img src="framework.png" alt="ZEST-Dex pipeline for semantic grasp generation, contact calibration, and compliant execution">
      </a>
    </div>
    <figcaption>ZEST-Dex Framework</figcaption>
  </figure>
  <figure class="lab-project-showcase-item">
    <div class="lab-project-showcase-media">
      <video controls playsinline preload="metadata" src="demo.mp4" aria-label="RH56–Franka lateral cylindrical peg insertion demonstration"></video>
    </div>
    <figcaption>Lateral Cylindrical Peg Insertion</figcaption>
  </figure>
</div>

## Project Overview

A grasp can hold an object securely and still be unsuitable for assembly. Peg insertion, for example, requires enough stiffness along the insertion direction to transmit force, while allowing lateral compliance to accommodate misalignment. An underactuated hand makes this harder because its fingers cannot all be adjusted independently.

ZEST-Dex uses a task-specific stiffness ellipsoid to guide grasp selection and calibration on an RH56 hand mounted on a Franka arm. A pretrained vision-language model interprets the task, and the system uses geometry and physical contact feedback to select a grasp before executing the motion. Deployment uses fixed prompts and rules, with no task demonstrations or task-specific fine-tuning.

## Key Capabilities

- **Semantic Grasp Generation:** The vision-language model proposes finger roles, contact preferences, and directional stiffness targets. A deterministic geometry compiler translates those preferences into feasible grasp candidates under the hand's mechanical coupling constraints.
- **Stiffness-Guided Contact Calibration:** After closure, finger-angle and contact feedback update a local stiffness model. The same task ellipsoid guides comparison of the initial candidates and of grasps obtained through bounded arm adjustments or supported regrasping.
- **Compliant Execution:** The hand retains the selected grasp while visual feedback guides arm motion and Cartesian impedance during extraction, transfer, and insertion.

## Real-World Demonstrations

The study evaluated semantic contact localization on 12 YCB objects and conducted 150 real-robot extraction-and-insertion attempts. The full method completed **58 of 120 attempts (48.3%)** across four conditions that shared an initial set of grasp candidates. On the bare cylindrical-peg task, it completed **12 of 30 attempts**, compared with **0 of 30** for the baseline without ellipsoid guidance.

