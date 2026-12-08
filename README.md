<div align="center">

# Image Cropper

**Windows console utility that splits wide images vertically in half and saves both sides as PNG.**

[![Version](https://img.shields.io/badge/version-1.0.0-blue.svg)](#changelog)
[![License: MIT](https://img.shields.io/badge/License-MIT-f59e0b.svg)](LICENSE)
![Platform](https://img.shields.io/badge/Platform-Windows-0078d6.svg)
![.NET Framework](https://img.shields.io/badge/.NET%20Framework-4.6.1-512bd4.svg)

</div>

---

## Table of Contents
- [About the Project](#about-the-project)
- [Key Features](#key-features)
- [Getting Started](#getting-started)
- [Usage](#usage)
- [Architecture & Technologies](#architecture-and-technologies)
- [Credits & Contact](#credits-and-contact)
- [Changelog](#changelog)
- [License](#license)

---

## About the Project

Image Cropper is a Windows C# console application that splits wide images (such as dual-monitor wallpapers or screenshots) vertically into equal left and right halves. It processes either files dropped onto the executable or all matching images in the executable's directory, saving each half as a PNG file.

---

## Key Features
- **Dual Input Modes**: Processes either image files dropped onto `Image-Cropper.exe` (passed as command-line arguments) or all matching images in the executable's directory.
- **Minimum Width Filter**: Crops only images whose width is at least `3840` pixels by default (`minImageWidth` in `Program.cs`), inspecting image dimensions via stream metadata before loading full bitmaps.
- **Extension Filter**: Processes `.png` and `.jpg` files by default (`fileExtensionsList` in `Program.cs`).
- **PNG Half-Split Output**: Saves the left half as `<name>_1.png` and the right half as `<name>_2.png` in the working directory.
- **Interactive Confirmations**: Prompts `[y/n]` before cropping, and in directory mode prompts `[y/n]` after cropping to optionally delete the original source files.

---

## Getting Started

### Prerequisites
- **Windows**: Windows OS with [.NET Framework 4.6.1](https://dotnet.microsoft.com/en-us/download/dotnet-framework/net461) or later.
- **Visual Studio / MSBuild**: Required only when building from source.

### Building from Source
1. **Clone the repository**:
   ```bash
   git clone https://github.com/Devilquest/Image-Cropper.git
   ```
2. **Open the solution**:
   Open `Image-Cropper.sln` in Visual Studio and build the `Release` configuration to produce `Image-Cropper.exe`.

---

## Usage

### Drag-and-Drop Mode
1. Select one or more `.png` or `.jpg` files in File Explorer.
2. Drag and drop the files onto `Image-Cropper.exe`.
3. Confirm with `y` when prompted to crop the listed images.

### Directory Mode
1. Place `Image-Cropper.exe` in the folder containing the target images.
2. Run `Image-Cropper.exe`.
3. Confirm with `y` to crop all matching images in that directory.
4. Choose `y` or `n` when prompted to delete the original source files.

### Configuration
Edit the following variables in `Image-Cropper/Program.cs` before rebuilding:
- `minImageWidth`: Minimum image width in pixels required to trigger cropping (default: `3840`).
- `fileExtensionsList`: Supported lowercase file extensions (default: `{ ".png", ".jpg" }`).

---

## Architecture & Technologies <a id="architecture-and-technologies"></a>

### Tech Stack

| Component | Technology | Purpose |
| :--- | :--- | :--- |
| **Language** | C# | Console application and image processing logic |
| **Runtime** | .NET Framework 4.6.1 | Windows execution environment |
| **Graphics** | `System.Drawing` (GDI+) | Image dimension inspection, pixel cropping, and PNG export |

### Project Structure

```text
ImageCropper/
├── Image-Cropper.sln                  Visual Studio solution file
└── Image-Cropper/
    ├── Image-Cropper.csproj           MSBuild project configuration
    ├── App.config                     .NET Framework runtime configuration
    ├── Program.cs                     CLI entry point, prompts, and cropping logic
    └── Properties/
        └── AssemblyInfo.cs            Assembly version and metadata
```

---

## Credits & Contact <a id="credits-and-contact"></a>

### Authors
- **Devilquest** - *Lead Developer* - [@devilquest](https://github.com/devilquest)

### Related Projects
- **[Image-Merger](https://github.com/Devilquest/Image-Merger)**: Companion utility for combining images.

---

## Changelog

### [1.0.0]
- **Added**: Initial release.
  - **Vertical half-split cropping**: Splits `.png` and `.jpg` images of width `>= 3840` px into `_1.png` (left) and `_2.png` (right).
  - **Drag-and-drop and directory modes**: Supports processing dropped files or scanning the executable directory with interactive `[y/n]` confirmation and optional deletion of source files.

---

## License
This project is licensed under the [MIT License](LICENSE).

Copyright &copy; 2019 Devilquest.

---

## Donations
**Donations are always greatly appreciated. Thank you for your support!**

<div align="center">
<a href="https://www.buymeacoffee.com/devilquest" target="_blank"><img src="https://i.imgur.com/RHHFQWs.png" alt="Buy Me A Dinosaur"></a>
</div>
