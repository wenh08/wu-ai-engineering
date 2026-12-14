# GPU engineering

The live A14B experiments used a single 96 GB NVIDIA RTX PRO 6000 Blackwell-class GPU and Linux with PyTorch 2.9.1 and CUDA 12.8. Runtime checks covered BF16 autocast, FP16 gradient scaling and a small 8-bit AdamW update. The corrected configuration passed real-weight CUDA admission and completed one stock video. [Experiment log](EXPERIMENT-LOG.md#first-verified-wan-22-stock-render)

## Precision and the expert switch

The checkpoint tensors are stored on disk in FP16. The pinned inference loader casts denoiser weights to FP8 for runtime storage. Denoiser execution uses CUDA FP16 autocast. Input, weight, bias and output dtype therefore need to be observed separately from device placement. A synthetic CUDA Conv3d test exercised FP8 bias storage and FP16 autocast on the selected host class. [PyTorch automatic mixed precision](https://docs.pytorch.org/docs/stable/amp.html)

The interrupted stock render completed 15 high-noise steps. On the first low-noise update, Conv3d reported an FP16 input and FP8 bias mismatch. Source tracing showed that the low-noise expert had been offloaded to CPU and was never moved back to CUDA in the active sampler branch. The local correction keeps both experts on the same CUDA device during stock sampling. A regression with device-placement fixtures reproduced the old branch and exercised the corrected path. The December 14 run verified the handoff at timestep 892 with both full experts on CUDA, then completed the first stock render.

## VRAM planning

| Item | Planning estimate |
| --- | ---: |
| One denoiser expert in FP8 | About 13.3 GiB of parameter storage |
| Both experts resident in FP8 | About 26.6 GiB of parameter storage |
| Second expert load and cast | Up to about 53.2 GiB for the resident FP8 expert, incoming FP16 tensors and their FP8 copy |
| Full-admission allocator peak | 55,372 MiB reserved in PyTorch, including between-snapshot loading transients |

The estimates derive from the published tensor shapes and element counts. Activation tensors, attention workspaces, allocator reserves, and CUDA context add to memory use. Loading and casting can peak earlier than the sampler. The admission plan measures peak allocated and reserved memory alongside device free memory around those stages. The 96 GB class is the test configuration for this run. [PyTorch CUDA memory management](https://docs.pytorch.org/docs/stable/notes/cuda.html#memory-management)

The cold-start plan treats model downloads, host RAM, disk, and recovery time as separate constraints. Validate the small offline tokenizer and runtime first, then stage only the required weight files. Preserve time and transfer capacity for downloading results and checking that the provider released the worker. [Recovery and spending safeguards](RELIABILITY.md)
