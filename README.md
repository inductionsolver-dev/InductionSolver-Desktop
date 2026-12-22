# InductionSolver Desktop

**Free Finite Element Simulation Software for Induction Heating & Hardening.**

[![Website](https://img.shields.io/badge/Website-inductionsolver.com-0f172a?style=flat-square)](https://inductionsolver.com)
[![Latest Release](https://img.shields.io/github/v/release/inductionsolver-dev/InductionSolver-Desktop?style=flat-square&color=2563eb)](https://github.com/TU-USUARIO/InductionSolver-Desktop/releases/latest)
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%2F11%20(64--bit)-0284c7?style=flat-square)](#system-requirements)
[![License](https://img.shields.io/badge/License-Freeware%20(Registration%20Required)-16a34a?style=flat-square)](./EULA.md)

**InductionSolver** is a dedicated desktop application for induction heating engineers, metallurgists, and heat-treatment workshops. It runs **100% locally on your PC**—no cloud queues, no geometry uploads, and no subscription fees.

> **Free Forever (Registration Required):** InductionSolver Desktop is free to use. Upon first launch, you will be asked to activate the app with a free personal license key obtained at [inductionsolver.com](https://inductionsolver.com).

---

## Key Capabilities

* **2D Parametric & CAD Drawing:** Build axisymmetric or planar geometries with individual coil turns (hollow/solid, custom polarity, arrays) or import/draw custom profiles.
* **Electromagnetic–Thermal Coupling:** Nonlinear temperature-dependent material properties (including Curie point transition), convection $h(T)$, radiation, and quench shower modeling.
* **Scan Hardening & Multi-Stage Recipes:** Configure heating, soaking, quenching, and progressive scan recipes in a single workflow.
* **Automatic Skin-Depth Meshing:** Preset and advanced mesh controls with automatic boundary-layer refinement for skin depth ($\delta$) and hardened case zones.
* **Interactive Post-Processing:** Inspect temperature, Joule heat, magnetic flux lines ($B$), line profiles, and thermal histories locally.
* **Automated Technical Reports:** Export structured A4 PDF engineering reports with KPIs, material tables, thermal recipes, and scaled field captures.

---

## Download & Installation

1. Go to the [**Releases**](https://github.com/inductionsolver-dev/InductionSolver-Desktop/releases/latest) page and download the latest Windows installer (`InductionSolver_x.x.x_x64-setup.exe`).
2. Run the installer and follow the setup wizard.
3. Launch **InductionSolver** and enter your free license key (you can request one in 30 seconds at [inductionsolver.com/download](https://inductionsolver.com/download)).
4. **Automatic Updates:** When a new version is released, the application will notify you on startup and only update if you choose to accept.

### Security & Windows SmartScreen Notice

Because InductionSolver is distributed free of charge as independent engineering software, the installer is not currently signed with a commercial Extended Validation (EV) code-signing certificate. As a result, **Windows Defender SmartScreen** may display a *"Windows protected your PC"* warning on first run.

To proceed safely:
1. Click **More info** (*Más información*).
2. Click **Run anyway** (*Ejecutar de todas formas*).

**Independent Verification:** Every release includes its **SHA-256 checksum** and a direct **VirusTotal scan report** in the release notes so you can verify file integrity before installing.

```powershell
# Verify the installer hash in PowerShell:
Get-FileHash .\InductionSolver_x.x.x_x64-setup.exe -Algorithm SHA256
