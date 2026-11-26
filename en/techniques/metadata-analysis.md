# Metadata & File Header Analysis

> **Scope:** this article is for education and authorized analysis only. Examine
> files you own or have permission to investigate. Metadata gives you a
> **signal**, never proof, and its meaning depends strongly on how the file was
> exported, re-encoded, and uploaded.

Containers such as MP4 and MOV carry descriptive information about the media
inside them. Reading that information is usually the fastest first step in a
beginner's workflow: it can show which claims are plausible and which need a
closer look with other techniques.

## What metadata is (and is not)

A container stores metadata in structured fields. Some describe the file itself
(duration, streams, codecs); others describe a *claimed* origin, such as device,
software, title, or creation time. These fields are simply text written by
whatever program last saved the file. They can be cloned, left at defaults,
stripped, or deliberately forged.

**Absence of metadata is not evidence of tampering.** Many editors and social
platforms remove or replace tags during export or upload. A clean-looking tag
set may tell you more about the last tool that handled the file than about the
camera that recorded it.

## Useful MP4 boxes (atoms) to inspect

| Box / atom | What it usually holds | Beginner question |
|---|---|---|
| `ftyp` | Brand and compatibility information | Does the declared brand fit the claimed app or device? |
| `moov` → `mvhd` | Creation/modification timestamps, timescale, duration | Do the times fit the story and agree with other copies? |
| `moov` → `tkhd` | Per-track information for video, audio, subtitles | Do track durations and IDs line up? |
| `stsd` | Codec description for each track | Does the codec match what the claimed camera would produce? |
| `udta` / `meta`, XMP | Optional tags: encoder software, device, title, comments | Any unexpected software name or conflicting device? |

Not every file contains every field. If the box layout is unfamiliar, start with
[Video Files, Containers & Codecs](../fundamentals/video-file-basics.md).

## A simple workflow

1. Work on a **copy**. Record a hash of the original before opening anything.
2. Get a broad tag listing (for example, with `exiftool`).
3. Get format and stream details (for example, `ffprobe -show_format
   -show_streams`).
4. Cross-check with a second reader such as MediaInfo; different tools expose
   different fields.
5. For raw box structure, a hex editor can show atoms directly. This is
   advanced — interpret what you see cautiously.
6. Compare tags with the claimed camera, app, or origin **and** with independent
   evidence.

Tool commands, flags, and output fields change between versions. **Verify
current details in the tool's official documentation** before relying on any
specific command, and never assume one tool is universally accurate.

## Recording results responsibly

- A timestamp is a lead: it may be the device clock, an app default, or a value
  copied from another file.
- Uploads to social platforms usually rewrite metadata, so a downloaded copy
  often describes the platform's processing.
- Agreement between tags is reassuring but not proof; disagreement is a lead,
  not a verdict.
- Note your tool versions and settings so another person can repeat the check.
  If you plan to report anything, follow the limits in [Fake vs Real: What Can We Actually Check](../fundamentals/fake-vs-real-overview.md) and protect the
  original with [Preserving Evidence: Hashing & Chain of Custody](../fundamentals/evidence-preservation.md).

## See also

- [Video Files, Containers & Codecs](../fundamentals/video-file-basics.md)
- [Fake vs Real: What Can We Actually Check](../fundamentals/fake-vs-real-overview.md)
- [Preserving Evidence: Hashing & Chain of Custody](../fundamentals/evidence-preservation.md)
- [Error Level Analysis (ELA)](error-level-analysis.md)
