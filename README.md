# Wu AI Engineering

**Wu Studio is a native macOS application I’m developing for reference-guided image generation and character-consistent video experimentation.** It brings image editing, clip review, model training, and evaluation into one workspace for animation workflows.

A convincing still can lose a character’s likeness, costume details, or visual style once it moves. Wu Studio uses approved references and source clips to make those changes easier to spot. OpenAI supports reference-guided image edits, structured comparisons, and bounded orchestration decisions. A separate Linux GPU worker runs the model workloads. Wan 2.2 I2V A14B is the image-to-video base under evaluation, and LoRA is the planned way to adapt it to a character while keeping the base weights frozen.

## Engineering highlights

- **Native OpenAI integration.** Verified reference-guided image editing and structured visual analysis through the OpenAI API. A single approved Mira portrait edit preserved several visual cues while changing details in the braid and garment. Those changes became explicit review criteria.
- **Reproducible video data.** Prepared and verified a split of 8 training clips, 2 validation clips, and 3 final-test clips. Checked decoded dimensions, frame counts, opening-frame alignment, and clip-to-cache completeness. The final-test media stayed local during GPU runs.
- **Wan and Musubi integration.** Ran real VAE and UMT5 conditioning on a CUDA worker. Traced a stock inference crash at the high-to-low-noise expert handoff to device placement in the pinned sampler. The corrected residency configuration passed a local regression and awaits a full-model CUDA test.
- **Recovery and spending controls.** Implemented a fail-closed training gate tied to verified stock video recovery. Historical interrupted sessions recovered hash-verified evidence and confirmed cloud shutdown. The latest development checkpoint records 36 passing local tests.

## Development status

| Status | Capability |
| --- | --- |
| Completed and verified within test scope | Native API calls, one approved portrait edit, clip preparation, real GPU conditioning caches, and interrupted-run artifact recovery |
| Partially implemented | Adaptive checkpoint evaluation, bounded corrective training, and full-model compatibility checks. Local simulations cover the workflow. |
| Experimental | Wan 2.2 I2V A14B expert transition, complete stock rendering, and Mira LoRA training and evaluation |

The Mira A14B GPU attempts ended before any optimizer updates. A complete stock render under the corrected configuration and production-quality Mira generation remain unverified.

## Technology stack

| Layer | Technologies |
| --- | --- |
| Desktop | Swift, SwiftUI, macOS |
| AI services | OpenAI GPT Image, Responses API, function calling and structured visual assessment |
| Training and inference | Python, Musubi Tuner, Wan 2.2 I2V A14B, LoRA, PyTorch, CUDA |
| Data and media | FFmpeg, PyAV, safetensors, SHA-256 |
| GPU infrastructure | Linux GPU workers, NVIDIA GPUs, mixed precision, VRAM telemetry and bounded cloud sessions |

## Roadmap

1. Verify the corrected expert transition on CUDA with both full Wan experts.
2. Decode and recover complete stock baseline videos before enabling the training gate.
3. Run a bounded LoRA experiment, compare checkpoints against matched stock renders, then assess the selected candidate on held-out footage.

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
