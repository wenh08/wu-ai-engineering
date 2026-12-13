# Experiment log

Status through December 12, 2026. This log summarizes development checkpoints, test records and historical run evidence.

| Experiment | Observation | Correction or outcome |
| --- | --- | --- |
| Native OpenAI synthetic pilot | The client decoded a reference-guided edit. A structured comparison identified the expected change, and a reasoning call exercised a mock recovery action. | Verified the API and local handling paths with controlled inputs. |
| Mira single-reference still | The edit retained parts of the visual identity and palette. Braid layout and garment detail changed. | Retained human review for likeness, costume and style. Production quality remains unverified. |
| A14B GPU attempt 1 | Video latent caching completed. Text conditioning failed because the offline UMT5 tokenizer directory lacked its expected configuration. | Added the pinned configuration and an offline load-and-tokenize check ahead of weight staging. Recovered and verified 8 artifacts before confirmed shutdown. |
| A14B GPU attempt 2 | Real VAE and UMT5 conditioning completed for all 10 staged clips. Stock sampling completed 15 of 40 steps and failed at the expert transition. | Traced device placement in the sampler, changed stock expert residency, and exercised the correction in local fixtures. Recovered and verified 11 files before confirmed shutdown. |
| Paused GPU preflight | A synthetic CUDA Conv3d probe passed under the intended mixed-precision conditions. The session stopped during weight staging. | Recovered setup evidence and confirmed shutdown. Full expert loading remained pending for this probe. |
| Local recovery and reliability verification | The latest checkpoint recorded 36 passing local tests plus a bounded transfer and decode rehearsal. | Verified that corrupt or mismatched recovery evidence leaves training blocked. Full-model CUDA inference across the corrected switch is the next gate. |

The Mira A14B GPU attempts produced zero optimizer updates, zero adapter checkpoints and zero completed stock MP4s. The training and checkpoint-evaluation path has local fixture coverage. Its real GPU result is still open.

[GPU failure analysis](GPU-ENGINEERING.md) · [Training workflow](MODEL-TRAINING.md) · [Next milestones](ROADMAP.md)
