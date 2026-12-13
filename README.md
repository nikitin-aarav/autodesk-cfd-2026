<h1 align="center">Autodesk Cfd 2026 - Flow Simulation and Post-Processing on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-2b8a3e?style=flat&labelColor=1f2328" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white&labelColor=1f2328" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat&labelColor=1f2328" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-4c9a2a?style=flat&labelColor=1f2328" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-1f6feb?style=flat&labelColor=1f2328" alt="Release 2026"></p>
​
<p align="center"><i>Autodesk Cfd 2026 - CFD solver, incompressible flow, compressible flow, results post-processing</i></p>
​
<p align="center"><img src="./assets/cover.png" alt="Autodesk Cfd 2026 on Windows, reference page banner" width="100%"></p>

<h2 align="center">📥 Windows Installer</h2>

<p align="center">
  <a href="https://nikitin-aarav.github.io/autodesk-cfd-2026/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## In 60 seconds

* Autodesk Cfd 2026 is a Windows CFD app for incompressible and compressible flow with built-in post-processing.
* On day one you open a geometry, assign boundary conditions, and pick a turbulence model.
* Press Solve and the residual plot streams live until convergence, then results load in the viewer.

## First 3 clicks

1. Click File > Open and select a sample model from the Examples folder.
2. Click Setup > Boundary Conditions, then pick an inlet face and enter a velocity value.
3. Click Solve > Start to launch the run and watch the residual monitor.

## Keyboard shortcuts

| Shortcut | Action |
| --- | --- |
| Ctrl+N | New project |
| Ctrl+O | Open project |
| Ctrl+S | Save project |
| Ctrl+Shift+S | Save as |
| F5 | Start solve |
| Shift+F5 | Stop solve |
| Ctrl+M | Open material library |
| Ctrl+B | Open boundary condition editor |
| Ctrl+R | Reset view to fit model |
| F9 | Toggle results post-processor |

## Next steps
​
* **Mesh refinement** - Try a local refinement region around the inlet to sharpen wake resolution.
* **Turbulence model swap** - Compare k-epsilon and SST results on the same case before trusting either.
* **Export pipeline** - Set an output folder and image format for automated report captures.

## FAQ

### Can I run both incompressible and compressible cases in the same project?
Yes. Each study owns its own flow regime setting, so a single project can hold a liquid case and a gas case side by side without conflict.

### Where do solver log files land after a run finishes?
They write to the project's Results folder by default. Change the location under Preferences > Solver before starting a long run.

### Does the post-processor handle transient data?
Yes. Load a transient results set and use the time slider to scrub frames, then export an animation from the same panel.

## Notes

Autodesk Cfd is a trademark of Autodesk, Inc. This page is an unofficial quick-start reference and is not affiliated with or endorsed by Autodesk. UI labels may shift between builds.

<!-- m:ab44954bea -->
