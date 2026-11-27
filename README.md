![Starlight Mini Header](https://raw.githubusercontent.com/igiteam/sdhd/refs/heads/main/image.jpg)

# Topaz Starlight Mini — Upscaling Workflow, Benchmarks & PC Build Guide

Topaz **Starlight Mini** is a local desktop diffusion-based video upscaling model from Topaz Labs designed to restore old, low-resolution, or degraded footage—such as VHS, Mini-DV, SD, interlaced, and 8–16mm film—at up to 4K resolution. Unlike older GAN models, it analyzes surrounding frames for temporal consistency and runs locally on supported windows only hardware.

## Key Capabilities & Output

* **Target footage:** Best suited for archival, vintage, compressed, or damaged video rather than clean modern source material.
* **Resolution & formats:** Supports outputs up to 4K (from a minimum `1280×720`) with codecs including AV1, VP9, H.264, and H.265 (plus EXR and interlaced frame handling in Video AI).
* **Visual character:** Produces natural-looking faces and reduced flicker or banding, often with a softer look or subtle haze that may benefit from minor brightness or contrast tweaks.
* **Performance trade-offs:** Because it uses diffusion, rendering is much slower than standard non-diffusion models, though local rendering avoids per-frame cloud credit costs.

## Hardware & Software Requirements

According to Starlight Mini documentation, running the model locally requires:

* **NVIDIA:** `10GB+` VRAM minimum (`16GB+` recommended), compute capability `7.0+`, and `32GB` system RAM *(version 1.7.0 removed the Pro account requirement for Starlight Mini and roughly doubled speed on NVIDIA cards with over 12GB VRAM)*.
* **AMD:** `20GB+` VRAM and `32GB` system RAM.
* **Mac:** Apple Silicon with `36GB+` unified memory.

> For more details on the broader diffusion lineup, see **Project Starlight**. Users on Reddit agree that Starlight Mini uses surrounding frames to maintain temporal coherence and benefits from higher VRAM. Similarly, users in a Facebook group agree that it renders old, compressed footage and faces naturally without heavy over-smoothing, despite slow render speeds.


See how Starlight Mini compares to cloud Project Starlight on archival footage like VHS and Mini-DV.


# Topaz Starlight Mini — Upscaling Workflow, Benchmarks & PC Build Guide

A reference guide documenting **Topaz Video AI / Topaz Video Pro** (specifically the **Starlight Mini** generative diffusion model) for upscaling retro FMV cutscenes, DVD footage, and game assets.

---

## 1. Model & Pipeline Breakdown

**Starlight Mini** is a temporal, multi-frame diffusion video upscaling model (using information from both preceding and following frames to maintain temporal coherence). Because it is heavily GPU- and VRAM-bound, the community-proven optimal workflow uses a **two-pass pipeline** rather than forcing Starlight Mini straight to 4K.

| Stage / Component | Model / Tool | Purpose | Key Notes |
| :--- | :--- | :--- | :--- |
| **Pass 1 (Base Upscale & Detail Synthesis)** | **Topaz Starlight Mini** *(Generative AI)* | Reconstructs fine detail, restores degraded 90s/00s FMV & DVD textures, and maintains temporal consistency across neighboring frames. | **2× upscale** from low-res source (e.g., `640×300` or `720×576` → `1080p` / `~1280×776`). Do **not** stack other filters in this pass. |
| **Pass 2A (Final Resolution Scale)** | **Proteus** *(or Iris / Artemis)* | Scales the clean Pass 1 output up to final delivery resolution (`1080p` → `4K`). | Much faster than running Starlight Mini directly at 4K with nearly identical visual quality. |
| **Pass 2B (Frame Rate Doubling)** | **Chronos Fast** | Doubles low frame-rate sources (`15 fps` → `30 fps` or `24p`/`25p` → `50p`/`60p`). | Smooths choppy retro cutscene playback (e.g., `.smk` / `.bik` game files). |
| **Pass 2C (Cleanup & Grain)** | **Nyx** *(+ optional DaVinci Resolve)* | Removes residual diffusion noise; optional `0.3px` slight blur + subtle film grain in post. | Prevents the "oversharpened" or "comic book" AI look on 3D-rendered/live-action FMVs. |

---

## 2. Real-World Hardware & Render Time Benchmarks

| Source Footage | Source Spec | Target Spec | Pipeline Used | Hardware Spec | Render Time |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Tears For Fears — Everybody Wants to Rule the World** *(DVD)* | `720×576` @ `25p` (`48 sec`) | `1280×776` @ `25p` | Starlight Mini | **i7-13700**, **64 GB DDR5**, **RTX 4070 Ti (12 GB)** | **45m 28s** *(~56.8× real-time; ~0.44 fps)* |
| **Dark Forces 2: Jedi Knight** *(All Cutscenes)* | `640×300` @ `15 fps` (`.smk`) | `1920×1080` @ `30 fps` | **Pass 1:** Starlight Mini<br>**Pass 2:** Chronos Fast + Nyx | High-end desktop (NVIDIA RTX) | **~35 hours** *(full cutscene reel)* |
| **C&C: Red Alert 2 Intro** *(~4 min)* | Low-res FMV | `3840×2160` (`4K`) | **Pass 1:** Starlight Mini (2×)<br>**Pass 2:** Proteus + Resolve | **i5-13600K**, **32 GB RAM**, **RTX 4090 (24 GB)** | **~7 hours total** *(~6h Starlight Mini + ~1h Proteus)* |
| **4K 30-sec Clip Comparison** | `1080p` / `4K` (`30 sec`) | `4K` | Starlight Mini | **RTX 4070 (12 GB)** vs **RTX 5090 (32 GB)** | **~8 hours** *(4070)* vs **~30 mins** *(5090)* |

---

## 3. Recommended PC Build Specs for Game Projects

Starlight Mini scales primarily with **NVIDIA Tensor Core throughput** and **VRAM capacity** (higher VRAM allows larger temporal frame windows and prevents out-of-memory slowdowns).

| Component | Minimum Viable (Entry) | Sweet Spot (Price / Performance) | Heavy Production (Multi-Project / 4K) | Why It Matters |
| :--- | :--- | :--- | :--- | :--- |
| **GPU (Critical)** | **RTX 4070 / 4070 Ti** *(12 GB VRAM)* | **RTX 4080 Super / RTX 5070 Ti / RTX 5080** *(16 GB VRAM)* | **RTX 4090 (24 GB)** or **RTX 5090 (32 GB)** | Windows + NVIDIA CUDA/Tensor is mandatory for local Starlight Mini. **16 GB+ VRAM** unlocks faster temporal processing; 24–32 GB avoids VRAM bottlenecks completely. |
| **CPU** | Intel i5-13600K / Ryzen 7 7700X | Intel i7-13700K / 14700K or Ryzen 9 7900X | Ryzen 9 9950X / Intel Core Ultra 9 | Handles `.smk`/`.bik` decoding, FFmpeg encoding, and Pass 2 filter pipelines without starving the GPU. |
| **System RAM** | **32 GB DDR5** | **64 GB DDR5** | **64 GB – 128 GB DDR5** | 64 GB prevents memory pressure during multi-hour renders and background video editing. |
| **Storage** | 1 TB NVMe Gen4 SSD | 2 TB NVMe Gen4 SSD *(OS/Apps + Scratch)* | 2 TB NVMe Scratch + 4 TB+ Archive SSD/HDD | Intermediate lossless/ProRes renders between Pass 1 and Pass 2 consume large amounts of fast scratch space. |
| **Cooling & PSU** | 750W Gold + Good Airflow | 850W ATX 3.0 Gold + 240/360mm AIO | 1000W–1200W ATX 3.0 Platinum + High-Airflow Case | Sustained 100% GPU load for **6–35+ hours** generates heavy sustained heat; good case exhaust is essential. |

---

## 4. Practical Tips Before Starting Long Renders

1. **Always 2× First, Scale to 4K Second:** Feed `640×300` or `720×576` sources into **Starlight Mini** at `2×` (`1080p` / `720p` class), then run **Proteus** + **Chronos Fast** + **Nyx** in a second pass.
2. **Watch Text & UI Elements:** Diffusion models can garble small text, HUD numbers, or distant flags—keep overlay/UI elements separate in game engines when possible, or mask them in post.
3. **Disable Windows Auto-Restart:** Pause Windows Updates and sleep timers before starting 12–35 hour batch jobs.
4. **Archive Your Local Setup:** Back up your tested **Topaz Video Pro 1.7.2 (x64)** installer alongside its downloaded `models` cache folder (`C:\ProgramData\Topaz Labs LLC\...`) and export finished game cutscenes as high-bitrate intermediate masters.


[![BINK-RAD-TOOL-background.png](https://raw.githubusercontent.com/igiteam/sdhd/main/BINK-RAD-TOOL-background.png)](https://raw.githubusercontent.com/igiteam/sdhd/main/BINK-RAD-TOOL-background.png)

[![OPENJKF2_VIDEO_SMK_CONVERT.png](https://raw.githubusercontent.com/igiteam/sdhd/main/OPENJKF2_VIDEO_SMK_CONVERT.png)](https://raw.githubusercontent.com/igiteam/sdhd/main/OPENJKF2_VIDEO_SMK_CONVERT.png)

[![bink_bik_to_smk.png](https://raw.githubusercontent.com/igiteam/sdhd/main/bink_bik_to_smk.png)](https://raw.githubusercontent.com/igiteam/sdhd/main/bink_bik_to_smk.png)

[![SDHD_Comparator_Async_GPU_Decode.1.png](https://raw.githubusercontent.com/igiteam/sdhd/main/SDHD_Comparator_Async_GPU_Decode.1.png)](https://raw.githubusercontent.com/igiteam/sdhd/main/SDHD_Comparator_Async_GPU_Decode.1.png)

[![sw_jkdf2_videos_hd_titlescreen.png](https://raw.githubusercontent.com/igiteam/sdhd/main/sw_jkdf2_videos_hd_titlescreen.png)](https://raw.githubusercontent.com/igiteam/sdhd/main/sw_jkdf2_videos_hd_titlescreen.png)
