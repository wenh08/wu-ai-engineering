# Architecture

Wu Studio keeps creative review and experiment supervision in the native macOS app. A separate Linux worker handles model execution on NVIDIA GPUs. The app can use OpenAI for image editing and structured assessments, while the worker handles VAE encoding, text conditioning, stock inference and, once admitted, LoRA training.

```mermaid
flowchart LR
    Owner["Operator"]
    subgraph Mac["Native macOS workspace"]
        Review["Reference selection and clip review"]
        Plan["Experiment review and progress"]
        Verify["Local artifact verification"]
    end
    API["OpenAI API<br/>Image edits and structured assessment"]
    GPU["Linux CUDA worker<br/>Musubi Tuner and Wan"]
    Owner --> Review
    Review -->|"Approved inputs"| Plan
    Review -->|"Approved image request"| API
    Plan <-->|"Bounded tool proposals and results"| API
    Plan -->|"Reviewed media and authorized stages"| GPU
    GPU -->|"Run evidence and artifacts"| Verify
    Verify -->|"Verified results"| Plan
```

## Execution and evidence

- **Data preparation.** Review provenance, rights, framing, motion, and split membership on the Mac. Stage the approved training and validation media. Keep final-test footage with the reviewer.
- **Worker admission.** Check the pinned runtime, model and tokenizer assets, and GPU capabilities. Verify each staged clip has the expected conditioning caches before entering inference.
- **Stock baseline.** Require completed and locally verified stock videos before the optimizer can run. One stock clip has completed and passed local recovery checks. Training admission still requires both matched stock renders.
- **Checkpoint review.** The staged workflow records metrics and compares rendered checkpoints with the stock baseline. It supports a bounded correction when evidence justifies one. The end-to-end path has been simulated locally.

```mermaid
flowchart TD
    A["Approved dataset"] --> B["Runtime and conditioning checks"]
    B --> C["Matched stock inference"]
    C --> D["Local hash and video decode checks"]
    D -->|"Verified"| E["Bounded LoRA updates"]
    E --> F["Matched checkpoint renders"]
    F --> G["Operator evaluation"]
    B -->|"Gate fails"| R["Recover available evidence and stop"]
    C -->|"Inference fails"| R
    D -->|"Verification fails"| R
```

[Experiment results](EXPERIMENT-LOG.md) · [Recovery and safeguards](RELIABILITY.md)
