---
title: "Physically Interactive Mobile Manipulation"
date: 2022-07-06
weight: 10
summary: "Teaching mobile manipulators to perform contact-rich tasks safely and adaptively in dynamic human-robot environments."
tags:
  - Mobile Manipulation
  - Imitation Learning
  - Variable Impedance Control
  - Human-Robot Interaction
image:
  preview_only: true
links:
  - type: pdf
    label: Related Paper (IEEE RA-L)
    url: https://doi.org/10.1109/LRA.2022.3187258
---

## Video Demonstrations

<div class="lab-project-videos">
  <figure class="lab-project-video">
    <video controls playsinline preload="metadata" src="demo-1.mp4"></video>
    <figcaption>Kinesthetic Teaching</figcaption>
  </figure>
  <figure class="lab-project-video">
    <video controls playsinline preload="metadata" src="demo-2.mp4"></video>
    <figcaption>Autonomous Execution</figcaption>
  </figure>
</div>

## Project Overview

Bringing mobile manipulators out of structured factory cages into real-world manufacturing, logistics, and service environments requires robots that are both **easy to teach** and **safe during physical contact**. In everyday interactive tasks—such as wiping, polishing, or surface processing—a robot must apply reliable contact forces where needed while remaining soft and compliant whenever people or obstacles get in the way.

In this project, we develop a human-centric teaching and adaptive control framework on our **MOCA** mobile collaborative robot (combining a 7-DoF torque-controlled arm with a 3-DoF mobile base). A human operator can demonstrate a full loco-manipulation task directly by hand in just a few trials, and the robot can then execute the task autonomously while continuously adapting its stiffness to changing surfaces and unexpected human contact.

## Key Capabilities

- **Intuitive Hands-On Teaching:** Using a lightweight handheld admittance interface with simple mode buttons, an operator can smoothly guide both the mobile base and robotic arm to demonstrate complex contact tasks without complex programming.
- **Joint Motion & Force Skill Learning:** From only a handful of demonstrations, the robot learns not just *where* to move, but also *how much force* to exert along the task trajectory.
- **Safe, Real-Time Compliance Adaptation:** During autonomous execution, the robot optimizes its stiffness online with built-in stability and force-safety guarantees—staying firm enough to complete contact tasks accurately while staying gentle and compliant during free motion or unexpected collisions.

## Real-World Demonstration

We validated the system on a real-world **table-cleaning task** using the MOCA mobile manipulator. Even when the workspace changes unexpectedly—such as the table being raised and lowered at varying speeds and frequencies, or a person suddenly stopping and colliding with the robot's end-effector—the robot maintains stable contact performance without triggering safety-limit stops or exerting excessive force on humans.

## Recognition & Related Publication

This project was selected as a **Finalist for the Best Paper Award on Mobile Manipulation** at **IEEE/RSJ IROS 2022** (Kyoto, Japan) and published in *IEEE Robotics and Automation Letters (RA-L), 2022*. For full technical details and mathematical formulations, see the [related IEEE RA-L paper](https://doi.org/10.1109/LRA.2022.3187258).

<div class="lab-project-media">
  <figure class="lab-project-figure lab-project-figure--cert">
    <img src="iros-2022-certificate.jpg" alt="IROS Kyoto 2022 Best Paper Award on Mobile Manipulation Finalist Certificate">
    <figcaption>IROS 2022 Best Paper Award on Mobile Manipulation Finalist Certificate.</figcaption>
  </figure>
  <figure class="lab-project-figure lab-project-figure--wide">
    <img src="iros-2022-finalists.jpg" alt="IROS 2022 Best Paper Award on Mobile Manipulation Finalists List">
    <figcaption>IROS 2022 Best Paper Award on Mobile Manipulation finalists list.</figcaption>
  </figure>
</div>
