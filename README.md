# Wu AI Engineering

**Wu Studio is a native macOS application I’m developing for reference-guided image generation and character-consistent video experimentation.** It brings image editing, clip review, model training, and evaluation into one workspace for animation workflows.

A convincing still can lose a character’s likeness, costume details, or visual style once it moves. Wu Studio uses approved references and source clips to make those changes easier to spot. OpenAI supports reference-guided image edits, structured comparisons, and bounded orchestration decisions. A separate Linux GPU worker runs the model workloads. Wan 2.2 I2V A14B is the image-to-video base under evaluation, and LoRA is the planned way to adapt it to a character while keeping the base weights frozen.

## First verified Wan 2.2 video

On December 14, 2026, Wu Studio recovered its first complete stock Wan 2.2 I2V A14B clip from a live GPU run. The Mira clip completed all **40 denoising steps** in **142 seconds**, including model loading and encoding. The recovered MP4 runs **2.06 seconds** at **512 × 288**, with **33 frames at 16 fps**. Wu Studio verified its SHA-256 and decoded every frame. QuickTime played the clip to the end.

Both full FP8 experts passed the CUDA transition check. An independent thermal watchdog stopped the second render after step 25, leaving one of the two planned clips complete. The run used the stock model without an adapter. [Read the experiment log](EXPERIMENT-LOG.md#first-verified-wan-22-stock-render)

## Engineering highlights

- **Native OpenAI integration.** Verified reference-guided image editing and structured visual analysis through the OpenAI API. A single approved Mira portrait edit preserved several visual cues while changing details in the braid and garment. Those changes became explicit review criteria.
- **Reproducible video data.** Prepared and verified a split of 8 training clips, 2 validation clips, and 3 final-test clips. Checked decoded dimensions, frame counts, opening-frame alignment, and clip-to-cache completeness. The final-test media stayed local during GPU runs.
- **Wan and Musubi integration.** Ran real VAE and UMT5 conditioning on a CUDA worker. Traced a stock inference crash at the high-to-low-noise expert handoff to device placement in the pinned sampler. The corrected configuration kept both full experts on CUDA through the handoff and completed the first 40-step stock render.
- **Recovery and spending controls.** Implemented a fail-closed training gate tied to verified stock video recovery. Historical interrupted sessions recovered hash-verified evidence and confirmed cloud shutdown. The shutdown and recovery checkpoint passed 77 local tests, including simulated provider cleanup and interrupted transfers.

## Development status

| Status | Capability |
| --- | --- |
| Completed and verified within test scope | Native API calls, clip preparation, real GPU conditioning, the full-weight CUDA expert transition, and one complete stock video recovered to the Mac |
| In progress | Recover the second matched stock video. Local simulations cover checkpoint evaluation and bounded corrective training. |
| Experimental | Mira LoRA training and production-quality character and style consistency |

The live stock run completed zero optimizer updates. Production-quality Mira likeness and animation style still require visual evaluation.

## Technology stack

| Layer | Technologies |
| --- | --- |
| Desktop | Swift, SwiftUI, macOS |
| AI services | OpenAI GPT Image, Responses API, function calling and structured visual assessment |
| Training and inference | Python, Musubi Tuner, Wan 2.2 I2V A14B, LoRA, PyTorch, CUDA |
| Data and media | FFmpeg, PyAV, safetensors, SHA-256 |
| GPU infrastructure | Linux GPU workers, NVIDIA GPUs, mixed precision, VRAM telemetry and bounded cloud sessions |

## Roadmap

1. Recover the second matched stock video with the same settings and thermal safeguards.
2. Run a bounded LoRA experiment, compare checkpoints against matched stock renders, then assess the selected candidate on held-out footage.

## Documentation

| File | What it covers |
| --- | --- |
| [Architecture](ARCHITECTURE.md) | Native app, OpenAI services, GPU worker, and training gates |
| [OpenAI integration](OPENAI-INTEGRATION.md) | Verified image and reasoning capabilities, plus planned expansion |
| [Model training](MODEL-TRAINING.md) | Dataset preparation, Musubi workflow, LoRA, and evaluation |
| [GPU engineering](GPU-ENGINEERING.md) | FP8 and FP16 roles, expert placement, and memory planning |
| [Experiment log](EXPERIMENT-LOG.md) | Observations, failures, corrections, and open questions |
| [Reliability](RELIABILITY.md) | Tests, recovery, transfer integrity, and spending safeguards |
| [Roadmap](ROADMAP.md) | Milestones and the evidence required to close them |
| [Licenses](LICENSES.md) | Upstream software, model terms, and media rights |

This repository documents the engineering behind Wu Studio. The application is proprietary.
