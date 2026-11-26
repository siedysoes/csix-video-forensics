# A Beginner Forensic Toolkit

You do not need expensive software to start learning video forensics. A handful of free, local tools can reveal format details, metadata, individual frames, audio, and hashes. This article is for education and authorized analysis only. Tool names, commands, and output formats change: verify current details in each tool's official documentation before relying on an example.

## Rules before you begin

- **Work on copies.** Never analyze the only copy of a file.
- **Keep a notes file per case.** Record the case ID, date, file name, hash, every command, and what you saw.
- **Record versions.** Write down the tool name and version used for each step.
- **Stay local when practical.** Local tools avoid uploading private media to third-party services.

## Core tools at a glance

| Tool | What it helps with | Example command |
|---|---|---|
| ffprobe | Streams, codecs, duration, format | `ffprobe -v error -show_format -show_streams video.mp4` |
| ffmpeg | Extract frames, copy audio, cut clips | see below |
| exiftool | Metadata and tags | `exiftool video.mp4` |
| MediaInfo | Quick human-readable summary | open the file in the app |
| Get-FileHash / sha256sum | SHA-256 hashes | `Get-FileHash video.mp4 -Algorithm SHA256` (PowerShell), `sha256sum video.mp4` (Linux/macOS) |
| VLC or similar player | Playback, frame-by-frame viewing, track info | open your copy |
| Hex viewer | Inspect raw container atoms/boxes manually | open your copy |

### Useful ffmpeg starting points

- One frame per second: `ffmpeg -i in.mp4 -vf fps=1 frames/%04d.png`
- Copy the audio track without re-encoding: `ffmpeg -i in.mp4 -vn -acodec copy audio.aac`
- Clip without re-encoding: `ffmpeg -ss 10 -i in.mp4 -c copy clip.mp4`

These flags and their behavior can differ between builds; verify current details in ffmpeg's official documentation before using them on a case.

## A simple first session

1. Copy the video into a case folder and hash both copies.
2. Run ffprobe and MediaInfo; note codecs, resolution, frame rate, duration, and creation time.
3. Run exiftool; note encoder tags and any odd or missing fields.
4. Extract frames and look for edges, lighting, and flicker.
5. Extract audio and listen for room-tone changes; compare with lip movement.
6. If needed, make a short clip without re-encoding to study one moment repeatedly.
7. Write down what you observed, separating facts from guesses.

## What the tools cannot tell you

Metadata can be stripped or forged. A container's creation time is not proof of when a scene was filmed. Compression can hide or imitate artifacts. Extracting frames does not reveal who edited a file or why. Treat outputs as clues to combine with source verification, not as verdicts.

## Keep it tidy

Name exported frames with timestamps, store hashes next to the originals, and never overwrite an earlier note — add a dated entry instead. Good notes make your work repeatable and reviewable.

## See also

- [Video Files, Containers & Codecs](../fundamentals/video-file-basics.md)
- [Metadata & File Header Analysis](../techniques/metadata-analysis.md)
- [Preserving Evidence: Hashing & Chain of Custody](../fundamentals/evidence-preservation.md)
- [Reporting Findings Responsibly](reporting-findings.md)
- [Deepfakes & Synthetic Video](deepfakes.md)
