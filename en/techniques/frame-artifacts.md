# Frame Artifacts & Compression Clues

> **Scope:** this article is for education and authorized analysis only. Examine
> media you own or have permission to investigate. Compression patterns are
> **signals**, not proof, and re-encoding can erase or even create them.

Lossy video codecs save space by working in small blocks and predicting what
should stay the same between frames. Those shortcuts leave visible patterns.
Learning to recognize the patterns helps you ask better questions about a clip,
but it never settles the question of authenticity by itself.

## Why patterns appear

Codecs divide frames into blocks (often called macroblocks) and encode changes
from a previous or future frame rather than every pixel. A keyframe starts a new
group of pictures; predicted frames reuse earlier information. When a scene is
edited or a segment is re-encoded, the block structure and prediction pattern
can change. That is the clue — and also the trap, because ordinary platform
processing changes them too.

## Common clues to look for

| Clue | What it looks like |
|---|---|
| Blocking / tiling | Visible square grid, especially in flat or detailed areas. |
| Banding | Stepped color bands in skies, walls, or other smooth gradients. |
| Ringing / mosquito noise | Fuzzy speckles or halos near sharp edges and text. |
| Ghosting or doubled edges | Smeared outlines from frame blending or interpolation. |
| Sudden quality jump | One shot looks noticeably softer or sharper than its neighbors. |
| Duplicated / dropped frames | Motion stutters or holds longer than expected. |
| Irregular keyframe intervals | The rhythm of new keyframes changes at a cut. |
| Inconsistent sharpening or denoising | Texture or noise treatment changes between segments. |
| Temporal flicker | Brightness or detail pulses from frame to frame. |

## How to look properly

Do not judge a single still image. Compare **neighboring frames** and watch
motion: step through a short sequence slowly, then loop it. Ask whether a clue
appears only at a cut, follows a moving object, or is spread across the whole
clip. A difference that crosses every frame may simply be the platform's
compression; a difference limited to one region or segment is a more useful
lead.

Keep a simple record: timecodes, the frames you examined, playback speed, and
what you saw. If you use a tool to list frames or keyframes, **verify current
details in the tool's official documentation** — commands and reported fields
change between versions, and no viewer is universally accurate.

## Limits and next steps

- Editing may leave different compression quality between segments, but
  re-encoding can erase that difference completely.
- Re-encoding can also *create* blocking, banding, or flicker that looks like
  evidence of editing.
- Different cameras and apps apply very different sharpening and noise
  reduction by default.
- Compare against a known control clip when possible, and treat any finding as
  one part of a layered check described in [Fake vs Real: What Can We Actually Check](../fundamentals/fake-vs-real-overview.md).

Bright ELA highlights are another way to spot localized differences; see [Error Level Analysis (ELA)](error-level-analysis.md). For synthetic faces and
generated motion, compression clues alone are weak — read [Deepfakes & Synthetic Video](../practice/deepfakes.md).

## See also

- [Video Files, Containers & Codecs](../fundamentals/video-file-basics.md)
- [Error Level Analysis (ELA)](error-level-analysis.md)
- [Fake vs Real: What Can We Actually Check](../fundamentals/fake-vs-real-overview.md)
- [Deepfakes & Synthetic Video](../practice/deepfakes.md)
