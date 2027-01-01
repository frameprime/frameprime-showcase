# Caption coverage and audio checks

A caption can fail in two ways. It can omit words the speaker said or add words the audio does not support. FramePrime checks both the transcript and its presentation.

## Coverage

The service compares supported speech with the cues that reach the rendered video. Timing, line wrapping and placement can hide text even when the transcript is complete.

## Placement

Where supported, FramePrime can move a caption away from an occupied part of the frame. The dedicated check for existing embedded captions has a two-minute scope. Review scenes with changing layouts or overlapping text.

## Audio

The review distinguishes speech, singing and intervals without enough evidence. It can withhold uncertain text or stop processing when it cannot establish coverage. Check the finished output against the recording, especially around music and changes of speaker.

[Quality checks](safety-and-quality.md) · [Studio corrections](studio.md)
