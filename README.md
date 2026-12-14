# Kewei (Jericho) Cheng

**Computer Science undergraduate at the University of Western Australia**

I created JCHENG Robotics to build and test software for robotic manipulation.
When a robot reports `COMPLETED`, how do we check where the object ended up?

[JCHENG Robotics](https://github.com/JCHENG-Robotics) ·
[Portfolio](https://jerichocheng.github.io/en/) ·
[Writing](https://jerichocheng.github.io/en/posts/)

## Selected work

**[Robot systems](https://github.com/JCHENG-Robotics/jcheng-system)**\
I designed the interfaces between the operator console, motion planners and robot runtime.
The runtime controls access to the arm, with [tests for stale commands after a reset](https://github.com/JCHENG-Robotics/jcheng-system/blob/45b7a10cffb17502c6ea82892d9606a30b6f2959/tests/test_generation_leases.py).

**[ArmPi Ultra manipulation](https://github.com/JCHENG-Robotics/jcheng-manipulation)**\
The frozen baseline follows a cube from camera detection through grasp and release.
Its [error budget](https://github.com/JCHENG-Robotics/jcheng-manipulation/blob/b3411e43ad31c09f396cdd2db0fdfda8f09853dd/evidence/phase3/onsite_20261120/error_budget.md)
separates arm motion from shifts in the cube during placement.

**[Grasp stability](https://github.com/JCHENG-Robotics/jcheng-research)**\
Does a tray slip between the fingers, or does the arm itself fall short?
A [MuJoCo study](https://github.com/JCHENG-Robotics/jcheng-research/blob/f60679567fc92d0673523251a3cc1057541e3cb6/experiments/20261208-gsh-grasp-stability/result.md)
tracks the tray relative to the gripper throughout the move.

**[CPU Scheduling Lab](https://github.com/JerichoCheng/cpu-scheduling-lab)**\
I paired a C scheduler simulator with a [Linux timing experiment](https://github.com/JerichoCheng/cpu-scheduling-lab/blob/09e2d8760bc716c7abc07d3cb21a4aedb391533a/docs/experiment.md)
to study how a simulated vision workload can make a 200 Hz control loop miss its deadline.

## Evidence and limits

- **PiPER X · hardware.** In one [supervised retry](https://github.com/JCHENG-Robotics/jcheng-system/blob/45b7a10cffb17502c6ea82892d9606a30b6f2959/deploy/piper-cell/evidence/20261201_tray_retry_pick_place/README.md),
  every placement command returned `COMPLETED`. The operator confirmed that the tray
  missed the slot. I wrote about [how to verify seating independently](https://jerichocheng.github.io/en/posts/completed-versus-tray-seating/).

- **ArmPi Ultra · hardware.** Across [30 returns to one grasp pose](https://github.com/JCHENG-Robotics/jcheng-manipulation/blob/b3411e43ad31c09f396cdd2db0fdfda8f09853dd/evidence/phase3/onsite_20261119/README.md#6-error-budget-measurements-same-session),
  the reconstructed position of a fixed AprilTag had a radial RMS spread of **0.449 mm**.
  This measures repeatability at that pose. It cannot establish absolute placement accuracy.

- **MuJoCo · simulation.** Median tray transport error was **7.364 mm** with the original
  trajectory and **1.076 mm** with a smoother one in the [16 comparison scenarios](https://github.com/JCHENG-Robotics/jcheng-research/blob/f60679567fc92d0673523251a3cc1057541e3cb6/experiments/20261208-gsh-grasp-stability/result.md#confirmatory-block-2-pre-registered-replacement-disjoint-scenarios).
  Those same scenarios determined which trajectory to use, so the comparison is exploratory.
