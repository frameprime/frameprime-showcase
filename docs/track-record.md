# Verification record

FramePrime operators ran these checks on specific sources. The results describe individual runs, not typical delivery times, independent reviews or service guarantees. Dates use Japan Standard Time. Credit counts reflect the rules in effect on each date.

[Current limits](overview.md) · [Current prices](credits-and-revisions.md) · [Release history](https://github.com/frameprime/frameprime-releases) · [Structured results](../FRAMEPRIME_PUBLIC_FACTS.json)

## Library playback

On January 1, 2027, the operator measured the interval from pressing Play to the first visible frame of an existing 4:29:59 video at 1080p.

| Chrome environment | Time to first frame |
| --- | ---: |
| Desktop | 2.435 s |
| Responsive mode, 375 px | 2.759 s |
| Responsive mode, 390 px | 3.054 s |

At 390 px, the operator also paused an existing video and sought to 10:00 after its playback URL expired naturally. The player obtained a fresh URL. These checks used browser emulation for narrow widths. They did not measure physical phones or generation time.

## Video delivery

On December 29, 2026, three runs processed the same 59:59 English recording from speech recognition through delivery. All outputs ran for 59:59 at 1920 × 1080 and 30 fps. The original resolution was 320 × 240.

| Mode | Captions | Submission to delivery |
| --- | --- | ---: |
| Original Voice | English | 30 min 59 s |
| Translated Captions | Korean | 31 min 26 s |
| Dual Captions | English and Korean | 44 min 51 s |

A separate bilingual run reused the recognition results and took 23 min 55 s. A second source of 29:59 produced three 1080p deliveries with original-language, English and English–Japanese captions.

### Input near the duration limit

On December 6–7, 2026, all three modes delivered the same 3.899 GB, 269 min 30 s test file at 55 Credits per run. The operator repeated recorded speech to construct the input. This check did not cover a unique conversation of that length or the exact input and output limits.

### Earlier production runs

On November 29, 2026, the operator recorded the following times from submission to delivery, including queue time, rounded to minutes. All translations used Japanese. Times in the first column use hours, minutes and seconds.

| Duration | Source | Translated Captions | Dual Captions | Language pair | Credits per run |
| --- | --- | ---: | ---: | --- | ---: |
| 0:07:32 | 1080p | 8 min | 6 min | Korean and Japanese | 2 |
| 0:08:57 | 1080p | 7 min | 7 min | Korean and Japanese | 4 |
| 0:33:24 | 720p | 18 min | 12 min | Korean and Japanese | 16 |
| 0:59:51 | 720p | 22 min | 23 min | English and Japanese | 28 |
| 2:09:06 | 642 × 360 | 26 min | 41 min | Korean and Japanese | 64 |

On November 26, the 33:24 source took 13 min 44 s with Original Voice and 19 min 19 s with Japanese translation. The bilingual attempt failed and consumed 0 Credits. Later successful runs appear above. A separate Original Voice comparison measured 18 min and 13 min 52 s with different cue counts.

On November 28, a 59:51 video with 883 cues took 22 min 7 s for Japanese translation and 23 min 10 s for English–Japanese captions, including the queue. Processing alone took 19 min 13 s and 23 min 2 s respectively. Each run used 28 Credits at the time.

### Short sources and Preview

| Date | Test | Result |
| --- | --- | --- |
| 2026-11-24 | Supported X URL, 52 seconds | Delivered for 1 Credit. |
| 2026-11-25 | Portrait video, about 70 seconds | 1 min 56 s without an image call to action and 4 min 48 s with one. |
| 2026-11-29 | [Public avatar examples](../examples/sample-output.md) | Three translated or bilingual outputs, each 1 Credit. |
| 2026-11-29 | [Original Voice, about 90 seconds](https://frameprime.app/features/guide/#original-voice-90s-performance-20261129) | 12 min 9 s and 2 min 33 s. Automatic cut decisions differed. |
| 2026-12-01 to 02 | English narration, 60 seconds, 640 × 360 | Original Voice took 106.52 s, Japanese translation 30.60 s and Korean–Japanese captions 27.59 s. Each cost 1 Credit. |
| 2026-12-14 | Operator test of decoration settings | An 18.333 s source produced a 20.334 s output. Initial delivery cost 1 Credit and revision cost 0. These controls are outside the public interface. |
| 2026-12-15 | English Translated Captions | The earlier failed attempt cost 0 Credits. The completed MP4 played and downloaded for 1 Credit. Post copy still required review. |
| 2026-12-15 | Free translation Preview | An 18.333 s MP4 with English captions and an 11.072 s X video with Japanese captions both played at 0 Credits. |

## Revisions

On November 28, 2026, the operator revised a 59:51 English–Japanese video with 883 cues. The full render took 15 min 46.9 s. Two smaller corrections took 3 min 46 s and 1 min 49.9 s. The changes affected different parts of the recording. Each revision cost 0 additional Credits.

Earlier checks covered a desktop correction on November 23, an image call to action carried through a revision on November 25 and translated and bilingual revisions on November 26. On November 29 a short text and timing revision took about 1 min 51 s. See [Studio](studio.md) for the current replacement policy.

<a id="caption-tests"></a>

## Subtitle file compatibility

On December 27, 2026, the operator checked exported files against the source cues.

| Application | Scope | Result |
| --- | --- | --- |
| Shotcut 26.11.15 on Windows, 30 fps | English–Japanese SRT imported at playhead zero | All 125 texts and start and end times matched. After editing one Japanese cue and saving a copy, the other 124 remained unchanged. |
| Chrome 159, HTML5 player | Combined, English and Japanese WebVTT tracks | All 125 cues in each track matched. Captions could be hidden and restored at the beginning, middle and end. |

The operator also inspected the Shotcut preview at three points. Other editors, including Premiere Pro, were outside this check.

## Post preparation

On January 1, 2027, the operator reviewed separation of draft, edit, publication and outcome records for X. On January 2, isolated tests and a review of deployed settings and source confirmed three independent character sheet configurations. No new paid generation ran for this change. The checks did not demonstrate long-form copy quality, a complete publication and feedback cycle or an improvement in reach. See [Growth](growth.md).

## Reliability and recovery

- **November 25, 2026.** On a previously failing 24 fps source, the visual comparison error fell by about 86%. All 24 sampled frames passed inspection. Separate isolated tests covered 24 fps, 60 fps, variable frame rates and recovery from a deliberately stalled render.
- **November 30 and December 15, 2026.** Account closure tests confirmed removal of selected test accounts and sessions, preservation of unrelated accounts and expiry of 10 unused Credits in the December test. Required ledger records remained.
- **December 18, 2026.** Production deletion records matched separate recovery hashes. In isolation, a restore excluded deleted projects and closed accounts while retaining other projects and shared media. The operator removed text from selected expired caption records while retaining necessary consent records. See [recovery conditions](faq.md#recovery-records).

<a id="api-data-review"></a>

## Security and API review

The October 12, 2026 pre-launch review closed with no critical or high findings in scope. On December 19, the operator compared commercial terms and data processing addenda for OpenAI and Anthropic with production API settings. The review did not verify individual provider deletion times. See [data handling](faq.md#api-data-handling).

## Billing history

Two November 21 deliveries settled for 2 Credits in total. On November 22, 2026, a JPY 3,000 purchase granted 30 Credits under the old catalog. Each party to a qualifying referral received 4 Credits. A first production run used 1 referral Credit on November 23. Five other short runs used one registration Credit each on November 23–24.

These records do not establish a purchase-to-delivery test for every current plan. The operator has no representative distribution of processing times, aggregate success rate or independently verified customer outcome to report here.
