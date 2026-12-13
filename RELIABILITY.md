# Reliability and recovery

Wu Studio makes training conditional on evidence from the preceding stage. Compatibility checks, stock artifact recovery, and cloud shutdown each have their own evidence requirements.

## Compatibility coverage

| Verification layer | Evidence |
| --- | --- |
| Static and CPU | Pinned Musubi argument parsing, offline tokenizer loading and caption tokenization, checkpoint header and tensor-shape checks, tiny-model LoRA update, cache inventory, and video decode |
| Simulated workflow | Dataset, stock and checkpoint sequencing, bounded correction, recovery packaging, and rejection of invalid or timed-out receipts |
| Live GPU component checks | Runtime smoke checks and a synthetic CUDA Conv3d test. Historical real-model execution completed VAE and UMT5 conditioning and entered stock denoising. |
| Pending full-model checks | Real CUDA handoff with both experts resident, completed stock denoising and VAE decode, verified recovery of stock videos, and end-to-end optimizer and checkpoint evaluation |

The latest checkpoint records 36 passing local tests. Test scope matters. The simulated recovery path verifies how the app responds to faults, and the synthetic CUDA check verifies a kernel path on the target runtime. The remaining full-model checks establish compatibility for the complete workload.

## Recovery before training

The Mac retrieves stock videos within transfer limits, verifies their hashes and decodes all frames before issuing a recovery acknowledgment. The optimizer remains blocked if the acknowledgment is missing, stale, or invalid. Recovery also preserves useful diagnostics from interrupted runs. A classified transient preparation launch error can receive a bounded retry when the cache inventory is intact. Baseline, CUDA, data-integrity, and unknown failures trigger recovery and shutdown.

## Spending safeguards

Each GPU session has an approved scope, budget and deadline, with independent Mac-side cleanup tied to the authorized resource. Budgeting counts compute, storage, model ingress and artifact egress. A separate deadline protects cleanup if the run or app is interrupted. Historical cloud sessions confirmed shutdown after verified recovery. A local regression also verified that a failed archive requests guarded shutdown.

[Architecture](ARCHITECTURE.md) · [Historical outcomes](EXPERIMENT-LOG.md)
