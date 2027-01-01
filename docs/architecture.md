# Architecture

FramePrime processes source media, checks the rendered file and delivers the result to the owner's Library. The owner decides whether to revise the video or publish it.

| Component | Responsibility |
| --- | --- |
| Application | Accept inputs, display estimates and restore progress when a user returns. |
| [Processing](engineering-and-intelligence.md) | Align speech, prepare timed captions and render the output. |
| [Quality checks](safety-and-quality.md) | Inspect the file, caption coverage and timing before delivery. |
| [Library and Studio](studio.md) | Provide playback, downloads and revisions of eligible work. |
| [Growth](growth.md) | Compare confirmed publications with available results for the same destination. |

## Data boundaries

The service associates drafts, edits and finished work with their owner. A generated draft remains separate from the published post. Missing observations remain unknown. Optional reviews cannot authorize edits or change the delivery decision.

[Interface design](dual-surface-single-core.md) describes the proposed agent interface. The public application works independently of an agent host. Private infrastructure, credentials, routing rules and internal evaluation data remain outside these repositories.
