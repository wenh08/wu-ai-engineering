# Roadmap

| Milestone | Evidence required |
| --- | --- |
| 1. Verify the expert transition | Complete. Both full experts stayed resident on CUDA across the noise boundary during live admission. |
| 2. Recover the matched stock baseline | One of two complete. Recover the second video with the same inference settings and thermal safeguards. |
| 3. Exercise bounded LoRA training | Record real optimizer steps, per-expert telemetry, validation loss and recoverable adapter checkpoints. |
| 4. Compare checkpoint quality | Render matched validation pairs and document human judgments on likeness, style, motion and temporal continuity. Run a bounded correction only when the validation evidence supports it. |
| 5. Test generalization | Assess the selected candidate on the held-out footage. Report limitations and repeatability before making a production-quality claim. |
| 6. Expand OpenAI-assisted evaluation | Measure agreement between model and human judgments on a broader review set. Track scoring consistency and the cost of each review. |

For each milestone, record the configuration at a publishable level, the scope of the test, the observed outcome and the remaining uncertainty in the [experiment log](EXPERIMENT-LOG.md).
