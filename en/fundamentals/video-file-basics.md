# Video Files, Containers & Codecs

A video file is not one thing. It is a **container** that holds several
**streams**: video, audio, subtitles, and metadata. Understanding that split is
the first step toward reading forensic clues, because a clue may live in the
container, in one stream, or in how a stream was encoded.

## Containers versus codecs

The container is the wrapper and filing system; the codec is the method used to
compress the pictures inside it. They are not the same. The same codec can live
in different containers, and one container can hold different codecs.

| Common containers | Typical extensions |
|-------------------|---------------------|
| MP4 | `.mp4`, `.m4v` |
| QuickTime | `.mov` |
| Matroska | `.mkv` |
| WebM | `.webm` |
| AVI | `.avi` |

| Common video codecs | Also known as |
|---------------------|---------------|
| H.264 | AVC |
| H.265 | HEVC |
| VP9 | — |
| AV1 | — |

An `.mp4` file, for example, might carry H.264 video or H.265 video. The
filename alone never tells you which. Tools such as `ffprobe` and `exiftool`
can report the actual streams; verify current details in the tool's official documentation,
since flags and output formats change.

## Frames, keyframes, and the GOP

Video is a sequence of still images called frames. To save space, encoders do
not store every frame in full:

- **Keyframes (I-frames)** are self-contained pictures.
- **Predicted frames (P- and B-frames)** store only differences from
  neighboring frames.
- A **GOP** (group of pictures) is the run of frames between keyframes.

The spacing of keyframes and the pattern of predicted frames reflect encoding
and editing choices. Re-encoding a clip usually rebuilds that pattern, so
changes in keyframe spacing can be a useful *signal* — but they are not proof
of tampering, because ordinary exports also change them.

## A peek inside an MP4

Conceptually, MP4 is built from boxes (also called atoms). You do not need the
full specification to know the common ones:

| Box | What it roughly holds |
|-----|-----------------------|
| `ftyp` | Format compatibility information |
| `moov` | A container for metadata boxes |
| `mvhd` | Creation/modification times, timescale, duration |
| `tkhd` | Per-track information |
| `stsd` | Sample description, including the codec |
| `udta` / `meta` | Optional user and tag metadata |

This is a concept map, not an exhaustive spec. Later you will read these boxes
as context, never as a verdict.

## Why this matters

Container, codec, and frame structure explain many artifacts you will meet
later. They also explain why formats shift when a video is uploaded to a
platform. No single box or compression pattern proves authenticity — combine
structural clues with other checks.

## See also

- [Metadata & File Header Analysis](../techniques/metadata-analysis.md)
- [Frame Artifacts & Compression Clues](../techniques/frame-artifacts.md)
- [What Is Digital Video Forensics](what-is-video-forensics.md)
- [A Beginner Forensic Toolkit](../practice/forensic-toolkit.md)
