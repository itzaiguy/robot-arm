# Robot Arm — Interactive Hero Animation

A mouse-following robotic arm animation for use as a website hero/background element. Includes three versions:

- **`imageriggedversion.html`** — photoreal version, built from layered PNG images (in `/arm`) with 2D inverse kinematics. This is the one that uses the photo-based layers.
- **`3dversion.html`** — fully procedural 3D version built with Three.js (no image assets needed).
- **`css-version-og.html`** — original CSS-based version.

## Previews

| 3D (Three.js) | CSS | Photoreal |
|---|---|---|
| ![3D version](screenshots/3d-version.png) | ![CSS version](screenshots/css-version.png) | ![Photoreal version](screenshots/realistic-version.png) |

## Usage

Open any of the HTML files directly in a browser, or embed the `#arm-stage` div + script into your own page. Move your mouse to make the arm track the cursor; click to open/close the gripper.

Key tunables are in the `CFG` object near the top of each script (position, scale, follow speed, idle animation).

## Folder structure

```
robot-arm-photoreal/
├── css-version-og.html
├── 3dversion.html
├── imageriggedversion.html
└── arm/
    ├── upper.png
    ├── fore.png
    ├── finger1.png
    ├── finger2.png
    ├── capS.png
    ├── capE.png
    └── capW.png
```
