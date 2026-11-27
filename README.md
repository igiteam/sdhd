Topaz Starlight Mini is a local desktop diffusion-based video upscaling model from Topaz Labs designed to restore old, low-resolution, or degraded footage—such as VHS, Mini-DV, SD, interlaced, and 8–16mm film—at up to 4K resolution. Unlike older GAN models, it analyzes surrounding frames for temporal consistency and runs locally on supported hardware rather than relying solely on cloud credits.

Key Capabilities & Output

• Target footage: Best suited for archival, vintage, compressed, or damaged video rather than clean modern source material.
• Resolution & formats: Supports outputs up to 4K (from a minimum 1280×720) with codecs including AV1, VP9, H.264, and H.265 (plus EXR and interlaced frame handling in Video AI).
• Visual character: Produces natural-looking faces and reduced flicker or banding, often with a softer look or subtle haze that may benefit from minor brightness or contrast tweaks.
• Performance trade-offs: Because it uses diffusion, rendering is much slower than standard non-diffusion models, though local rendering avoids per-frame cloud credit costs.

Hardware & Software Requirements

According to Starlight Mini documentation, running the model locally requires:
• NVIDIA: 10GB+ VRAM minimum (16GB+ recommended), compute capability 7.0+, and 32GB system RAM (version 1.7.0 removed the Pro account requirement for Starlight Mini and roughly doubled speed on NVIDIA cards with over 12GB VRAM).
• AMD: 20GB+ VRAM and 32GB system RAM.
• Mac: Apple Silicon with 36GB+ unified memory.
For more details on the broader diffusion lineup, see Project Starlight. Users on Reddit agree that Starlight Mini uses surrounding frames to maintain temporal coherence and benefits from higher VRAM. Similarly, users in a Facebook group agree that it renders old, compressed footage and faces naturally without heavy over-smoothing, despite slow render speeds.
See how Starlight Mini compares to cloud Project Starlight on archival footage like VHS and Mini-DV:
