# csix-video-forensics

![csix-video-forensics banner](assets/banner.png)

**Free bilingual (EN/ID) digital video forensics learning base — how to check whether a video is fake or real using metadata, hashing, compression artifacts, audio consistency, and source verification.**

[![CI](https://github.com/siedysoes/csix-video-forensics/actions/workflows/ci.yml/badge.svg)](https://github.com/siedysoes/csix-video-forensics/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Pages](https://img.shields.io/badge/GitHub%20Pages-live-22d3ee)](https://siedysoes.github.io/csix-video-forensics/)
[![Digital forensics](https://img.shields.io/badge/Digital%20forensics-22d3ee)](https://en.wikipedia.org/wiki/Digital_forensics)

`csix-video-forensics` is a structured, beginner-friendly knowledge base for
examining digital video: what a video file actually contains, which traces
editing and re-encoding leave behind, how to verify where a clip first
appeared, and how synthetic media (deepfakes) changes the game. Short,
practical, cross-linked articles in English and Indonesian.

> ⚠️ **Important limits.** No single check proves that a video is authentic.
> Metadata can be stripped or forged, social platforms re-encode uploads,
> and deepfake detection tools change quickly and can be wrong. Treat every
> finding as a *signal*, combine several techniques, and verify with the
> original source or a qualified examiner. This site is for education and
> authorized analysis only — examine media you own or have permission to
> investigate. Check current tool commands and capabilities in the tool's
> official documentation.

> 🌐 **Read it on the web:** **https://siedysoes.github.io/csix-video-forensics/**

## What's inside

### Fundamentals (4 articles)

| Article | You'll learn |
|---------|--------------|
| [What Is Digital Video Forensics](en/fundamentals/what-is-video-forensics.md) | Scope, use cases, and what examiners actually do |
| [Video Files, Containers & Codecs](en/fundamentals/video-file-basics.md) | MP4/MOV/MKV/WebM, H.264/H.265/AV1, frames, keyframes, GOP |
| [Fake vs Real: What Can We Actually Check](en/fundamentals/fake-vs-real-overview.md) | Signals vs proof, common myths, a layered workflow |
| [Preserving Evidence: Hashing & Chain of Custody](en/fundamentals/evidence-preservation.md) | SHA-256, working on copies, documenting every step |

### Analysis Techniques (5 articles)

| Article | You'll learn |
|---------|--------------|
| [Metadata & File Header Analysis](en/techniques/metadata-analysis.md) | Container atoms, creation time, encoder tags, exiftool/ffprobe basics |
| [Error Level Analysis (ELA)](en/techniques/error-level-analysis.md) | Re-compression differences, what ELA can and cannot show |
| [Frame Artifacts & Compression Clues](en/techniques/frame-artifacts.md) | Blocking, banding, ghosting, keyframe patterns, editing footprints |
| [Audio & Video Consistency](en/techniques/audio-video-consistency.md) | Lip sync, room tone, discontinuities, waveform checks |
| [Source Verification & Reverse Search](en/techniques/source-verification.md) | Finding the earliest copy, reverse search, corroborating context |

### Real-World Practice (4 articles)

| Article | You'll learn |
|---------|--------------|
| [Deepfakes & Synthetic Video](en/practice/deepfakes.md) | Face swap, lip sync, generated video, and detection limits |
| [A Beginner Forensic Toolkit](en/practice/forensic-toolkit.md) | ffmpeg, ffprobe, exiftool, hashes, viewers — free and local |
| [Reporting Findings Responsibly](en/practice/reporting-findings.md) | Structured notes, confidence levels, avoiding overclaiming |
| [Careers, Ethics & Legal Limits](en/practice/careers-ethics.md) | Where examiners work, privacy, consent, and evidentiary standards |

Every article exists in **English** (`en/`) and **Indonesian** (`id/`).

## Read on the web

The site is a static single-page app (no server, no tracking) served by
GitHub Pages — it renders the Markdown files from this repo live:

- 🌐 **https://siedysoes.github.io/csix-video-forensics/**
- Language toggle **EN ↔ ID** in the top bar
- Search box filters topics as you type
- In-article links navigate without page reloads

## Repository layout

```
csix-video-forensics/
├── index.html        # web app shell
├── app.js            # router + search + language toggle
├── style.css         # dark theme
├── topics.json       # topic manifest (titles + paths, EN/ID)
├── assets/           # banner
├── en/               # English articles
│   ├── fundamentals/
│   ├── techniques/
│   └── practice/
├── id/               # Indonesian articles
│   ├── fundamentals/
│   ├── techniques/
│   └── practice/
└── .github/workflows # CI: link + manifest validation
```

## Contribute

1. Fork and add/edit Markdown under `en/` (and translate under `id/`).
2. Register new topics in `topics.json` (both languages).
3. Open a pull request — CI checks that all links and manifest entries resolve.

Article style: pure Markdown, no front matter, `# Title` first line,
one `## See also` section with relative links at the end.

## Languages

- English (this file)
- [Bahasa Indonesia](README.id.md)

## License

MIT — see [LICENSE](LICENSE). Content is free to learn from, share, and adapt
with attribution. Keep analysis ethical: only examine media you own or are
authorized to investigate, and never present a heuristic as proof.
