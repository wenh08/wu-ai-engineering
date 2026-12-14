# Experiment log

Status through December 14, 2026. This log summarizes development checkpoints, test records and historical run evidence.

## First verified Wan 2.2 stock render

The December 14 run used an approved Mira opening frame and seed 42 on one 96 GB RTX PRO 6000 Blackwell Max-Q. Both full FP8 experts stayed resident through the live high-to-low-noise transition, with FP16 CUDA autocast. Admission completed 17 updates before the separate stock render ran all 40 denoising steps.

| Result | Verified outcome |
| --- | --- |
| First Mira clip | Stock Wan 2.2 I2V A14B, 40 steps, 142.07 seconds including model loading and encoding |
| Recovered MP4 | H.264, 512 × 288, 33 frames at 16 fps, 2.0625 seconds |
| Playback and integrity | SHA-256 matched the generation record. FFmpeg decoded every frame, and QuickTime played through the end. |
| Second matched clip | The thermal watchdog stopped compute after step 25, following three confirmed readings at or above 87 °C. No second video was written. |
| Recovery and cleanup | Recovered the playable clip and verified the interrupted archive. The independent cleanup watchdog confirmed removal after explicit authorization. |

The run demonstrated a complete stock generation and recovery path for one of the two planned shots. The matched pair and visual-quality review remain open. The run performed zero optimizer updates.

## Earlier experiments

| Experiment | Observation | Correction or outcome |
| --- | --- | --- |
| Native OpenAI synthetic pilot | The client decoded a reference-guided edit. A structured comparison identified the expected change, and a reasoning call exercised a mock recovery action. | Verified the API and local handling paths with controlled inputs. |
| Mira single-reference still | The edit retained parts of the visual identity and palette. Braid layout and garment detail changed. | Retained human review for likeness, costume and style. Production quality remains unverified. |
| A14B GPU attempt 1 | Video latent caching completed. Text conditioning failed because the offline UMT5 tokenizer directory lacked its expected configuration. | Added the pinned configuration and an offline load-and-tokenize check ahead of weight staging. Recovered and verified 8 artifacts before confirmed shutdown. |
| A14B GPU attempt 2 | Real VAE and UMT5 conditioning completed for all 10 staged clips. Stock sampling completed 15 of 40 steps and failed at the expert transition. | Traced device placement in the sampler, changed stock expert residency, and exercised the correction in local fixtures. Recovered and verified 11 files before confirmed shutdown. |
| Paused GPU preflight | A synthetic CUDA Conv3d probe passed under the intended mixed-precision conditions. The session stopped during weight staging. | Recovered setup evidence and confirmed shutdown. Full expert loading remained pending for this probe. |
| Local recovery and reliability verification | The latest checkpoint recorded 36 passing local tests plus a bounded transfer and decode rehearsal. | Verified that corrupt or mismatched recovery evidence leaves training blocked. Full-model CUDA inference across the corrected switch is the next gate. |

The earlier Mira A14B attempts produced zero optimizer updates, adapter checkpoints or completed stock MP4s. The training and checkpoint-evaluation path has local fixture coverage. Its real GPU result is still open.

[GPU failure analysis](GPU-ENGINEERING.md) · [Training workflow](MODEL-TRAINING.md) · [Next milestones](ROADMAP.md)
