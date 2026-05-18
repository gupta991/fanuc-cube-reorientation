# FANUC Cube Reorientation

A FANUC LR Mate 200i robot application that picks up a cube, uses an inductive proximity sensor to detect which of its six sides has aluminum foil, and reorients the cube so the aluminum-marked side faces up when placed back down.

The challenge: design a custom end-of-arm tool that grips the cube securely while leaving enough of each face exposed for the sensor to read it without repositioning the gripper.

![Custom gripper holding the aluminum-marked cube](media/demo.jpg)

## What it does

1. Robot moves to home position and opens the gripper.
2. Gripper closes on the cube at its edges (custom finger geometry — see below).
3. Robot rotates the cube to expose each of five sides to the inductive proximity sensor in turn.
4. As soon as the sensor reads aluminum (`DI[3] = ON`), the program jumps to the matching label (`LBL[1]` – `LBL[5]`) and runs the orientation routine that places the cube with that side facing up.
5. If none of the five sides triggers, the program assumes the foil is on the top of the cube and places it back in its original orientation.
6. An indicator light (`DO[1]`) turns on the moment the sensor detects aluminum, giving the operator a visual confirmation.

## Hardware

| Component | Notes |
|---|---|
| Robot | FANUC LR Mate 200i (6-axis industrial arm) |
| Controller | FANUC R-30iB (Teach Pendant programming) |
| Sensor | Inductive proximity sensor, wired to digital input `DI[3]` |
| Output | Indicator light wired to digital output `DO[1]` |
| Gripper | Pneumatic parallel gripper with custom 3D-printed fingers |
| Workpiece | Cube-shaped block, one face marked with aluminum foil |

![FANUC LR Mate 200i on the test bench](media/setup.jpg)

## Custom gripper design

A traditional flat-finger gripper would cover too much of the cube's surface, blocking the sensor from reading the faces. The redesign uses two mirrored fingers that contact the cube along its edges instead of the centers of its faces, leaving the majority of each face exposed.

Design choices:

- **Edge-contact geometry** — fingers grip the corners/edges rather than flat faces, keeping ~80% of the cube exposed.
- **Passive compliance** — the geometry includes enough tolerance to grip the cube even when it isn't perfectly centered on the pickup spot. No active correction needed.
- **Dimensions** — overall finger height ~2.69", width ~1.07". Full orthographic drawing below.

![Gripper finger CAD — orthographic views](media/gripper-cad.jpg)

> The original Creo `.prt` files aren't checked in. The orthographic above is exported from the CAD model. Open an issue if you want the editable CAD.

## Software / program logic

The program is written in FANUC TP (Teach Pendant) and lives in [`src/cube_reorientation.ls`](src/cube_reorientation.ls).

High-level flow:

```
INIT  -> open gripper, move to home, ensure DO[1] = OFF
PICK  -> close gripper on cube
TEST FACE 1..5  -> rotate cube to next face, sample DI[3]
                   IF aluminum detected -> JMP to matching LBL
                   ELSE continue to next face
LBL[1]..LBL[5]  -> orient detected face up, place cube
LBL[6]  -> end-of-program cleanup, return home
```

Key TP instructions used: `J` (joint move), `L` (linear move), `RO[]` (robot output for pneumatic gripper), `DO[]` / `DI[]` (digital I/O), `IF...JMP LBL[]` (branching), `LBL[]` (labels).

Position registers `P[1]` through `P[60]` were taught directly on the teach pendant for the specific cell I worked in — they aren't portable across cells and would need to be re-taught to run this on a different robot.

## Repository layout

```
.
├── README.md                       # this file
├── LICENSE                         # MIT
├── .gitignore
├── src/
│   └── cube_reorientation.ls       # FANUC TP program
├── cad/
│   └── gripper-finger-drawings.md  # orthographic dimensions
└── media/
    ├── demo.jpg                    # custom gripper holding the cube (hero shot)
    ├── setup.jpg                   # FANUC robot on the test bench
    └── gripper-cad.jpg             # CAD orthographic drawing of the gripper finger
```

## Lessons learned

- **End-of-arm tooling is the project.** Every problem I ran into traced back to the gripper geometry — clearance for the cube as it rotates, finger strength under load, getting the scoop angle right. The gripper isn't an accessory; it constrains the whole motion plan.
- **Passive compliance > active correction** for this scale of part. Designing in tolerance to the finger geometry meant I didn't need a vision system or compliant wrist to handle small placement errors.
- **Branching with labels is more readable than nested IFs** in TP. Each `LBL[]` corresponds to one outcome (one face detected as aluminum), so the program reads like a switch statement.

## Known limitations / things I'd improve

- **Scooper geometry** — early versions of the finger had a "scooper" under the cube to prevent it from dropping out of the bottom of the gripper. Reducing clearance for the cube to rotate caused the scoopers to snap off during testing. A shorter, steeper scoop would likely work but I didn't have time to iterate.
- **Finger strength** — the fingers broke a few times during testing. Adding fillets at the high-stress corners and increasing wall thickness near the base would help.
- **Hard-coded positions** — `P[1]`..`P[60]` are taught directly on the teach pendant for the specific cell I worked in. A version that derived placement positions from the pickup pose (using `PR[]` position registers and frame transformations) would be much more portable.

## License

MIT — see [`LICENSE`](LICENSE).
