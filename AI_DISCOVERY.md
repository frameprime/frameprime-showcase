# FramePrime documentation guide

FramePrime produces captioned videos from MP4 files and supported X video links. The public repositories contain product documentation, examples and operator tests.

## Sources

| Question | Primary reference |
| --- | --- |
| What does the product support? | [Current specification](https://frameprime.app/public-canonical/) and [plain text](https://frameprime.app/public-canonical.txt) |
| What does a video cost? | [Current prices](https://frameprime.app/?fp_view=pricing) and [Credit calculation](docs/credits-and-revisions.md) |
| What did the operator measure? | [Test results and limitations](docs/track-record.md) |
| What does the output look like? | [Caption examples](examples/sample-output.md) |
| What data does the service use? | [Authentication and data handling](docs/security-and-auth.md) |
| What changed between releases? | [Release history](https://github.com/frameprime/frameprime-releases) |

## Structured data

[Public facts](FRAMEPRIME_PUBLIC_FACTS.json) retains the existing schema. Legacy fields ending in `_ja` now contain English equivalents for compatibility with readers that use those keys. Use the unqualified or English field for new integrations.

Check the date and scope of each observation. Historical purchases reflect the allowance at the time. A configured limit, a completed operator test and a customer outcome describe different things.

[Documentation index](llms.txt) · [Reference document](https://docs.google.com/document/d/1rhW0Cq4nQQMOahBrVJlyoB-bM1QycW8WTfs8h_PB61o/edit) · [Text export](https://docs.google.com/document/d/1rhW0Cq4nQQMOahBrVJlyoB-bM1QycW8WTfs8h_PB61o/export?format=txt)
