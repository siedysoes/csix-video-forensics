# Reporting Findings Responsibly

The value of forensic work depends on how carefully you report it. A good report lets another person repeat your steps, understand your uncertainty, and decide what your observations do and do not support. This article is for education and authorized analysis only.

## A clear report structure

Use these sections as a checklist:

1. **Question** — what exactly were you asked to check?
2. **Scope and authority** — which files may you examine, and what is out of scope?
3. **Evidence inventory** — file names, sizes, and hashes of every item received.
4. **Tooling** — tool names, versions, settings, and the exact commands used.
5. **Steps performed** — in order, with dates and times where relevant.
6. **Observations by technique** — metadata, frames and compression, audio, source checks, detector outputs if any.
7. **Alternative explanations** — re-encoding, platform filters, poor lighting, honest mistakes.
8. **Conclusion with confidence** — high, medium, low, or undetermined.
9. **Limitations** — what you could not check or verify.
10. **Next actions** — who should do what, and what extra evidence would help.

## Confidence instead of certainty

Avoid "100% fake" or "100% real". Video forensics rarely supports that level of certainty.

| Level | Meaning |
|---|---|
| High | Several independent signals agree, and the source context supports the finding |
| Medium | Signals point one way, but important context is missing |
| Low | A few cues only; benign explanations remain plausible |
| Undetermined | Evidence is insufficient or contradictory |

Prefer careful wording: "consistent with editing", "shows signs of re-encoding", or "inconclusive". A detector score is one observation, not a verdict; record the tool version and verify current details in the tool's official documentation/papers because detector behavior changes.

## Show your working

Attach representative frames or short clips and state exactly where they came from: the source file name and hash, the timestamp, and the extraction command or settings. Label images as *derived from* the evidence, not as original evidence. Keep the original untouched.

## Privacy and fairness

- Crop or blur bystanders before sharing images; do not publish personal data unnecessarily.
- Remove or mask names, addresses, and account details that are not needed for the finding.
- Do not accuse a person based on heuristics alone. Heuristics can be wrong, and the consequences are serious.
- Separate what you observed from what you inferred, and say who else might interpret it differently.

## Example wording

> "Frame extraction at 00:12 shows blended edges around the subject's hair; this is consistent with editing but could also result from heavy compression. Metadata indicates re-encoding. Confidence: low. Alternative explanation: the file was exported by a social platform. Next action: request the original upload."

## See also

- [Preserving Evidence: Hashing & Chain of Custody](../fundamentals/evidence-preservation.md)
- [Fake vs Real: What Can We Actually Check](../fundamentals/fake-vs-real-overview.md)
- [A Beginner Forensic Toolkit](forensic-toolkit.md)
- [Careers, Ethics & Legal Limits](careers-ethics.md)
- [Deepfakes & Synthetic Video](deepfakes.md)
