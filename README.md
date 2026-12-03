# KuboSim

Flow and heat on the GPU, from CAD to a result you can watch settle.

KuboSim simulates air and liquid flow and heat transfer (conduction, convection, radiation) through
parts you import from CAD (STEP, IGES, BREP, STL, OBJ) or build from boxes and cylinders. It runs
on an NVIDIA GPU and updates the result live as it runs.

This repository holds the **downloads** only. Get the latest version under
[Releases](../../releases).

## Requirements

- Windows 10 or 11, 64-bit
- An NVIDIA GPU from the RTX 20 series (Turing) or newer, Blackwell included
- An NVIDIA driver from 2025 or later (version 580 or newer): [nvidia.com/drivers](https://www.nvidia.com/drivers)

There are no macOS or Linux versions: the solver needs NVIDIA's CUDA, which macOS does not have.

## Install

1. Download `KuboSim-<version>-setup.exe` from the latest release.
2. Run it. It installs for your user only, so no administrator rights are needed.
3. The builds are not code-signed yet, so Windows may say *Windows protected your PC*: click
   **More info**, then **Run anyway**. Your browser may also say the file "isn't commonly
   downloaded": choose **Keep**.

Prefer not to install? Download `KuboSim-<version>-win64.zip` instead, unzip it anywhere and run
`KuboSim.exe`.

Each release lists the files' SHA-256 checksums (`KuboSim-<version>-SHA256.txt`). To check a
download in PowerShell: `Get-FileHash .\KuboSim-<version>-setup.exe`.

## Your work

Projects, imported geometry and results are kept in `Documents\KuboSim`. Upgrading or uninstalling
never touches that folder.

A newer setup upgrades the installed version in place. An older setup refuses to install over a
newer one.

KuboSim was called FluxSim up to 0.2.0-beta.2. Installing KuboSim upgrades FluxSim in place and
moves `Documents\FluxSim` to `Documents\KuboSim`.

## Problems

Open an [issue](../../issues) with what you did, what happened, and your GPU and driver version. If
KuboSim stopped unexpectedly, attach the log: tray icon → **Show log**.
