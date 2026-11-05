<p align="center">
  <img src="https://raw.githubusercontent.com/DeeTech-Labs/.github/main/profile/assets/deetech-hero.en.svg" alt="DeeTech Labs — tools for displays and devices" width="1280"/>
</p>

<p align="center">
  <a href="#pixelstudio">PixelStudio</a> &nbsp; · &nbsp; <a href="#flint">FlinT</a> &nbsp; · &nbsp; <a href="#community">Community</a> &nbsp; · &nbsp;
  <a href="https://flint.deetech.ru/">FlinT website</a> &nbsp; · &nbsp;
  <a href="https://github.com/DeeTech-Labs/.github/blob/main/profile/README.md">Русская версия</a>
</p>

---

**DeeTech Labs** builds embedded development tools and the **FlinT** device ecosystem: graphics preparation software, firmware, developer tools and a desktop companion.

## PixelStudio

### From an image to a firmware asset

A desktop studio for preparing graphics for OLED, TFT and E-paper displays. Adjust an image, inspect the preview and export a resource for your microcontroller.

- **Image preparation:** scaling, cropping, filters and dithering.
- **Display formats:** monochrome 1-bpp, RGB565 and indexed palettes.
- **Export:** C/C++ arrays, binary data, batch processing and sprite atlases.
- **Workspace:** projects, sessions and Russian/English UI.

C++ · Qt Quick · CMake. A ready-to-install Windows x64 package is available.

**[Repository](https://github.com/DeeTech-Labs/PixelStudio)** &nbsp; · &nbsp; [Download](https://github.com/DeeTech-Labs/PixelStudio/releases) &nbsp; · &nbsp; [Build](https://github.com/DeeTech-Labs/PixelStudio/blob/main/docs/building.md)

<p align="center">
  <a href="https://github.com/DeeTech-Labs/PixelStudio">
    <img src="https://raw.githubusercontent.com/DeeTech-Labs/PixelStudio/main/docs/screenshots/workspace.png" alt="PixelStudio — workspace, graphics preview and export" width="1000"/>
  </a>
</p>

---

## FlinT

### Devices, applications and tools in one ecosystem

**FlinT Spark** is the first device in the family: a desktop clock based on ESP32-S3 with an ST7789 display. Firmware, companion and SDK evolve together; applications and visual resources are installed as **Ignite** packages.

#### FlinT OS · device firmware

Time, storage, application permissions, package installation and recovery. Factory and user applications share one Runtime. New watch faces, themes, languages and resources can be installed without changing firmware source code.

**[FlinT-OS →](https://github.com/DeeTech-Labs/FlinT-OS)** &nbsp; C++20 · ESP-IDF · ESP32-S3

#### Flint Flare · desktop companion

USB and Bluetooth LE connectivity, time synchronization and device interaction. **Ignite Hub** manages packages and permissions, **Studio** builds projects, and **Preview** and a local simulator help validate the result.

**[Flint-Flare →](https://github.com/DeeTech-Labs/Flint-Flare)** &nbsp; C++20 · Qt Quick · USB / BLE

#### Flint IgniteSDK · developer platform

Shared Core and Runtime for OS, Flare and the simulator, public APIs, the Ignite format, package compiler and validator. Applications use a bounded Lua Runtime; OS and Flare consume pinned SDK Git submodules.

**[Flint-IgniteSDK →](https://github.com/DeeTech-Labs/Flint-IgniteSDK)** &nbsp; C++20 · Lua · Python

#### FlinT Web · ecosystem website

An overview of Spark, OS and Flare, project links and release histories.

**[Visit the website →](https://flint.deetech.ru/)** &nbsp; · &nbsp; [FlinT-Web](https://github.com/DeeTech-Labs/FlinT-Web)

> FlinT is under active development. Each project's README lists supported platforms, current limits, instructions and licenses.

---

## Community

Thank you to everyone who contributes code, tests devices and applications, reports bugs, shares ideas, and improves documentation and translations.

- **Found a bug?** Open an issue in the relevant repository with reproduction steps.
- **Want to contribute?** Start with the README and the project's `CONTRIBUTING.md`, where available. Small, focused pull requests are easier to review.
- **Found a vulnerability?** Use private reporting under **Security**, where available, or follow the project's `SECURITY.md`.

[PixelStudio contributors](https://github.com/DeeTech-Labs/PixelStudio/graphs/contributors) &nbsp; · &nbsp; [FlinT OS](https://github.com/DeeTech-Labs/FlinT-OS/graphs/contributors) &nbsp; · &nbsp; [Flint Flare](https://github.com/DeeTech-Labs/Flint-Flare/graphs/contributors) &nbsp; · &nbsp; [IgniteSDK](https://github.com/DeeTech-Labs/Flint-IgniteSDK/graphs/contributors) &nbsp; · &nbsp; [FlinT Web](https://github.com/DeeTech-Labs/FlinT-Web/graphs/contributors)

<p align="center"><sub>DeeTech Labs · Embedded, desktop and developer tools</sub></p>
