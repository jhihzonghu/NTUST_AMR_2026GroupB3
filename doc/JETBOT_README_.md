# Introduction to JetBot Line Following and Obstacle Avoidance

**Course:** Introduction to Autonomous Mobile Vehicles and Robots (SI5301701), 115-1  
**Team:** B3  
**Platform:** NVIDIA JetBot, RGB camera, Python, OpenCV, JetBot API  
**Members:** Kevin Cheng (鄭凱倫), Willy Chen (陳冠霖), Maria Belen Chamorro Galeano and Ken Hu

## 1. Introduction

This project implements line following and red-ball obstacle avoidance on a JetBot. The notebook uses a 224 x 224 camera image, computer-vision masks, and differential motor control to follow a yellow line and avoid an obstacle marked by a purple bounding box.

The implementation distinguishes three obstacle behaviors: stop for manual demonstration, execute a fixed avoidance sequence, and track and pass the ball continuously. A complete physical-run record is not included in the source notebook, so the documented behavior is based on the implemented software rather than verified field results.

## 2. Team Responsibilities

| Member | Role | Main contribution |
|---|---|---|
| Kevin Cheng | Project management and system integration | Coordinated implementation and validation planning. |
| Willy Chen | Vision and control programming | Developed line detection, obstacle detection, and control logic. |
| Maria Belen Chamorro Galeano | Robot operation | Supported camera setup and manual obstacle demonstrations. |
| Ken Hu | Mechanical setup | Supported vehicle setup, battery checks, and track preparation. |

The team coordinated camera placement, track conditions, motor calibration, and demonstration actions because lighting, battery level, wheel friction, and stopping position affect runtime behavior.

## 3. Technical Setup and Skills

### 3.1 JetBot Operation and Safety

The notebook initializes the JetBot robot and camera, provides Start and STOP controls, and stops the motors after every manual action or exception. The camera can only be used by one notebook at a time. The operator should close other camera kernels before running the notebook and release the camera after testing.

### 3.2 Vision and Line Detection

The program converts camera frames to LAB and HSV color spaces:

- LAB and yellow-hue thresholds detect the yellow line.
- The red-hue and saturation thresholds detect the red ball.
- Morphological operations remove small isolated image regions.
- The yellow-line centroid is converted to a steering error from -1 to 1.
- White-line detection provides a guard against approaching the track boundary.

The blue-line height, yellow threshold, far-line search, edge avoidance, and white-line guard are adjustable through notebook widgets.

### 3.3 Obstacle Detection and Avoidance

A red connected component is accepted as the obstacle only when it has sufficient area, is red enough, and has matching mat-colored space on both sides of its lower edge. The program estimates:

- Obstacle center position
- Obstacle bottom position
- Available space on the left and right
- Distance to the nearest yellow dashes
- Whether the obstacle is in the vehicle path

The purple line acts as the stopping trigger for manual mode. The green line acts as the trigger for fixed or tracking avoidance modes.

## 4. Task 1: Line Following

**Objective:** Follow the yellow line while maintaining the vehicle near the center of the track.

**Implementation:** The [`contest_avoid_1207.ipynb`](../src/JETBOT/contest_avoid_1207.ipynb) notebook calculates a yellow-line error and uses a proportional and derivative steering term. Maximum and minimum forward speeds adjust the vehicle speed according to line offset. Large-curve gain, loss-of-line handling, and white-line guards help reduce boundary crossings.

```python
turn = s_kp.value * e + s_kc.value * e * abs(e) + s_kd.value * d + push
l = clamp((speed + turn) * TRIM_LEFT)
r = clamp((speed - turn) * TRIM_RIGHT)
robot.set_motors(l, r)
```

**Outcome:** The source code implements yellow-line centroid tracking and motor control. Stable line-following performance has not been recorded in the workspace and remains subject to track, lighting, battery, and calibration conditions.

## 5. Task 2: Red-Ball Obstacle Avoidance

**Objective:** Stop for or bypass a red ball without losing the yellow line.

**Implementation:** Three avoidance styles are implemented:

- **Stop for manual demonstration:** Stop at the purple trigger line and use left-turn, forward, and right-turn buttons to record a bypass sequence.
- **Fixed action:** Cut out, pass, and cut back using configured timed motor motions.
- **Track the ball:** Maintain a target offset beside the obstacle, pass it, and return to line tracking.

Recorded manual actions are saved to `/workspace/dodge_moves.json`. When no saved sequence exists, the notebook uses the default left-turn sequence from December 7.

```python
# Default left-bypass demonstration sequence
DEFAULT_MOVES = [('左轉', -1, 1, 0.25, 1 / 6, 15)] + \
                [('前進', 1, 1, 0.25, 0.3, 0)] * 4 + \
                [('右轉', 1, -1, 0.25, 1 / 6, 15)] * 3 + \
                [('前進', 1, 1, 0.25, 0.3, 0), ('左轉', -1, 1, 0.25, 1 / 6, 15)] + \
                [('前進', 1, 1, 0.25, 0.3, 0)] * 3 + \
                [('左轉', -1, 1, 0.25, 1 / 6, 15)]
```

**Outcome:** The notebook implements detection, stop logic, manual sequence recording, saved sequence playback, fixed avoidance, and continuous obstacle tracking. Physical avoidance success, repeatability, and return-to-line accuracy have not been documented.

## 6. Project Media

The following media documents a complete lap performed by the JetBot while following the track.

- [Watch the one-lap JetBot run](media/jetbot/one_lap.mp4)

## 7. Challenges and Lessons Learned

- **Lighting sensitivity:** Red and yellow thresholds must be adjusted for indoor or outdoor lighting. Lower thresholds may introduce false detections.
- **Camera stability:** Camera angle and lens height affect obstacle and line geometry.
- **Mechanical calibration:** Battery charge, wheel friction, and 90-degree turning time alter timed bypass motion accuracy.
- **Boundary avoidance:** White-line and mat-floor guards can prevent the robot from leaving the track, but excessive steering may cause oscillation.
- **Electrical reliability:** Low or aging battery packs may cause the JetBot to reset or lose motor power.
- **Single-camera access:** Only one notebook kernel should use the camera at a time.

## 8. Future Work

Future work will use reinforcement learning to build a virtual twin of the EPSON robot arm in a digital environment. The virtual twin will incorporate the arm's kinematic model, workspace limits, tool, local coordinates, and collision boundaries. A reinforcement-learning policy can then be trained in simulation to transfer objects along effective, collision-free paths under multiple placements and obstacle configurations. The best-performing policy and simulated trajectories will be evaluated through a digital-to-physical pipeline, with conservative speed limits and safety checks before deployment on the physical EPSON robot.

## 9. Conclusion

The JetBot implementation combines yellow-line following with red-ball obstacle detection and three avoidance strategies. It also provides live widget controls, frame visualization, action recording, saved bypass playback, replay, and battery-voltage checks.

The implementation has not yet been fully validated by a documented physical run. The next priority is to calibrate thresholds and motor timing, verify repeated avoidance success, release the camera cleanly, and attach test media and measured results.

## Program Files

- [`contest_avoid_1207.ipynb`](../src/JETBOT/contest_avoid_1207.ipynb): JetBot line-following and obstacle-avoidance notebook.
