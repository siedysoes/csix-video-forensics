# Audio & Video Consistency

> **Scope:** this article is for education and authorized analysis only. Work
> with files you own or are allowed to investigate. Audio checks give you
> **signals**, not proof, and platform re-encoding can change both streams.

A video file usually carries separate audio and video streams. They are meant
to describe the same event, so mismatches between them can be useful leads.
They can also be completely ordinary — dubbing, voice-over, and cheap recording
gear all produce effects that resemble tampering.

## What to check

| Check | Signal to note |
|---|---|
| Lip sync | Mouth movements that consistently lead or lag the voice. |
| Room tone / noise floor | A sudden change in background hiss or hum at a cut. |
| Echo and reverb | A voice that changes from dry to spacious, or an echo that ignores the new scene. |
| Background events | A siren, applause, or nearby speech that should match the picture but does not. |
| Cut alignment | Audio and video edits that do not happen at the same moment. |
| Stream properties | Sample rate, bitrate, or codec changes, including unexpected silent tracks. |
| Waveform shape | Abrupt level jumps, flat gaps, or sudden discontinuities. |

## A beginner-friendly workflow

1. Preserve the original and work on a copy.
2. Inspect stream properties with a tool such as `ffprobe`; note codec, sample
   rate, channels, and bitrate for each stream.
3. Extract the audio and **listen with headphones** from start to finish. Take
   timecoded notes; your ears catch continuity problems that plots do not.
4. Inspect a waveform view for jumps, gaps, or edits near suspicious moments.
5. Re-watch short sections with eyes and ears together, focusing on cuts and
   background sound.

Tool commands, output fields, and viewer features change between versions.
**Verify current details in the tool's official documentation** before using a
specific command. No extraction tool or player is universally accurate.

## Normal reasons for a mismatch

- Voice-over and dubbing are deliberate and common.
- Different microphones or a wireless link can change noise and reverb.
- Poor gear can introduce clipping, hum, or dropouts.
- Auto gain, noise suppression, and compression alter levels over time.
- Social platforms may re-encode, resample, or normalize audio independently
  of the video.
- A clip assembled from multiple sources may legitimately contain mixed room
  tones.

## Staying measured

One mismatch is a question, not a conclusion. Look for several clues that point
the same way, then cross-check with [Source Verification & Reverse Search](source-verification.md) and the broader approach in [Fake vs Real: What Can We Actually Check](../fundamentals/fake-vs-real-overview.md). Log the tool
version and settings, and describe *what you observed* rather than declaring
that a video was edited. If you plan to share your findings, follow [Reporting Findings Responsibly](../practice/reporting-findings.md).

## See also

- [Video Files, Containers & Codecs](../fundamentals/video-file-basics.md)
- [Fake vs Real: What Can We Actually Check](../fundamentals/fake-vs-real-overview.md)
- [Source Verification & Reverse Search](source-verification.md)
- [Reporting Findings Responsibly](../practice/reporting-findings.md)
