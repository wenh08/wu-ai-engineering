# Model training

The current experiment targets Mira character continuity in image-to-video. Wan 2.2 I2V A14B conditions generation on an opening image and a text brief. Its high-noise and low-noise experts specialize in different portions of denoising. Musubi Tuner provides data caching, training and matched inference entry points. LoRA learns low-rank updates to selected layers of a frozen base model so adapter checkpoints can be compared against stock inference. [Wan I2V A14B model card](https://huggingface.co/Wan-AI/Wan2.2-I2V-A14B) · [Musubi Wan workflow](https://github.com/kohya-ss/musubi-tuner/blob/main/docs/wan.md)

## Preparing the video dataset

1. Review source windows for rights, character coverage, framing, motion and cuts. Inspect near-duplicates and related source windows when assigning splits to reduce leakage.
2. Freeze the approved split of 8 training, 2 validation, and 3 final-test clips. Keep the final-test clips local. Use the training split for optimization and validation for checkpoint selection.
3. Decode each staged clip and verify its hash, frame size, frame count and frame rate. Check the conditioning still against the decoded opening frame. The screening clips use 512 × 288, 33 frames and 16 fps.
4. Build video latents with the VAE and caption embeddings with UMT5. Check cache inventory, finiteness and expected tensor shapes before attempting stock inference.

The second live attempt completed real VAE caching and UMT5 encoding for the ten staged clips. Clip preparation and cache generation are verified stages.

## Training and evaluation design

- Recover and decode matched stock renders on the Mac before releasing the optimizer gate.
- Run bounded LoRA updates and save periodic checkpoints. Use held-out validation loss and per-expert telemetry to identify unstable runs or promising checkpoints.
- Compare stock and checkpoint videos using the same opening frames, captions, seed and sampling settings. Review identity, costume, animation style, motion and temporal consistency alongside numerical signals.
- Consider one bounded correction only when the validation evidence supports it. Once a candidate is selected, use the untouched final-test clips to assess generalization.

A tiny CPU fixture exercised a LoRA forward, backward and optimizer update. The Mira Wan A14B run has yet to execute real optimizer updates or produce an adapter checkpoint. [Experiment log](EXPERIMENT-LOG.md)
