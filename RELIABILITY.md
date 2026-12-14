# Reliability and recovery

Wu Studio makes training conditional on evidence from the preceding stage. Compatibility checks, stock artifact recovery, and cloud shutdown each have their own evidence requirements.

## Compatibility coverage

| Verification layer | Evidence |
| --- | --- |
| Static and CPU | Pinned Musubi argument parsing, offline tokenizer loading and caption tokenization, checkpoint header and tensor-shape checks, tiny-model LoRA update, cache inventory, and video decode |
| Simulated workflow | Dataset, stock and checkpoint sequencing, bounded correction, recovery packaging, and rejection of invalid or timed-out receipts |
| Live GPU component checks | Runtime smoke checks and a synthetic CUDA Conv3d test. Historical real-model execution completed VAE and UMT5 conditioning and entered stock denoising. |
| Verified full-model inference | Both experts remained on CUDA through the handoff. One full stock clip completed, decoded and passed local recovery checks. |
| Pending full-workflow checks | The second matched stock video and real optimizer and checkpoint evaluation |

The shutdown and recovery checkpoint passed 77 local tests. The simulated provider tests covered independent cleanup authority, SSH reattachment, and interrupted transfers. The live stock run separately verified one complete generation. [Experiment log](EXPERIMENT-LOG.md#first-verified-wan-22-stock-render)

## Recovery before training

The Mac retrieves stock videos within transfer limits, verifies their hashes and decodes all frames before issuing a recovery acknowledgment. The optimizer remains blocked if the acknowledgment is missing, stale, or invalid. Recovery also preserves useful diagnostics from interrupted runs. A classified transient preparation launch error can receive a bounded retry when the cache inventory is intact. Baseline, CUDA, data-integrity and unknown failures hold the affected stage and preserve recoverable work for review.

## Spending safeguards

Each GPU session has an approved scope, budget and deadline, with independent Mac-side cleanup tied to the authorized resource. Budgeting counts compute, storage, model ingress and artifact egress. A separate deadline protects cleanup if the run or app is interrupted. The independent watchdog accepts verified completion, explicit operator authorization, or a hard spending or deadline limit. A failed archive, lost connection or advisory stop leaves the lease under independent limits. The worker thermal watchdog stopped compute during the second stock render. The provider later verified removal after explicit authorization.

[Architecture](ARCHITECTURE.md) · [Historical outcomes](EXPERIMENT-LOG.md)
