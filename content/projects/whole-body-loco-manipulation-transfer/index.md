---
title: "Whole-Body Loco-Manipulation Skill Transfer"
date: 2025-03-12
weight: 20
summary: "Transferring fluent human whole-body locomotion and manipulation skills to mobile manipulators across tasks and robot geometries."
tags:
  - Mobile Manipulation
  - Whole-Body Control
  - Learning from Demonstration
  - Optimal Control
image:
  preview_only: true
links:
  - type: pdf
    label: Related Paper (Robotics and Autonomous Systems)
    url: https://doi.org/10.1016/j.robot.2025.104958
---

## Demonstration

<div class="lab-project-showcase">
  <figure class="lab-project-showcase-item">
    <div class="lab-project-showcase-media lab-project-showcase-media--image">
      <img src="concept.png" alt="Human whole-body motion behavior for a locomotion-integrated pick-and-place task">
    </div>
    <figcaption>Human Whole-Body Loco-Manipulation Concept</figcaption>
  </figure>
  <figure class="lab-project-showcase-item">
    <div class="lab-project-showcase-media">
      <video controls playsinline preload="metadata" src="demo.mp4"></video>
    </div>
    <figcaption>Autonomous Robot Execution</figcaption>
  </figure>
</div>

## Project Overview

Humans naturally blend walking and reaching into a single, fluent motion—approaching an object, grasping it while moving, or pulling open a door without pausing to switch between locomotion and manipulation. Replicating this seamless coordination on mobile manipulators is challenging due to high degrees of freedom, kinematic differences between humans and robots, and physical contact constraints.

In this project, we develop a combined learning and optimization framework that transfers human whole-body loco-manipulation skills to mobile manipulators with arbitrary geometry. From just a handful of human demonstrations, a mobile robot learns to coordinate its base and arm smoothly in one continuous motion and adapts the learned skills to new task configurations.

## Key Capabilities

- **Geometry-Agnostic Skill Transfer:** Rather than retargeting every human joint, the framework maps human wrist and pelvis motions directly to the robot's end-effector and mobile base—removing the need for robot-specific reachability maps and enabling transfer across different mobile platforms.
- **Fast Generalization from Few Demonstrations:** Using probabilistic trajectory encoding (GMM/GMR) and Kernelized Movement Primitives (KMP), the robot learns whole-body pose and contact-velocity profiles from only 3–5 demonstrations and adapts them to new initial poses or target positions.
- **Fluent Whole-Body Coordination & Compliance:** A real-time Hierarchical Quadratic Programming (HQP) controller strictly tracks the desired end-effector trajectory and velocity as the primary objective while coordinating the mobile base within joint, velocity, and acceleration limits—combined with joint impedance control for safe, compliant interaction.

## Real-World Demonstrations

We validated the framework on the **MOCA** mobile manipulator (a 7-DoF Franka Emika Panda arm mounted on a 3-DoF Robotnik SUMMIT-XL STEEL mobile base) across two demanding loco-manipulation scenarios:

- **Dynamic Pick-and-Place:** Approaching a bottle on a table, grasping it seamlessly at non-zero contact velocity without stopping or knocking it over, and transporting it to the target location—both under demonstrated conditions and generalized to new randomized starting poses.
- **Constrained Door Opening:** Smoothly coordinating base motion and compliant arm control to approach a door handle, grasp it, and pull the door open in a single uninterrupted motion without manual mode switching.

## Related Publication

Published in *Robotics and Autonomous Systems*, Vol. 189 (2025). For full mathematical formulations and quantitative evaluations, see the [related journal paper](https://doi.org/10.1016/j.robot.2025.104958).
