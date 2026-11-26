# Error Level Analysis (ELA)

> **Scope:** this article is for education and authorized analysis only. Use
> files you own or are permitted to examine. ELA produces a **signal**, not
> proof, and the result depends heavily on the video's re-encoding history.

Error Level Analysis asks a simple question: *if we compress this image again at
a known quality, which parts change the most?* Areas that resist re-compression
differently from their surroundings can be a clue that they were inserted or
edited. ELA is a heuristic, not a lie detector.

## The basic idea

ELA began as a **JPEG image** technique. For video, a common beginner approach
is to extract still frames and apply the image method to them. You compare an
original frame with a deliberately re-encoded copy at a fixed quality level.
The comparison highlights regions with higher error levels — places that look
like they were compressed differently from the rest of the frame.

The key assumption is that the whole frame started with roughly uniform
compression. Real videos often violate that assumption, which is why a single
bright ELA area means very little on its own.

## A basic workflow

1. Work from a preserved copy; log the original hash first.
2. Extract frames at a chosen rate (for example, one per second or around a
   suspicious moment).
3. Produce re-encoded copies at a **fixed quality** setting.
4. Compare each original with its copy and view the per-pixel differences,
   usually amplified so patterns are visible.
5. Look for **localized** regions that stand out from the surrounding area,
   and check whether they persist across neighboring frames.

Commands, filters, and quality scales differ between tools and versions.
**Verify current details in the tool's official documentation** — for example,
in the ffmpeg or ImageMagick documentation — before running any specific
command. No tool is universally accurate.

## What can change the result

| Factor | Why it matters |
|---|---|
| Baseline compression | An already heavily compressed frame reacts differently from a lightly compressed one. |
| Keyframe spacing | Keyframes and predicted frames carry errors differently, so nearby frames can look inconsistent. |
| Platform re-encoding | Social platforms re-encode uploads, often more than once, reshaping the whole signal. |
| Resolution scaling | Resizing changes pixel patterns and can create false differences. |
| Random noise / grain | Sensor noise or added grain raises difference levels everywhere. |

## Calibrate, then stay humble

Run the same process on a **known control**: an untouched clip from a
comparable source, processed with identical settings. Compare the unknown only
against that control. If the control shows similar patterns, your result is not
useful.

A localized highlight is a **lead** to investigate with [Frame Artifacts & Compression Clues](frame-artifacts.md) and source evidence. It is not proof of
editing, and a clean ELA result does not prove a video is real. Write down the
quality setting, frame rate, tool versions, and every step so your check can be
repeated. For guidance on wording conclusions, see [Reporting Findings Responsibly](../practice/reporting-findings.md).

## See also

- [Fake vs Real: What Can We Actually Check](../fundamentals/fake-vs-real-overview.md)
- [Frame Artifacts & Compression Clues](frame-artifacts.md)
- [A Beginner Forensic Toolkit](../practice/forensic-toolkit.md)
- [Reporting Findings Responsibly](../practice/reporting-findings.md)
