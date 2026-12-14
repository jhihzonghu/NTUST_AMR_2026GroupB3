# NTUST AMR 2026 - Group B3

**Course:** Introduction to Autonomous Mobile Vehicles and Robots (SI5301701), 115-1

This repository contains the implementations and reports developed by Group B3 for two autonomous mobile robot projects: an EPSON industrial robot pick-and-place and stacking project, and a JetBot line-following and obstacle-avoidance project.

## Team Members

| Member | EPSON contribution | JetBot contribution |
|---|---|---|
| Kevin Cheng (鄭凱倫) | Project management and mechanical setup | Project management and system integration |
| Willy Chen (陳冠霖) | SPEL+ robot programming and taught-point debugging | Vision and control programming |
| Maria Belen Chamorro Galeano | Robot operation and physical testing support | Camera setup and manual obstacle demonstrations |
| Ken Hu | Mechanical setup, vacuum nozzle, and pneumatic checks | Vehicle setup, battery checks, and track preparation |

## Project Goals

### 1. EPSON Pick-and-Place and Stacking

- Use an EPSON six-axis industrial robot, EPSON RC+, and SPEL+ to complete two work-cell tasks.
- Pick tokens and blocks from the infeed, align them, and place them into tray positions.
- Stack blocks and tokens alternately while calculating each placement height from the accumulated part height.
- Configure and verify the vacuum nozzle, pneumatic I/O, TCP, local coordinates, taught points, and safe motion paths.

The EPSON implementation consists of:

- [`PICKANDPLACEE.txt`](src/EPSON/PICKANDPLACEE.txt): modular pick, align, and tray-placement routines.
- [`STACK.txt`](src/EPSON/STACK.txt): alternating block-and-token stacking with dynamic Z-height control.
- [EPSON project report](doc/EPSON_README_.md)

### 2. JetBot Line Following and Red-Ball Obstacle Avoidance

- Run a JetBot along a yellow line using camera-based computer vision and differential motor control.
- Detect a red ball and stop or avoid it without losing the yellow line or crossing the white boundary.
- Provide three modes for obstacle handling: stop for manual demonstration, execute fixed timed motions, or follow and pass the ball continuously.
- Record and replay manual bypass actions and save demonstrated actions as `/workspace/dodge_moves.json`.
- Provide live visualization for the camera image, detected masks, motor commands, and battery-voltage checks.

The JetBot implementation consists of:

- [`contest_avoid_1207.ipynb`](src/JETBOT/contest_avoid_1207.ipynb): line-following and obstacle-avoidance notebook.
- [JetBot project report](doc/JETBOT_README_.md)
- [One-lap JetBot run](doc/media/jetbot/one_lap.mp4)
- [JetBot run recording](doc/media/jetbot/run_20261130_094028_331672.avi)

## Repository Structure

```text
.
├── README.md
├── doc/
│   ├── EPSON_README_.md
│   ├── JETBOT_README_.md
│   └── media/
└── src/
    ├── EPSON/
    │   ├── PICKANDPLACEE.txt
    │   └── STACK.txt
    └── JETBOT/
        └── contest_avoid_1207.ipynb
```

## Future Work

Future work will use reinforcement learning to build a virtual twin of the EPSON robot arm in a digital environment. The virtual twin will model the arm's kinematics, workspace limits, tool frame, coordinate systems, and collision boundaries. The reinforcement-learning policy will be trained to generate effective, collision-free object-transfer paths under varied part placements and obstacle configurations before conservative, safety-checked deployment on the physical robot.

## Validation Status

Both project reports document implemented software and workflows. Physical-run success counts and repeatability should be recorded through additional testing before they are presented as verified results.
