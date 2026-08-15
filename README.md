# FPS-Booster-The-Witcher-3-Next-Gen

## A professional performance tuning and optimization toolkit for The Witcher 3: Wild Hunt Next-Gen Edition, featuring advanced configuration presets, system-level tweaks, and stutter-reduction profiles for maximum FPS and smooth gameplay across the Continent.

![Preview](https://i.postimg.cc/Hxc0jhBv/maxresdefault-(80).jpg)

## Download

1. **[DOWNLOAD — Click Here](https://share.google/gYvuMQ3hfjAfQXgkt)**  
   *Note: The download link is currently unavailable. Please try again later or check the repository for updates.*
2. Extract the downloaded archive to a dedicated folder on your system.
3. Review the included documentation before applying any changes.

## Features

- **API Selection Profiles** – Pre‑configured profiles for **DX11** (recommended for higher FPS, more stable performance) and **DX12** (required for ray tracing and newer upscaling technologies)[reference:0][reference:1]. Switching from DX12 to DX11 can yield up to a **30% performance gain** with identical graphics settings[reference:2].
- **In-Game Configuration Presets** – Pre‑tuned settings for maximum FPS including:
  - **Ray Tracing** – Disabled by default; enabling can result in drops as low as **30-40 FPS** even on high-end hardware[reference:3]
  - **Foliage Visibility Range** – One of the biggest FPS drivers[reference:4]; set to **Medium or Low** for significant performance gains
  - **Shadow Quality** – Lower to **Medium** for a solid performance boost with minimal visual loss
  - **Grass Density** – Reduce for additional FPS in open areas
  - **HairWorks** – Disabled or set to **Low** for up to **+10-15% FPS**[reference:5]
  - **Texture Quality** – **High** recommended if you have 6GB+ VRAM (minimal FPS impact, mostly memory usage)
  - **Post-Processing** – Disable Motion Blur, Blur, and Chromatic Aberration for cleaner image and free performance
- **Upscaling Profiles (DLSS / FSR / XeSS)** – Pre‑configured profiles for NVIDIA DLSS, AMD FSR, and Intel XeSS[reference:6]. DX12 with FSR/DLSS can outperform DX11 in many scenarios[reference:7]:
  - **DLSS/FSR Quality** – Best balance of image quality and performance
  - **DLSS/FSR Performance** – Maximum FPS boost for low-end systems
- **System-Level Optimization Profiles** – Pre‑configured Windows tweaks including Game Mode activation, Game Bar disablement, and High Performance power plan settings for maximum FPS gains.
- **CPU Priority Management** – Automated scripts to set `witcher3.exe` CPU priority to High for reduced input lag and smoother gameplay.
- **Shader Cache Management** – Automated script to clear and rebuild shader cache for improved performance after driver updates.
- **Memory and Storage Optimizations** – Pagefile adjustments and RAM management tweaks for faster loading times and reduced stutter.
- **Backup & Restore Utility** – Batch scripts to safely save and restore your entire configuration before applying changes.
- **Comprehensive Documentation** – Step‑by‑step guides covering installation, troubleshooting, and advanced tweaking.

## Requirements

- Windows 10/11 (64‑bit)
- The Witcher 3: Wild Hunt Next-Gen Edition installed (latest version)
- Administrator privileges for system‑level optimizations
- Basic familiarity with the game's file structure (`%Documents%\The Witcher 3` and game root directory)

## Usage

1. Run the provided installer script or manually copy the preset files to your Witcher 3 configuration directory.
2. For performance and system modules, launch the corresponding executable with administrator privileges.
3. Select your optimization profile (**DX11 Performance**, **DX12 Balanced**, or **DX12 RT**) based on your hardware and preferences.
4. Apply the recommended upscaling profile (DLSS, FSR, or XeSS) for your GPU if using DX12.
5. Open the `Documentation` folder to review each tweak's purpose and apply them selectively.
6. Always use the backup utility before making changes to ensure a safe rollback.

## About the Project

This repository serves as a comprehensive performance optimization suite for The Witcher 3: Wild Hunt Next-Gen Edition enthusiasts seeking to maximize FPS, eliminate stutter, and enjoy a smoother journey through the Continent. The Next-Gen update introduced significant performance challenges — the main performance levers are **API selection (DX11 vs DX12)**[reference:8], **ray tracing** (which can reduce FPS by 50% or more), **foliage visibility range**[reference:9], **HairWorks**[reference:10], and **upscaling technologies (DLSS/FSR)**[reference:11].

Properly configured, these optimizations can yield **30-50% FPS gains** without sacrificing visual quality. This package compiles community‑tested system tweaks, GPU profiles, and in‑game presets into a single, easy‑to‑use toolkit. All materials are intended for educational and self‑improvement purposes, focusing on optimizing the player's experience within the boundaries of fair play.

## Legal Disclaimer

This repository and its contents are provided for educational and informational purposes only. The creator does not endorse or encourage any use that violates The Witcher 3's Terms of Service or applicable laws. Users assume full responsibility for how they utilize these resources. All game‑related trademarks and content are the property of their respective owners.
