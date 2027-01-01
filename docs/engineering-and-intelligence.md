# Video processing

FramePrime checks the input, matches speech to the source timeline and builds captions for the selected language or language pair. The renderer combines the video, source audio and caption layout.

## Speech and timing

Recognition and translation serve different purposes. Recognition locates the words in the recording. Translation prepares text for the chosen language while preserving its relationship to the original speech. A dictionary can guide spelling. Review names, numbers and changes of speaker before publication.

Long recordings may require several processing segments. FramePrime checks coverage at segment boundaries and aligns captions with the output timeline. When a compatible result exists, the service can reuse speech recognition for another render.

## Rendering and delivery

Designated rendering paths use HyperFrames. Other paths can complete without it. Frame rate normalization and caption placement checks help preserve readability across sources. For a supported correction, Studio can render the changed sections and use the unaffected material again. Other changes require a full render.

The Library lists projects before loading the selected video. When a temporary playback URL expires, the player requests a new URL and attempts to restore the playback position. See [playback measurements](track-record.md#library-playback) for the tested conditions.

## Analysis

[Optional evaluation](video-analysis.md) runs independently of video delivery. [Growth](growth.md) uses confirmed edits and comparable results for the relevant posting destination. The service keeps source observations separate from generated explanations.

[Quality checks](safety-and-quality.md) · [Test results](track-record.md)
