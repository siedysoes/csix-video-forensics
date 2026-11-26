# Preserving Evidence: Hashing & Chain of Custody

The first rule of video forensics is to protect the evidence before you learn
anything from it. Preservation means keeping the original exactly as received
and recording enough context that someone else can retrace your steps. It is
the foundation under every later check.

## Work on a copy, never the original

Make a working copy and do all inspection on that copy. Keep the original
read-only where possible. Even opening a file in some editors can change dates
or rewrite structure, so treat the original as untouchable. Store your notes
beside the copy so the context travels with it.

## What a hash does — and does not do

A cryptographic hash such as **SHA-256** turns the exact bytes of a file into a
short fixed-length value, for example `e3b0c442…`. Change a single byte and you
get a completely different hash. That makes a hash a fingerprint of the bytes:

- It lets you prove that your working copy still matches the original.
- It detects later changes to the file.

It does **not** prove authenticity. A fake file hashes as reliably as a real
one. A hash answers "are these bytes identical?" — not "is this video true?"
No single test, hashing included, proves authenticity.

## Common hash commands

| Platform | Command |
|----------|---------|
| PowerShell (Windows) | `Get-FileHash -Algorithm SHA256 file.mp4` |
| Linux / macOS | `sha256sum file.mp4` |
| Windows (certutil) | `certutil -hashfile file.mp4 SHA256` |

These commands are examples, not guarantees: syntax and default output vary by
version — you should verify current details in the tool's official documentation before
recording a command in a report.

## Chain of custody

A chain of custody is the written history of the evidence. Record:

- **Where** the file came from and **when** you received it.
- **Who** obtained it and **who** handled it.
- **Which tools and versions** you used.
- **Every action** taken, in order, with timestamps.

The goal is that another person could follow the record and reproduce your
work. Gaps in the chain weaken trust in the findings, even if the analysis was
careful.

## Keeping notes with the copy

Save a simple text file next to the working copy containing the original hash,
the source details, the tools used, and your observations. Update it as you go
rather than reconstructing it later. This habit, combined with cautious
wording, keeps reports honest.

Use these skills only on media you own or are authorized to analyze. Legal
proceedings require accredited labs and documented procedures; your notes are
a learning record, not evidence by themselves.

## See also

- [What Is Digital Video Forensics](what-is-video-forensics.md)
- [Metadata & File Header Analysis](../techniques/metadata-analysis.md)
- [A Beginner Forensic Toolkit](../practice/forensic-toolkit.md)
- [Reporting Findings Responsibly](../practice/reporting-findings.md)
