# APS Label Studio — Quick Start

[Back to overview](../README.md) · [Releases](https://github.com/AliRezaKhatibi/APS-Label-Studio-Releases/releases) · [Issues](https://github.com/AliRezaKhatibi/APS-Label-Studio-Releases/issues)

## Installation after release

The first public Windows x64 CPU installer is available as **Beta 8 (pre-release)**. The owner reports successful local installation and functional testing; broader independent clean-system validation remains pending.

- [Download CPU Setup (268.7 MiB)](https://github.com/AliRezaKhatibi/APS-Label-Studio-Releases/releases/download/v2.0.0-beta.8/APS-Label-Studio-2.0.0-beta.8-CPU-Setup.exe)
- [Download SHA-256 checksum](https://github.com/AliRezaKhatibi/APS-Label-Studio-Releases/releases/download/v2.0.0-beta.8/APS-Label-Studio-2.0.0-beta.8-CPU-Setup.exe.sha256)
- [Release notes](https://github.com/AliRezaKhatibi/APS-Label-Studio-Releases/releases/tag/v2.0.0-beta.8)

1. Choose the CPU Setup asset and its matching SHA-256 file from the same release.
2. Compare the SHA-256 value from the release with the value reported by PowerShell:

   ```powershell
   Get-FileHash -Algorithm SHA256 .\APS-Label-Studio-2.0.0-beta.8-CPU-Setup.exe
   ```

   Expected SHA-256 for Beta 8: `dadf9357992a6c8b1c6de3bdeeafeb943f00e2fa5353e92ed1eba47d470e89c7`.

   Use the actual filename of the downloaded release. A checksum verifies file integrity; it is not a digital signature or a guarantee of trust.
3. Ensure Microsoft WebView2 Evergreen x64 is available if using the compact installer.
4. Run Setup and open APS Label Studio. No separate development Python, Rust, Node.js, or CUDA installation is intended for the CPU package.
5. Install an optional GPU patch only if it is published for the same compatible release and hardware. Do not mix patch versions.

## Create a project and import media

- Choose an existing project or create a new workspace from the dashboard.
- Select local images or video. For video, choose the relevant interval and extraction settings.
- Use project backups before storage migrations or major batch changes. Packed frame storage can reduce loose-file clutter, but actual disk savings depend on your project.

## Annotate and review

| Mode | When to use it |
| --- | --- |
| Manual | Draw and correct labels directly. |
| AI-assisted | Generate proposals with a local detector. Inspect them before approval. |
| Hybrid | Combine automated proposals with manually corrected labels. |

Use the annotation editor to navigate frames, review track IDs, adjust boxes, and filter objects by visibility. In the Beta 8 pre-release, eligible draft changes automatically save after a short idle period or before ordinary navigation. Reviewed or assigned frames remain protected until explicitly reopened as appropriate.

Use quality findings to identify actual issues, such as missing media or invalid bounding boxes. A pending review status by itself is not a defect. Review suggested findings rather than assuming every warning is an error.

Bulk approval, rejection, label clearing, reset, and logical deletion are deliberate actions. Preview and confirm selections first. Backup and history mechanisms support recovery, but preserve an independent backup for important projects.

## Export and evaluate

- Export YOLO/COCO labels, supported tracking data, affected media, and annotated images or video, depending on the selected export options.
- For reference datasets, use approved labels and appropriate source-aware data splits.
- Experimental exports can include unreviewed labels only when explicitly selected. They should not be treated as ground truth.
- Evaluation Lab uses approved reference annotations and explicit class mapping. Compare models using identical test data, confidence settings, class mappings, and evaluation parameters.
- AP and inference speed depend on the dataset and hardware. The app does not promise a universal accuracy or FPS value.

## Release limitations

- Beta 8 is a published pre-release. Owner-reported local installation and functional testing passed; broader independent clean-system acceptance is pending.
- The initial distribution is CPU-first. GPU acceleration and optional ONNX support require additional compatibility work and are not available public downloads at this time.
- The modern workspace is intended for the public base package; Classic is excluded.
- Offline operation of the core workflow is an intended design goal, subject to installed runtime requirements and release testing.
- Gallery screenshots are actual earlier development previews, not screenshots of a verified final Windows installer.

## Report issues

Include the APS version, Windows version, CPU/GPU details if relevant, what you were trying to do, numbered reproduction steps, the observed result, and the expected result. If you include screenshots or logs, remove personal information and private project paths. Never share private models or decryption keys.

[Open an issue](https://github.com/AliRezaKhatibi/APS-Label-Studio-Releases/issues/new)
