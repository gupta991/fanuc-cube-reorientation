# Custom Gripper Finger — Design Notes

The custom finger replaces the standard flat finger on a pneumatic parallel gripper. Two mirrored fingers (one on each jaw) contact the cube along its edges rather than its faces, keeping the majority of the cube's surface exposed for the inductive proximity sensor to read.

## Key dimensions

| Dimension | Value |
|---|---|
| Overall finger height | 2.69 in |
| Finger width | 1.07 in |
| Contact-edge offset from base | 0.50 in |
| Contact-edge angle | 30 deg |
| Inner contact-edge dimension | 0.50 in |
| Detail offset | 0.07 in |
| Scoop separation available | 0.325 in |

> Refer to `media/gripper-closeup.jpg` for a photo of the finger installed on the robot.
> Orthographic drawings (front, top, side, isometric) were exported from the CAD model — add the rendered images here when available.

## Design rationale

- **Edge contact, not face contact** — the contact geometry sits along the cube's vertical edges so each face is reachable by the sensor without removing/repositioning the gripper.
- **Passive compliance** — finger geometry includes alignment tolerance, so the gripper can pick the cube even when it isn't perfectly centered on the pickup spot.
- **Mirrored pair** — one finger on each jaw of the gripper; the mirrored geometry gives a symmetric four-point contact pattern on the cube.

## Iterations and lessons

- **First scooper design** — added a small scoop under the cube to catch it if it slipped. Reduced clearance for the cube as it rotated and the scoopers eventually snapped off. Scrapped.
- **Strength** — the fingers broke during testing more than once. Adding fillets at the corners where stress concentrates, and thickening the wall near the base, would be the next change.

## Files

The Creo `.prt` files used to print the fingers aren't checked into the repo. If you want the editable CAD, open an issue or reach out — happy to share.
