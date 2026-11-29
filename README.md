[![Starlight Mini Header](https://raw.githubusercontent.com/igiteam/sdhd/refs/heads/main/image.jpg)](https://sdhd.macosxjs.com)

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


<table>
  <tr>
    <td width="220" align="center" valign="middle">
      <img src="https://raw.githubusercontent.com/igiteam/sdhd/refs/heads/main/nvidia-rtx-5090.png" width="200" alt="NVIDIA GeForce RTX 5090">
    </td>
    <td valign="middle">
      <strong>RTX 5090 — 32GB</strong><br><br>
      Excellent single-GPU workstation foundation for your restoration workload.
    </td>
  </tr>
  <tr>
    <td width="220" align="center" valign="middle">
      <img src="https://raw.githubusercontent.com/igiteam/sdhd/refs/heads/main/nvidia-rtx-pro-6000-blackwell.png" width="200" alt="NVIDIA RTX PRO 6000">
    </td>
    <td valign="middle">
      <strong>RTX PRO 6000 — 96GB</strong><br><br>
      For workloads that genuinely need the additional VRAM, professional features or larger local AI models.
    </td>
  </tr>
  <tr>
    <td width="220" align="center" valign="middle">
      <img src="https://raw.githubusercontent.com/igiteam/sdhd/refs/heads/main/nvidia-8-gpu-server.png" width="200" alt="Supermicro 8-GPU AI Server">
    </td>
    <td valign="middle">
      <strong>8-GPU server</strong><br><br>
      Only makes economic sense when you have enough independent jobs to keep multiple GPUs busy.
    </td>
  </tr>
</table>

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

# Starlight Mini — Render Times & Hardware Guide

## 10-Second Clip (RTX 5090, 240 frames @ 24fps)

| Scenario | Source → Output | Reported Speed | Time for 10s Clip |
|---|---|---|---|
| **Best case** | 480p → 960p (2×) | ~0.9–1.0 fps | **~4–4.5 min** |
| **Animation/clean source** | 640×480 → 1440p (3×) | ~0.4–0.53 fps | **~8–10 min** |
| **Typical HD** | 1080p → 4K (2×) | ~0.1–0.175 fps | **~23–40 min** |
| **Heavy/worst case** | 1080p → 4K (2×), complex motion | ~0.1 fps | **~40 min** |

**Notes:**
- All figures are for the **RTX 5090 32GB** — the fastest consumer card for this workload.
- The 1080p→4K range (0.1–0.175 fps) reflects the spread across user reports; 0.1 fps is the conservative figure, 0.175 fps the optimistic one.
- A 4090 is ~12–15% slower than these numbers, so add roughly 15% if testing on one.
- Topaz officially warns renders can take "hours to multiple days" for longer clips — a 10-second test is the sane way to benchmark before committing.

**Practical takeaway:** test with a 10-second clip at your *actual* target resolution. If you're feeding it 1080p and doubling to 4K, budget **~30–40 minutes per 10 seconds** and plan accordingly.

---

## 10-Minute Video (RTX 5090, 14,400 frames @ 24fps)

| Scenario | Measured Speed (RTX 5090) | Estimated Time for 10-Minute Video |
|---|---|---|
| **Low-resolution animation** (640×480, 3× magnification) | ~0.53 fps | **~7.5 hours** |
| **1080p source** (2× magnification) | ~0.1–0.175 fps | **~22.8–40 hours** |

**Key data source:** In user tests, the RTX 5090 renders 1080p 2× magnification at only about 0.175 fps, roughly 12–15% faster than the RTX 4090. Another user directly reported 1080p 2× magnification only achieves 0.1 fps. Additionally, reports of rendering a 20-second clip taking 2–3 hours also align with the order of magnitude above.

---

## "Best Graphics Card" Assessment

For Starlight Mini, the conclusion is very clear: **the RTX 5090 32GB is the best choice for consumer/prosumer users, and there is no "next tier" option worth the extra expense.**

- **RTX 5090 vs RTX 4090:** The 5090 is approximately **12–15% faster**, with limited improvement, but it is indeed the fastest consumer-grade card.
- **RTX 5090 vs RTX PRO 6000 (96GB):** Professional-grade cards show almost no advantage. Topaz official unofficial testing showed that the RTX PRO 6000 renders a 10-second clip in 31 minutes, while the 5090 takes 37 minutes — a difference of only **6 minutes**. Other users have observed that Starlight Mini's VRAM usage never exceeds 30GB, so the 5090's 32GB is basically sufficient, and the extra VRAM on professional cards goes to waste.
- **Puget Systems' professional testing** also confirms: if you don't need professional drivers or multi-GPU, **the RTX 5090's performance is comparable to the RTX PRO 6000**.

**In simple terms:** don't count on the H100 or RTX PRO 6000 to save you. Their high prices don't translate into faster rendering speeds for Starlight Mini. The RTX 5090 is the current performance ceiling, but even so, for 1080p footage, a 10-minute clip basically means **rendering overnight or longer**.


# Windows Cloud Host Rental — Starlight Mini Reality Check

Starlight Mini needs **Windows + a display driver + DirectX support**. Running it on cloud Windows VMs is itself a major minefield: Topaz officially does not support VM licensing, and users have reported that even with an H100 on Azure Windows VMs, the GPU is not recognized at all because H100 lacks Windows display drivers.

## Windows Cloud Host Rental Cost Comparison (RTX 5090 level)

| Provider / Solution | Windows Support | Graphics Card Model | VRAM | Price (USD) | Price per Hour | Key Limitations |
|---|---|---|---|---|---|---|
| **HOSTKEY** | Virtual server (Windows optional) | RTX 5090 | 32GB | €449/month (≈$0.624/hr) | **~$0.62/hr** | Actual hourly availability uncertain; server-grade environment, may also have driver issues |
| **LowEndTalk listing (LA)** | Windows VPS | RTX 5090 | Not specified | $300/month | **~$0.41/hr** | Forum listing, reliability unknown, no formal SLA |
| **Shadow PC Pro (Power)** | ✅ Native Windows 11 | RTX A4500 (20GB VRAM) | 20GB | Monthly subscription | **Not billed hourly** | **Not a 5090**; VRAM insufficient; Max 8-hour sessions (Always On extra) |
| **Vast.ai / RunPod (Linux)** | ❌ Linux | RTX 5090 | 32GB | $0.37–$1.19/hr | Low | **Cannot run Starlight Mini GUI**, ruled out |



# NVIDIA GeForce RTX 5090 — Key Specifications

The NVIDIA GeForce RTX 5090 features **32 GB of GDDR7 VRAM** on a **512-bit memory bus**, delivering up to **1,792 GB/s (~1.79 TB/s)** of memory bandwidth on the Blackwell architecture.

## Key Specifications

- **VRAM:** 32 GB GDDR7 (512-bit bus, ~1.79 TB/s bandwidth)
- **GPU & Cores:** Blackwell GB202, **21,760 CUDA cores**, 170 4th-gen RT cores, 680 5th-gen Tensor cores (**3,352 AI TOPS**)
- **Clock Speeds:** 2.01 GHz base / ~2.41 GHz reference boost (higher on factory-OC partner models)
- **Power & Interface:** **575W TDP** (1000W+ PSU recommended), PCIe 5.0 x16, DisplayPort 2.1 / HDMI 2.1, DLSS 4

## What 32 GB GDDR7 Enables

- **Gaming:** Handles 4K and high-refresh/8K workloads with full ray tracing and DLSS 4 without memory bottlenecks.
- **AI & Local LLMs:** Supports larger models, longer context windows, and higher batch sizes for fine-tuning (such as 7B–30B models) or quantized 70B+ inference compared to 24 GB cards.
- **3D & Creative Work:** Fits most complex 3D rendering scenes, heavy textures, and generative video/image pipelines in VRAM.

[![starlight-mini-model.png](https://raw.githubusercontent.com/igiteam/sdhd/main/starlight-mini-model.png)](https://raw.githubusercontent.com/igiteam/sdhd/main/starlight-mini-model.png)

[![starlight-mini-model-example.png](https://raw.githubusercontent.com/igiteam/sdhd/main/starlight-mini-model-example.png)](https://raw.githubusercontent.com/igiteam/sdhd/main/starlight-mini-model-example.png)


I've read the Puget Systems article. Here's the cleaned-up version, stripped of ads, navigation, Disqus, and tracking junk, keeping the hardware testing data and image links stacked vertically as you asked.

---

# Best Consumer GPUs for Topaz's Starlight Models (Puget Systems)

## Introduction

Enhancing video footage can be hardware-intensive, especially with AI models. Some models are cloud-only because their requirements exceed even high-end desktops. Topaz Video is available via web and desktop app, with proprietary AI models. Some are "precise" (improve specific aspects without altering pixels), others are "creative"/generative diffusion models like Starlight, which reconstruct each frame while maintaining temporal consistency.

Each Starlight variant targets specific enhancement types, and access depends on local vs. remote processing. Topaz's web platform offers some Starlight models plus the more complex Astra set, but processing is cloud-only, costs credits, and limits models/codecs. High-end workstations can run Topaz Video locally via NeuroServer to process all Starlight variants without cloud costs. No public benchmark existed for current-gen GPU performance on these models locally, so Puget conducted their own tests.

## Testing Methodology

All testing was manual in **Topaz Video version 1.6.1**. Scope: Starlight Mini, Starlight Sharp, Starlight Fast 2, Starlight Precise 2.5. (Starlight Precise 2.6 was not available during testing; now in v1.7.)

Source clip: **1920×1080, H.264 8-bit 4:2:0 AVC, .mp4, 23.976 FPS, 10 seconds runtime.** For each variant, **60 frames (~2.5 seconds)** were processed rather than the full 10 seconds to keep testing manageable. All clips upscaled **2×** (max output 4K/3840×2160).

Five back-to-back exports per card to capture variance. Total Processing Time (TPT) extracted from Topaz log files, averaged across five runs, divided by 60 frames = **seconds per frame (SPF)**. SPF chosen over FPS because even the fastest model takes >1 second per frame.

TPT reflects only actual processing work — **not** model loading, NeuroServer optimization, or export. Real-world usage takes longer.

| Source Video Format | Frames Processed | Upscale Settings | Starlight Variant | # of Processing Runs | SPF Calculation |
|---|---|---|---|---|---|
| 1920×1080 8bit 4:2:0, 23.976 FPS | 60 Frames (2.5 seconds) | 2x | Mini / Fast 2 (Local) / Sharp / Precise 2.5 | 5 | Average TPT of Runs 1–5 ÷ 60 frames |

Processing settings: max process 1, max memory 100%, single GPU. GPU settings optimized for single-video processing; default image sequence frame rate matched clip at 23.976 FPS. Encoding codec: **ProRes 422 LT** for all exports (to isolate processing from encoding performance). Other codecs, input resolutions, and output settings were not tested. Longer clips should scale directly with frame count.

## Test Setup

**Test Platform:**
- CPU: AMD Ryzen Threadripper PRO 9965WX
- Cooler: Asetek 836S-M1A 360mm
- Motherboard: ASUS Pro WS WRX90E-SAGE SE (BIOS 1317)
- RAM: 2× DDR5-6400 ECC Reg. 16GB (128GB total)
- PSU: EVGA SuperNOVA 1600W P2
- Storage: Samsung 980 Pro 2TB
- OS: Windows 11 Pro 64-bit (26200)

**AMD GPU:** Sapphire Nitro+ Radeon RX 9070 XT OC (Driver 26.6.4)

**NVIDIA GPUs:** RTX 5090, RTX 5080, ASUS PRIME RTX 5070 Ti OC, RTX 5070, PNY RTX 5060 Ti (16GB) (Driver 610.62)

**Software:** Topaz Video 1.6.1

The Threadripper PRO 9965WX platform was chosen after testing several CPUs; it performed **10% faster** than consumer-class models like Intel Core Ultra 7 270K Plus and AMD Ryzen 9 9950X3D. Consumer CPUs are acceptable (Topaz Video is mainly GPU-intensive), but Threadripper eliminates bottlenecks and provides extra PCIe bandwidth. Workstation-class Threadripper PRO chosen over standard Threadripper for additional PCIe bandwidth to test 1–4 GPU scaling (upcoming article). Intel Arc B580 excluded (incompatible with all these models). Drivers were latest at testing start; newer versions may change results.

## Starlight Consumer GPU Performance Analysis

Each variant serves a specific purpose — some optimize speed, others detail recovery. Workflows may use one variant or a combination.

### Starlight Mini

Designed to restore heavily degraded footage (film, archival). **NVIDIA only.**

| GPU | Seconds per Frame (SPF) | Relative Performance |
|---|---|---|
| **RTX 5090** | **~8 sec** | **Fastest** (baseline) |
| RTX 5080 | ~13 sec | ~60% slower than 5090 |
| RTX 5070 Ti | ~14.3 sec | ~10% slower than 5080 |
| RTX 5070 | ~20 sec | Much slower |
| RTX 5060 Ti (16GB) | ~27 sec | ~26% slower than 5070 |

For archival restoration without strict time constraints, a slower budget GPU is viable. Faster cards matter for longer clips or larger volumes.

### Starlight Sharp

Enhances low-resolution footage, specializes in recovering fine facial features and small distant faces. **NVIDIA only; requires ≥16GB VRAM** (RTX 5070 excluded).

| GPU | Seconds per Frame (SPF) | Relative Performance |
|---|---|---|
| **RTX 5090** | **~1 sec** | **Fastest** (baseline) |
| RTX 5080 | <3 sec | Near-identical to 5070 Ti |
| RTX 5070 Ti | <3 sec | Near-identical to 5080 |
| RTX 5060 Ti (16GB) | ~5 sec | Slowest |

For Starlight Sharp, the **RTX 5070 Ti offers the best cost-to-performance ratio**; the 5090 suits multi-variant workflows or high volume.

### Starlight Fast 2 (Local)

Works with higher-quality footage, optimized for speed on consumer NVIDIA GPUs. **NVIDIA only; requires ≥16GB VRAM** (RTX 5070 excluded).

| GPU | Seconds per Frame (SPF) | Relative Performance |
|---|---|---|
| **RTX 5090** | **~1 sec** | **Fastest** (>10× faster than others) |
| RTX 5060 Ti (16GB) | ~14–16 sec | Edges out RTX 5080 |
| RTX 5070 Ti | ~14–16 sec | — |
| RTX 5080 | ~14–16 sec | — |

The 5060 Ti edging out the 5080 suggests a **memory bottleneck**: the faster 5080 is more affected by VRAM constraints relative to its compute potential. All current-gen consumer cards cap at 16GB, so >16GB behavior is untested. The 5090 is the clear choice for best performance (>10× faster, far eclipsing its price).

### Starlight Precise 2.5

Works best with high-quality video, **not** well-suited for heavily degraded footage. Designed to improve AI-generated content with a soft/plastic/artificial look. **Only model supporting AMD.**

| GPU | Seconds per Frame (SPF) | Relative Performance |
|---|---|---|
| **RTX 5090** | **~5 sec** | **Fastest** (baseline) |
| RTX 5080 | ~6.85 sec | 37% slower than 5090 |
| RTX 5070 Ti | ~8.2 sec | ~20% gap vs 5080 |
| RTX 5070 | ~14 sec | Substantially slower |
| RTX 5060 Ti (16GB) | ~16.8 sec | 20% slower than 5070 |
| AMD RX 9070 XT | ~54 sec | >3× slower than slowest NVIDIA |

The ~20% gap between 5080 and 5070 Ti may make the cheaper card appealing. **AMD not recommended** — NVIDIA delivers much better performance and compatibility across all variants (assuming VRAM requirements met).

## Which GPU Is Best for Topaz Video's Starlight?

**RTX 5090** is the clear choice for single consumer GPU maximizing performance across all Starlight variants — but it's expensive. For full flexibility across all variants on a budget, the pool narrows to **RTX 5080, 5070 Ti, and 5060 Ti (16GB)**. The **5080** maximizes performance in that group; the **5070 Ti** is often very close for budget-constrained users.

**RTX 5060 Ti (16GB)** is most affordable but has extremely long processing times — only for non-time-constrained users with short clips. The 16GB version is hard to find; the 8GB version is insufficient for most models.

**RTX 5070's 12GB VRAM** only supports Starlight Mini and Precise 2.5 — poor fit for all variants.

**AMD RX 9070 XT** is technically compatible with Precise 2.5 only, and performance is too low to recommend. NVIDIA with ≥16GB is better for all Starlight variants plus Topaz's classical GAN models.


| # | Full Official Name | VRAM | RunPod Price | Notes |
|---|---|---|---|---|
| 1 | **NVIDIA RTX PRO 6000 Blackwell Server Edition** | **96GB** | **$2.69/hr** | The "best" card on the list. Server-grade Blackwell. Fastest for Starlight Mini, but 96GB goes unused (model never exceeds ~30GB). |
| 2 | **NVIDIA GeForce RTX 5090** | **32GB** | **$1.39/hr** | Consumer flagship. ~16% slower than the PRO 6000 on Starlight Mini, but half the rental price and enough VRAM. |


[![Starlight Video Clip](https://wp-cdn.pugetsystems.com/2026/09/Starlight-Video-Clip-1024x575.png)](https://wp-cdn.pugetsystems.com/2026/09/Starlight-Video-Clip-1024x575.png)

[![Topaz Video Starlight Screenshot](https://wp-cdn.pugetsystems.com/2026/09/Topaz-Video-Starlight-Screenshot-1024x558.png)](https://wp-cdn.pugetsystems.com/2026/09/Topaz-Video-Starlight-Screenshot-1024x558.png)

[![Processing Settings](https://wp-cdn.pugetsystems.com/2026/09/Settings-1-of-3.png)](https://wp-cdn.pugetsystems.com/2026/09/Settings-1-of-3.png)

[![GPU Settings](https://wp-cdn.pugetsystems.com/2026/09/Settings-2-of-3.png)](https://wp-cdn.pugetsystems.com/2026/09/Settings-2-of-3.png)

[![Default Export Settings](https://wp-cdn.pugetsystems.com/2026/09/Settings-3-of-3.png)](https://wp-cdn.pugetsystems.com/2026/09/Settings-3-of-3.png)

[![Consumer Starlight Mini Score](https://wp-cdn.pugetsystems.com/2026/09/Consumer_StarlightMini_Score_Topaz161_v04-978x1024.png)](https://wp-cdn.pugetsystems.com/2026/09/Consumer_StarlightMini_Score_Topaz161_v04-978x1024.png)

[![Consumer Starlight Sharp Score](https://wp-cdn.pugetsystems.com/2026/09/Consumer_StarlightSharp_Score_Topaz161_v03-978x1024.png)](https://wp-cdn.pugetsystems.com/2026/09/Consumer_StarlightSharp_Score_Topaz161_v03-978x1024.png)

[![Consumer Starlight Fast 2 Score](https://wp-cdn.pugetsystems.com/2026/09/Consumer_StarlightFast2_Score_Topaz161_v03-978x1024.png)](https://wp-cdn.pugetsystems.com/2026/09/Consumer_StarlightFast2_Score_Topaz161_v03-978x1024.png)

[![Consumer Starlight Precise 2.5 Score](https://wp-cdn.pugetsystems.com/2026/09/Consumer_StarlightPrecise25_Score_Topaz161_v03-978x1024.png)](https://wp-cdn.pugetsystems.com/2026/09/Consumer_StarlightPrecise25_Score_Topaz161_v03-978x1024.png)

[![Computer Icon](https://wp-cdn.pugetsystems.com/2022/12/computer-icon-150x150.png)](https://wp-cdn.pugetsystems.com/2022/12/computer-icon-150x150.png)

---

**Note on discrepancies with your earlier README data:** Puget's testing shows the RTX 5090 at **~8 sec/frame for Starlight Mini** on 1080p 2× input. That's **0.125 fps** — which sits right in the middle of the "0.1–0.175 fps" range you already have. Good, that corroborates rather than contradicts. But note Puget tested **Starlight Mini 1.6.1**, before the 1.7.0 "~2× faster on >12GB VRAM" update — so real-world 5090 performance on 1.7.0+ should be roughly **~4 sec/frame** (~0.25 fps), which is *faster* than your README's optimistic 0.175 fps figure. Worth flagging if you want the doc to stay current.

## **1. The workflow is sound**

Your proposed pipeline:

### Pass 1

**Topaz Starlight Mini**

AI reconstruction, temporal consistency, restoration of damaged textures and details.

### Pass 2A

**Proteus / Iris / Artemis**

Additional scaling and image enhancement to reach 4K.

### Pass 2B

**Chronos Fast**

Frame interpolation to increase frame rate.

### Pass 2C

**Nyx / DaVinci Resolve**

Noise cleanup, grain restoration and final colour correction.

### Final output

**1080p / 4K remastered game footage**

This is a sensible architecture. Each stage has a different responsibility.

## SDHD – Video Restoration, Conversion & Production

### Core Areas

1. **Video restoration:** Topaz Starlight Mini, Proteus, Chronos and Nyx.
2. **Legacy game video conversion:** BINK, Smacker (`.smk`) and `.bik` workflows.
3. **Hardware research:** RTX 5090, RTX 4090, RTX PRO 6000 and H200 comparisons.
4. **Production planning:** Render-time benchmarks, storage, RAM, GPU and workstation specifications.
5. **Integration with igiteam:** A pipeline connecting original game assets, the Mac development environment and restored cinematics.

### Eight-GPU Parallel Video Processing

An eight-GPU server can process eight separate videos simultaneously, with one video assigned to each GPU. This is the key advantage when restoring large collections of game cinematics and video footage.

The distinction:

- **1 GPU:** Processes 1 video at a time.
- **8 GPUs:** Can process 8 independent videos concurrently.
- **Total throughput:** Potentially 8 videos in the time it takes one GPU to process one video, assuming comparable per-GPU performance and no shared-resource bottlenecks.

### Example: Eight Simultaneous Restoration Jobs

| GPU | Assigned workload |
|---|---|
| GPU 1 | Dark Forces 2 cinematics |
| GPU 2 | Red Alert 2 cinematics |
| GPU 3 | Project IGI cinematics |
| GPU 4 | Hidden & Dangerous cinematics |
| GPU 5 | Jedi Knight cinematics |
| GPU 6 | GoldenEye cinematics |
| GPU 7 | Medal of Honor cinematics |
| GPU 8 | Wii cutscene restoration |

### The Actual Advantage

**Eight simultaneous restoration jobs instead of eight sequential jobs.**

This is a completely different proposition when processing entire game libraries containing hours of footage.

The goal is to maximise total restoration throughput by running independent video-processing workloads across all eight GPUs, rather than attempting to make a single video render eight times faster.

Topaz must support independent concurrent processing across the GPUs. The system also needs sufficient licensing, memory, CPU capacity and storage bandwidth to keep all eight GPUs working efficiently.

# Multi-GPU Server Comparison — RTX PRO 6000 vs H200

## The 8× RTX PRO 6000 Server Specifications

| Spec | Detail |
|---|---|
| **GPUs** | 8× NVIDIA RTX PRO 6000 Blackwell Server Edition (96GB GDDR7 each) |
| **Total VRAM** | 768GB across 8 cards |
| **CPU** | Dual AMD EPYC 9555 (128 cores total) |
| **RAM** | 768GB DDR5 ECC RDIMM |
| **Storage** | 2× 512GB NVMe + 3× 3.84TB NVMe |
| **PSUs** | 4× 3200W Titanium (3+1 redundant) |
| **OS** | Ubuntu Linux 24.04 LTS |
| **Price** | £213,576 inc VAT |

This is a 4U 8-GPU server with eight RTX PRO 6000 Blackwell Server Edition cards — the same GPU model as the RunPod listing, passively cooled, no display outputs, designed for rack deployment.

---

## Difference Between the 8× RTX PRO 6000 and the 8× H200 Server

The core difference is **what each machine is built to do well**. For Starlight Mini, neither is ideal, but the RTX PRO 6000 is the less wrong choice.

| Feature | **8× RTX PRO 6000 Blackwell Server** | **8× H200 SXM** |
|---|---|---|
| **Architecture** | Blackwell (newest) | Hopper |
| **VRAM per GPU** | 96 GB GDDR7 | 141 GB HBM3e |
| **Memory Bandwidth** | ~1.6 TB/s (GDDR7) | **~4.8 TB/s** (HBM3e) |
| **Interconnect** | **PCIe Gen5** (no NVLink) | **NVLink 4.0** (450 GB/s per chip) |
| **Key Strength** | FP4 support, RT Cores, rendering/simulation | Massive memory bandwidth, large-model inference |
| **Key Weakness** | Slower memory, no NVLink for multi-GPU scaling | No FP4, older architecture |
| **Price (approx.)** | £213,576 | $289,000–$325,000 |

**The H200 is a memory-bandwidth monster.** It uses HBM3e memory with ~4.8 TB/s bandwidth. That bandwidth is designed for serving massive language models with long context windows, where the GPU is constantly waiting on memory. Starlight Mini is a diffusion video model; it does not need that kind of memory throughput.

**The RTX PRO 6000 is a more general-purpose Blackwell card.** It has 96GB of GDDR7 and ~1.6 TB/s bandwidth. It also supports FP4 and has RT cores, which the H200 lacks. For Starlight Mini, the extra VRAM beyond ~30GB goes unused, so the 96GB is already overkill. The H200's 141GB is even more overkill, at a higher price.

**Neither machine will make Starlight Mini scale across all eight GPUs.** Topaz's multi-GPU support is limited and historically buggy. Even with a Pro license, the realistic use case is running **eight separate videos at once**, one per GPU—not making a single video render eight times faster. A Topaz staff member stated in May 2025 that Starlight Mini did not support multi-GPU yet, and later community reports show it often ignores GPU selection entirely.

**The H200 server costs more and delivers nothing extra for your workload.** A comparable 8× H200 system runs well over £300,000. You would be paying a premium for memory bandwidth that Starlight Mini cannot use.

**Verdict:** If you were forced to pick one of these two machines for Starlight Mini, pick the **8× RTX PRO 6000**. But the sane answer is a single RTX 5090 or a single PRO 6000, not an eight-GPU server of either type.

---

## Your Two-Computer Plan: Video vs. Coding/Text

**You do not need two computers for this.** Your plan assumes the video machine (the 8× GPU server) would be too busy or too specialized to also handle coding and text work. That is not how this works.

Here is the reality:

**The video server will be idle most of the time.** Starlight Mini uses **one GPU at a time**. While it renders a video, seven of the eight GPUs in that £213k server sit completely idle. The CPU (128 cores) and RAM (768GB) are also barely touched. You could run your coding environment, text editors, browser, and even a local LLM on the same machine without any conflict.

**A single RTX 5090 is the sane video card.** For Starlight Mini specifically, Puget Systems testing shows the RTX 5090 performs comparably to the RTX PRO 6000 Workstation Edition. The 5090 costs roughly £4,000. The 8-GPU server costs £213,000. You are paying 50× the price for a machine that will use one GPU at a time.

**"Coding and text" does not require a second server.** If you mean writing code, running a text editor, or browsing documentation, a normal desktop PC handles that. If you mean running local LLMs for text generation, a single RTX 5090 with 32GB VRAM can run quantized 30B-class models comfortably. You do not need a second £200k server for that.

### What £500,000 actually buys you, sensibly

- **One** high-end workstation with an **RTX 5090** (or RTX PRO 6000 Workstation Edition if you insist on the "best" card) for Starlight Mini rendering.
- **Plenty of fast NVMe storage** for source footage and intermediate renders.
- **A good CPU and 64–128GB RAM** for the rest of your workflow.
- **Money left over** for cloud rental if you ever need to test something on different hardware.

**The two-computer plan is solving a problem that does not exist.** One machine can do both jobs, and it does not need to be an eight-GPU server.

# Supermicro SYS-821GE-TNHR — 8× NVIDIA H200 SXM Server

## Highlights

| Spec | Detail |
|---|---|
| **Platform** | Supermicro SYS-821GE-TNHR |
| **GPU** | 8× NVIDIA H200 SXM (HGX H200 baseboard), 700W TDP each |
| **GPU Memory** | 141 GB HBM3e per GPU (**1,128 GB total**) |
| **Interconnect** | NVLink with NVSwitch |
| **CPU** | 2× 5th Gen Intel Xeon Platinum 8558P, 48C/97T, 260MB cache, 2.70 GHz, 350W TDP |
| **System Memory** | Up to 2 TB DDR5 5600MT/s RDIMM (32× DIMM slots) |
| **Storage** | 8× 2.5" NVMe PCIe 4.0 SSDs (3.84 TB, 1DWPD) + 1× M.2 NVMe PCIe 4.0 (960 GB) |
| **Networking** | 8× ConnectX-7 NICs |
| **Cooling** | Air-cooled (10 heavy-duty fans); direct liquid-cooled alternatives available |
| **Power Supply** | 6× 3000W redundant (3+3), Titanium-rated (96% efficiency) |
| **Form Factor** | 8U rackmount |

## Key Specifications Breakdown

**GPU / 01**
- **GPU:** NVIDIA H200 SXM (HGX H200 baseboard)
- **GPU Count:** 8× NVIDIA H200 SXM GPUs, 700W TDP each
- **GPU Memory:** 141 GB HBM3e per GPU (1,128 GB total)
- **Interconnect:** NVLink with NVSwitch

**Host / 02**
- **CPU:** 2× 5th Gen Intel Xeon Platinum 8558P, 48C/97T, 260M cache, 2.70 GHz, 350W TDP
- **System Memory:** Up to 2 TB DDR5 5600MT/s RDIMM (32× DIMM slots)

**I/O / 03**
- **Storage:** 8× 2.5" NVMe PCIe 4.0 SSDs (3.84 TB, 1DWPD) + 1× M.2 NVMe PCIe 4.0 (960 GB)
- **Networking:** 8× ConnectX-7 NICs

**Power & Form / 04**
- **Cooling:** Air-cooled (10 heavy-duty fans); direct liquid-cooled alternatives available
- **Power Supply:** 6× 3000W redundant (3+3), Titanium-rated (96% efficiency)
- **Form Factor:** 8U rackmount

## How This Compares to the 8× RTX PRO 6000 Server

| Feature | **Supermicro SYS-821GE-TNHR (8× H200 SXM)** | **8× RTX PRO 6000 Blackwell Server** |
|---|---|---|
| **GPU Architecture** | Hopper | Blackwell |
| **VRAM per GPU** | 141 GB HBM3e | 96 GB GDDR7 |
| **Total VRAM** | 1,128 GB | 768 GB |
| **Memory Bandwidth** | ~4.8 TB/s (HBM3e) | ~1.6 TB/s (GDDR7) |
| **Interconnect** | NVLink + NVSwitch | PCIe Gen5 (no NVLink) |
| **CPU** | 2× Intel Xeon Platinum 8558P (48C/97T each) | Dual AMD EPYC 9555 (128 cores total) |
| **System RAM** | Up to 2 TB DDR5 | 768 GB DDR5 |
| **Networking** | 8× ConnectX-7 NICs | 2× 10GbE |
| **Power** | 6× 3000W (3+3 redundant) | 4× 3200W (3+1 redundant) |
| **Form Factor** | 8U | 4U |
| **Price (approx.)** | ~$289,000–$325,000 | £213,576 inc VAT |

## What This Means for Starlight Mini

**The H200's massive memory bandwidth (~4.8 TB/s HBM3e) is wasted on Starlight Mini.** That bandwidth is built for serving large language models with long context windows and memory-bound AI workloads. Starlight Mini is a diffusion video model—it does not need that kind of memory throughput.

**The NVLink/NVSwitch interconnect is also wasted.** Starlight Mini uses one GPU at a time. Even with eight H200s connected via NVSwitch, the model will not scale a single video across multiple GPUs. The realistic use case is running eight separate videos simultaneously, one per GPU.

**Neither the H200 server nor the RTX PRO 6000 server will make Starlight Mini faster on a single video.** For single-video rendering, a single RTX 5090 or a single RTX PRO 6000 Workstation Edition performs comparably to any of these eight-GPU servers.


## **igiteam remastering pipeline**

1. **Original game**

   Extract original cinematics, FMVs, textures and audio from the source game.

2. **Mac development environment**

   Develop the remake, rebuild environments, implement gameplay and integrate assets.

3. **SDHD restoration**

   Process original video through Starlight Mini, Proteus, Chronos and Nyx.

4. **Post-production**

   Review the restored footage, correct colour, preserve audio and prepare final video masters.

5. **Back to the remake**

   Integrate the finished cinematics into the game, test playback and check synchronisation.

6. **Release**

   Deliver the finished remake with improved presentation and preserved original content.


| Original material | Potential improvement |
|---|---|
| PS1/PS2 cinematics | AI reconstruction and 4K output |
| PC `.smk` videos | Improved resolution and frame rate |
| Wii cutscenes | Restoration and cleanup |
| DVD game footage | Noise reduction and upscaling |
| Gameplay recordings | Higher-resolution presentation |
| Original audio | Separate restoration and synchronisation |


[![starlight-mini-resolutions.png](https://raw.githubusercontent.com/igiteam/sdhd/main/starlight-mini-resolutions.png)](https://raw.githubusercontent.com/igiteam/sdhd/main/starlight-mini-resolutions.png)

[![starlight-mini-upscale-test.png](https://raw.githubusercontent.com/igiteam/sdhd/main/starlight-mini-upscale-test.png)](https://raw.githubusercontent.com/igiteam/sdhd/main/starlight-mini-upscale-test.png)
