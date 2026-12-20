<div align="center">

<img src="assets/aps-icon.png" alt="APS Label Studio application icon" width="104">

# APS Label Studio

### Precise vision. Precise labels.

**A local-first computer vision workspace for image annotation, video tracking, dataset preparation, and model evaluation.**

Developed by **XVARNA** &nbsp;·&nbsp; Windows desktop

![Platform](https://img.shields.io/badge/Windows-x64-167b86?style=flat-square&logo=windows)
![Release status](https://img.shields.io/badge/Beta_8-Published_pre--release-107c75?style=flat-square)
![Inference](https://img.shields.io/badge/Inference-CPU_first-107c75?style=flat-square)
![Processing](https://img.shields.io/badge/Processing-Local-24675e?style=flat-square)
![Languages](https://img.shields.io/badge/UI-English_%7C_Persian-66599b?style=flat-square)

[**Download Beta 8**](https://github.com/AliRezaKhatibi/APS-Label-Studio-Releases/releases/download/v2.0.0-beta.8/APS-Label-Studio-2.0.0-beta.8-CPU-Setup.exe) &nbsp;·&nbsp;
[**Release notes**](https://github.com/AliRezaKhatibi/APS-Label-Studio-Releases/releases/tag/v2.0.0-beta.8) &nbsp;·&nbsp;
[**Features**](#features) &nbsp;·&nbsp;
[**Screenshots**](#workspace-gallery) &nbsp;·&nbsp;
[**Use cases**](#use-cases) &nbsp;·&nbsp;
[**Quick start**](docs/QUICKSTART.md) &nbsp;·&nbsp;
[**Report an issue**](https://github.com/AliRezaKhatibi/APS-Label-Studio-Releases/issues)

<img src="assets/screenshots/welcome-beta52.jpg" alt="APS Label Studio English welcome screen with aerial vision artwork and local workspace entry" width="100%">

<sub>Actual development preview · v2.0.0-beta.5.2 · English interface</sub>

</div>

> [!IMPORTANT]
> **First public Windows beta is available!** The owner reports successful local installation and functional testing. This is a pre-release; broader independent clean-system validation and benchmarks are pending. This repository is the official distribution and documentation hub, not the private development source.

<div align="center">

<a href="https://github.com/AliRezaKhatibi/APS-Label-Studio-Releases/releases/download/v2.0.0-beta.8/APS-Label-Studio-2.0.0-beta.8-CPU-Setup.exe"><img src="https://img.shields.io/badge/DOWNLOAD-CPU_Setup_%E2%80%A2_268.7_MiB-107c75?style=for-the-badge&logo=windows" alt="Download Windows x64 CPU Setup"></a>

[SHA-256 checksum](https://github.com/AliRezaKhatibi/APS-Label-Studio-Releases/releases/download/v2.0.0-beta.8/APS-Label-Studio-2.0.0-beta.8-CPU-Setup.exe.sha256) · [Release notes](https://github.com/AliRezaKhatibi/APS-Label-Studio-Releases/releases/tag/v2.0.0-beta.8) · [Installation guide](docs/QUICKSTART.md)

</div>

## From media to a usable dataset

APS brings image and video labeling, assisted object detection, frame review, and dataset export into one desktop workflow. It is designed for researchers, computer vision engineers, and dataset teams who need to inspect and correct their annotations locally.

```mermaid
flowchart LR
    A["Import images / video"] --> B["Extract or select frames"]
    B --> C["Manual / AI / hybrid annotation"]
    C --> D["Review and correct"]
    D --> E["Export datasets or annotated media"]
    D --> F["Evaluate a detector"]
    F --> C
    classDef input fill:#dceceb,stroke:#167b86,color:#102a31;
    classDef process fill:#e7f4ed,stroke:#107c75,color:#163d34;
    classDef output fill:#f9efd8,stroke:#b38b40,color:#46371d;
    class A,B input;
    class C,D process;
    class E,F output;
```

## Features

| Workspace | What you can do |
| :--- | :--- |
| **Project center** | Create, open, search, rename, archive, and resume projects; browse media with previews. |
| **Manual annotation** | Draw, resize, move, delete, and edit bounding boxes; use frame navigation, keyboard shortcuts, zoom, and fullscreen editing. |
| **AI-assisted annotation** | Generate local detection proposals using built-in Person and Vehicle model profiles; combine automatic proposals with human corrections. |
| **Video tracking** | Extract selected frames, record a mouse-guided annotation pass, display live boxes, manage track IDs, colors, and visibility, and use ByteTrack where applicable. |
| **Review and quality control** | Inspect specific frame and box findings, review proposals, apply deliberate batch actions, and protect reviewed or manually corrected work from default AI reruns. |
| **Autosave and recovery** | Save eligible edits automatically, keep revision-aware recovery and per-frame edit history, and restore earlier labels to draft. |
| **Compact project storage** | Use SQLite-backed packed frames for new projects; preserve original media and avoid unnecessary loose-frame clutter. |
| **Dataset export** | Produce YOLO, COCO, JSON, tracking CSV, annotated images, and supported video/MOT outputs; control frame ranges and approved-label scope. |
| **Evaluation Lab** | Compare detector predictions with approved reference annotations using precision, recall, F1, AP50, and AP50:95; inspect false positives and false negatives. |
| **Local desktop experience** | Use the modern Tauri workspace with English/Persian UI, theme options, a shortcut guide, and a local processing engine. |

These describe the Beta 8 pre-release; broader independent native Windows acceptance is pending. Availability depends on the selected media, model, project state, and export mode.

## Workspace gallery

The images below are **real English-language development screenshots**, not generated mockups. They show earlier Beta 4, Beta 5.1, and Beta 5.2 interfaces on test projects. The released Beta 8 interface may differ. The older development screenshots include a Classic workspace entry that is excluded from the public CPU package.

<table>
<tr>
<td width="50%" valign="top">
<b>Project dashboard</b><br>
<img src="assets/screenshots/dashboard-beta52.jpg" alt="English APS dashboard showing project statistics and review progress" width="100%"><br>
<sub>Beta 5.2 · Manage a project and inspect its progress.</sub>
</td>
<td width="50%" valign="top">
<b>Annotation workspace</b><br>
<img src="assets/screenshots/annotation-beta52.jpg" alt="Dark English annotation editor with a selected bounding box over a test fixture" width="100%"><br>
<sub>Beta 5.2 · Edit bounding boxes with a synthetic test fixture.</sub>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<b>Smart Organizer</b><br>
<img src="assets/screenshots/organizer-beta52.jpg" alt="English Smart Organizer with project creation and database maintenance controls" width="100%"><br>
<sub>Beta 5.2 · Structure projects and maintain local data.</sub>
</td>
<td width="50%" valign="top">
<b>Keyboard shortcuts</b><br>
<img src="assets/screenshots/keyboard-beta51.jpg" alt="English keyboard guide and configurable shortcuts for annotation" width="100%"><br>
<sub>Beta 5.1 · Review shortcuts and configure the mouse-pass key.</sub>
</td>
</tr>
</table>

<details>
<summary><b>View the complete visual dataset workflow</b></summary>
<br>
<img src="assets/screenshots/workflow-beta4.jpg" alt="English dataset workflow from project import through manual smart and hybrid labeling, quality review, split and export" width="100%">
<br><sub>Beta 4 · Earlier workflow view.</sub>
</details>

## Use cases

| Application | Example workflow | Typical outputs |
| :--- | :--- | :--- |
| **UAV and aerial imagery research** | Import aerial frames; mark pedestrians and vehicles; correct missed or duplicate detections. | Reviewed bounding boxes, YOLO/COCO datasets |
| **Object detection training** | Build class-balanced image collections, review annotation quality, prepare training and validation splits. | Image and label datasets |
| **Multi-object tracking research** | Review video frames, assign track IDs, adjust trajectories through corrected boxes. | Track annotations, tracking CSV/MOT where supported |
| **Video dataset construction** | Choose frame ranges or sampling intervals; annotate selected frames rather than every video frame. | Frame collections and associated labels |
| **Model comparison and quality assurance** | Evaluate a detector against the same approved reference dataset and inspect errors. | Metrics, predictions, FP/FN details |
| **Computer vision education** | Demonstrate annotation concepts, detector behavior, and the difference between proposals and verified ground truth. | Teaching datasets and annotated media |

The bundled models focus on **Person** and **Vehicle** detection. Suitability and performance for a dataset depend on its content, model configuration, and independent validation. No accuracy or throughput guarantee is made.

## What's new in Beta 8?

- An improved project center with recent projects and an internal media browser.
- Frame-level editing after AI inference, with automatic draft saving and recovery history.
- Batch review and recovery-backed actions, with specific quality findings rather than treating approval state as a defect.
- Per-track colors and visibility, mouse-guided annotation, fullscreen editing, and F2 track-ID editing.
- Independently export media or annotations at supported stages of the workflow.
- Packed SQLite frame storage with byte-preserving PNG handling and original media retention.
- Synchronized original/annotated views and an Evaluation Lab for approved reference data.

See [the quick-start guide](docs/QUICKSTART.md) for workflow and release limitations.

## Distribution and architecture

```mermaid
flowchart TB
    A["APS desktop UI · Tauri / Rust / React"] --> B["Local inference and annotation engine"]
    B --> C["Protected Person / Vehicle model packages"]
    B --> D["SQLite project storage"]
    D --> E["Media and dataset exports"]
    classDef main fill:#dceceb,stroke:#167b86,color:#102a31;
    classDef local fill:#e7f4ed,stroke:#107c75,color:#163d34;
    class A main;
    class B,C,D,E local;
```

| Package | Status | Intended contents |
| :--- | :--- | :--- |
| **CPU Setup (Windows x64)** | [Published pre-release](https://github.com/AliRezaKhatibi/APS-Label-Studio-Releases/releases/tag/v2.0.0-beta.8) · 268.7 MiB | Modern desktop UI, CPU processing engine, protected built-in model packages |
| **GPU Patch** | Planned; not yet released | Optional acceleration engine matched to the installed release and hardware |
| **ONNX support** | Not included in this Python 3.15 CPU pre-release | Optional additional model-format support, subject to runtime compatibility |

The base installer is designed to avoid shipping CUDA, the Classic UI, or separate development runtimes. The compact installer targets Windows systems with Microsoft WebView2 Evergreen x64 available; an offline WebView2-inclusive build is an optional larger distribution. The published installer is 281,753,322 bytes (268.7 MiB), about 70.5% smaller than its uncompressed build data. Owner-reported native installation and functional testing passed; broader independent clean-system validation is pending.

The built-in model packages are encrypted for distribution. Local decryption is required for inference; protection helps deter casual copying but cannot make client-side weights immune to reverse engineering. Project data is intended to remain local during normal annotation and inference.

## Download and installation

1. Visit the [Beta 8 release](https://github.com/AliRezaKhatibi/APS-Label-Studio-Releases/releases/tag/v2.0.0-beta.8).
2. Download the [Windows CPU installer](https://github.com/AliRezaKhatibi/APS-Label-Studio-Releases/releases/download/v2.0.0-beta.8/APS-Label-Studio-2.0.0-beta.8-CPU-Setup.exe) and its corresponding [SHA-256 checksum](https://github.com/AliRezaKhatibi/APS-Label-Studio-Releases/releases/download/v2.0.0-beta.8/APS-Label-Studio-2.0.0-beta.8-CPU-Setup.exe.sha256).
3. Verify the checksum, ensure the required WebView2 runtime is installed, and run Setup.
4. Launch APS, create a project, import media, choose an annotation workflow, review, and export.

**Published installer SHA-256:**

```text
dadf9357992a6c8b1c6de3bdeeafeb943f00e2fa5353e92ed1eba47d470e89c7
```

See [installation and integrity guidance](docs/QUICKSTART.md#installation-after-release).

## Feedback

Use the [Issues page](https://github.com/AliRezaKhatibi/APS-Label-Studio-Releases/issues) to report bugs or suggest features. Include the app version, Windows version, steps to reproduce, expected result, and relevant error text. Do not upload sensitive project media, private paths, model weights, or keys.

---

<div align="center">

<img src="assets/aps-icon.png" alt="APS icon" width="38">

**APS Label Studio · XVARNA**  
A local desktop workspace for precise computer vision annotations.

</div>
