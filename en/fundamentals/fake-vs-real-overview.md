# Fake vs Real: What Can We Actually Check

"Is this video fake?" is a tempting question, but forensics rarely gives a
simple yes or no. What we can really do is collect observations, weigh how
surprising each one is, and report findings with confidence levels. **No single
test proves authenticity, and every finding is a signal, not proof.**

## What "fake" can even mean

Before checking anything, be precise about the claim. A clip might be wholly
synthetic, edited to remove context, re-uploaded with a new date, taken from a
different event, or simply misunderstood. Each claim needs a different check.
An honest report says which claim was tested — not just "real" or "fake."

## Signals we can check

| Area | Example question |
|------|------------------|
| Container and metadata | Do creation times, encoder tags, and format make sense? |
| Frames and compression | Do keyframe patterns or artifacts suggest re-encoding? |
| Audio | Do lip movements, room tone, and waveforms line up? |
| Source and provenance | Where is the earliest copy, and what context accompanied it? |
| Synthetic-media clues | Do faces or motion show signs of generation? |

Each row is a starting point. A mismatch is interesting; it is not a
conviction.

## Why signals mislead

- **Metadata can be stripped or forged.** Its absence proves little, and its
  presence is easy to fake.
- **Platforms re-encode uploads.** Compression artifacts can appear from a
  normal upload, not from editing.
- **Artifacts occur naturally.** Lighting, cheap cameras, and long GOPs create
  patterns that resemble tampering.
- **Detectors can be wrong.** Deepfake detection tools change quickly and can
  misfire on ordinary footage; verify current details in the tool's official documentation
  before citing a score.

Because of this, one strong-looking clue should send you looking for another,
not straight to a conclusion.

## A layered workflow

1. **Preserve** the original and hash it before touching anything.
2. **Inspect** the container and metadata on a working copy.
3. **Check** frame-level and audio consistency.
4. **Verify** the source through reverse search and corroborating records.
5. **Document** findings with explicit confidence levels and limitations.

Later articles expand each step. Keep the order: preservation first, claims
last.

## Myths worth dropping

"There is no metadata, so it is fake." False — many platforms remove it.
"Error-level analysis proves editing." False — it hints at re-compression.
"A detector said 99%, so it is settled." False — tools change and can be wrong.

Practice only on media you own or are authorized to analyze, and remember that
legal evidentiary work belongs with accredited labs and documented procedures.

## See also

- [What Is Digital Video Forensics](what-is-video-forensics.md)
- [Preserving Evidence: Hashing & Chain of Custody](evidence-preservation.md)
- [Metadata & File Header Analysis](../techniques/metadata-analysis.md)
- [Deepfakes & Synthetic Video](../practice/deepfakes.md)
- [Reporting Findings Responsibly](../practice/reporting-findings.md)
