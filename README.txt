# DFRP — DLSS Frame Rate Push

DFRP is an experimental, standalone AI-assisted frame-generation and frame-pacing project. It explores optional 2× and 3× generated-frame modes, with a focus on smooth motion, low latency, image quality, and efficient GPU and memory use.

## Project Goals

- Explore support for NVIDIA RTX 20, 30, 40, and 50 series GPUs, plus AMD GPUs.
- Keep DFRP independent from DLSS and FSR; report compatibility and limitations clearly.
- Show native rendered FPS and generated display FPS separately.
- Measure frame pacing, latency, visual artifacts, GPU load, and memory use.
- Provide safe fallbacks and user-controlled settings.

## Important

Generated frames can make motion appear smoother, but they do not increase the game's native rendering or simulation rate and may add latency or visual artifacts. Actual results depend on the game, GPU, drivers, and available motion data. DFRP is experimental and does not promise a specific FPS, image quality, or hardware compatibility.