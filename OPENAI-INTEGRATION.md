# OpenAI integration

Wu Studio uses OpenAI in the native Swift application for two related tasks. Image editing helps generate candidates from a selected visual reference. Structured assessment helps reviewers identify differences between a candidate and its reference and gives the app a way to handle a small set of bounded experiment requests.

## Verified capabilities

| Capability | Evidence | Scope |
| --- | --- | --- |
| Reference-guided image editing | A live synthetic edit returned an image that the native client decoded. A separate approved Mira portrait edit produced a reviewable still. | Limited image tests. Character consistency across views and motion remains unverified. |
| Structured visual assessment | A synthetic image pair exercised the comparison path. The assessment identified the intended color change and described the stable parts of the composition. | One controlled example. Agreement with human reviewers across varied shots remains to be measured. |
| Function calling | A live reasoning call exercised a local mock recovery action. Later cloud attempts recorded bounded stage calls through the native controller. | Individual calls were exercised. A complete adaptive A14B training session remains pending. |

The Mira still retained some face, palette and lighting cues from the reference. Its braid layout and garment pattern changed. These differences are useful when writing a review rubric for identity, costume continuity and style.

## Model and application responsibilities

The Mac limits stage requests to actions authorized for the session and validates tool results before using them. OpenAI supplies image edits, visual observations, and structured tool proposals. The native application manages approval, run state and spending limits. Musubi and PyTorch execute the GPU work. [OpenAI image generation guide](https://developers.openai.com/api/docs/guides/image-generation) · [OpenAI function calling guide](https://developers.openai.com/api/docs/guides/function-calling)

## Planned expansion

Build an evaluation set around likeness, hairstyle, wardrobe, framing, and animation aesthetic. Compare model judgments with human ratings and track disagreements by criterion. Use that evidence to determine whether a bounded correction improves the result on the same validation inputs. Keep held-out clips for the final check. [OpenAI evaluation best practices](https://developers.openai.com/api/docs/guides/evaluation-best-practices)
