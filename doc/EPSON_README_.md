# Introduction to Autonomous Mobile Vehicles and Robots

**Course:** Introduction to Autonomous Mobile Vehicles and Robots (SI5301701), 115-1  
**Team:** B3  
**Platform:** EPSON six-axis industrial robot, EPSON RC+, SPEL+  
**Members:** Kevin Cheng (鄭凱倫), Willy Chen (陳冠霖), Maria Belen Chamorro Galeano and Ken Hu 

## 1. Introduction

This project provided hands-on experience with industrial robot setup, calibration, programming, and safe operation. The team worked on two exercises: **Task 1, pick-and-place operations**, and **Task 2, block-and-token stacking**. We developed SPEL+ programs for both tasks and learned how mechanical alignment, tool calibration, coordinate systems, and pneumatic control affect robot performance. This report distinguishes implemented program functions from physical outcomes that have not yet been fully verified.

## 2. Team Responsibilities

| Member | Role | Main contribution |
|---|---|---|
| Kevin Cheng | Project management and mechanical setup | Coordinated tasks and laboratory preparation; supported work-cell assembly. |
| Willy Chen | Robot programming | Developed and debugged SPEL+ routines and taught-point references. |
| Maria Belen Chamorro Galeano | Robot operation | Operated EPSON RC+, taught points, and supported controlled testing. |
| Ken Hu | Mechanical setup | Arranged fixtures and feeders, installed the vacuum nozzle, and checked pneumatic connections. |

The team coordinated mechanical adjustments, robot operation, and programming because changes in fixture positions or calibration can affect taught points and motion accuracy.

## 3. Technical Setup and Skills

### 3.1 Robot Operation and Safety

We used EPSON RC+ to connect to the robot controller, enable the motors, teach points with Jog & Teach, and run SPEL+ programs. Initial tests used a **35% speed factor**, with the emergency stop accessible. This reduced motion speed but did not replace standard safety checks.

### 3.2 Pneumatic Control and Calibration

The robot used a vacuum nozzle for handling blocks and tokens. We checked the pneumatic supply at approximately **0.35 MPa** and used robot output **8** to switch vacuum control (`On 8` / `Off 8`). We calibrated the **Tool Center Point (TCP)** and established local coordinate systems for the infeed, alignment fixture, and tray. Accurate TCP and local coordinates were necessary for consistent pickup and placement.
 
![Work-cell fixture layout and marked positioning areas](img/s1.jpg)

*Work-cell fixture layout with marked positioning areas.*

### 3.3 Point Teaching and Programming

We taught and referenced positions such as `Infeed_Token`, `Infeed_Block`, `Align_Token`, `Align_Block`, `Tray_Token`, `Tray_Block`, and `Retract_Safe`. SPEL+ functions separated picking, alignment, placement, and stacking operations, improving code organization and reuse.

## 4. Task 1: Pick-and-Place

**Objective:** Pick tokens and blocks from the infeed, align them, and place them into designated tray positions.

**Implementation:** The program in [`PICKANDPLACEE.txt`](../src/PICKANDPLACEE.txt) contains separate functions for token and block pickup, alignment, and tray placement. It uses vacuum output commands, safe approach/retract motions, and reduced speeds during selected operations. Two descending loops process IDs **2, 1, and 0**, corresponding to a planned sequence of **three tokens and three blocks**.

```spel
For TokenID = TotalTokens To 0 Step -1
    Call Pick_Infeed_Token(TokenID)
    Call Alignment_Token(TokenID)
    Call Place_Tray_Token(TokenID)
Next TokenID
```

Tray positions are calculated using a **30 mm X-axis increment** and a **0.05 mm Y-axis adjustment** per index. The Y adjustment must be checked against the physical tray geometry.

**Outcome:** The source code demonstrates an implemented six-part pick-align-place control sequence. However, a complete physical-run record or verified success count is not available. **Task 1 remains partly completed / not fully validated.**

## 5. Task 2: Block-and-Token Stacking

**Objective:** Stack blocks and tokens alternately while adjusting the placement height for each layer.

**Implementation:** The program in [`STACK.txt`](../src/STACK.txt) introduces `StackZ`, a variable that tracks the current stacking height. Both part heights are configured as **6 mm**. After placing each block or token, the program increases `StackZ` by the corresponding height. The placement functions include slower approach and release motions, followed by vertical retraction.

```spel
StackZ = 0
Call Pick_Infeed_Block(BlockID)
Call Place_Stack_Block(StackZ)
StackZ = StackZ + BlockHeight
Call Pick_Infeed_Token(TokenID)
Call Place_Stack_Token(StackZ)
StackZ = StackZ + TokenHeight
```

This parameterized strategy avoids manually defining a new placement point for every layer. The code uses `Align_Block` as the stacking reference point.

**Outcome:** The alternating stacking logic and dynamic Z-height calculation are implemented in SPEL+. A complete, stable physical stack has not yet been documented. **Task 2 remains partly completed / not fully validated.**

## 6. Results and Remaining Validation

| Area | Demonstrated by available materials | Still to verify |
|---|---|---|
| Robot setup | Work-cell preparation, tool and local-coordinate procedures described in the lab report | Calibration records and physical setup evidence |
| Pick-and-place | Modular SPEL+ sequence for three tokens and three blocks | Successful cycles, final tray arrangement, and repeatability |
| Stacking | Alternating block/token logic with dynamic `StackZ` updates | Complete stack stability and actual placement accuracy |
| Pneumatic I/O | `On 8` / `Off 8` output commands | Confirmed pickup and release, preferably with sensor feedback |
| Motion control | Safe retract references and reduced placement speeds | Clearance and collision-free operation throughout the sequence |

**Important code review finding:** [`STACK.txt`](../src/STACK.txt) sets `TotalBlocks = 9` but uses `For i = 0 To TotalBlocks`, which executes **10 iterations** because both endpoints are included. If nine pairs are intended, the loop bounds must be corrected and checked against the feeder inventory. The programs also use timed vacuum waits without explicit pickup-success checks.

For final validation, the team should attach photographs or video of the robot completing each task, relevant EPSON RC+ settings, and a short table of attempted versus successful cycles. These results should be reported only after testing.

## 7. Challenges and Lessons Learned

- **Calibration accuracy:** Incorrect TCP or local coordinates can cause missed pickups or unwanted contact. Rechecking tool selection and coordinate frames is essential.
- **Mechanical-program interaction:** Fixture placement affects taught points; mechanical and programming work must be coordinated.
- **Safe testing:** Low-speed trials and safe retract points help reduce risk, but physical clearances and emergency-stop readiness must still be verified.
- **Program validation:** A complete-looking SPEL+ sequence is not equivalent to proven task completion. Loop bounds, pickup confirmation, and physical outcomes require testing.

## 8. Conclusion

The team gained practical experience in EPSON robot operation, TCP calibration, local coordinate setup, vacuum I/O control, and SPEL+ programming. Two source files document concrete implementations: a **six-part pick-and-place sequence** and an **alternating stacking routine with dynamic height control**. Both exercises remain **partly completed** because full physical execution and success rates have not been documented. The next priority is to correct the stacking loop, verify pickup and placement behavior, and record test evidence.

## Program Files

- [`PICKANDPLACEE.txt`](../src/PICKANDPLACEE.txt): Pick-and-place control logic.
- [`STACK.txt`](../src/STACK.txt): Alternating stacking and dynamic height control.
