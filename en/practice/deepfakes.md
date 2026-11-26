# Deepfakes & Synthetic Video

A deepfake is media that AI has generated or changed. Video forensics cannot simply "spot a deepfake" with one trick: generators, editing software, and detection tools all change quickly. This article is for education and authorized analysis only — examine videos you own or have permission to study, and treat every observation as a signal, not proof.

## Three broad categories

| Category | What happens | Simple example |
|---|---|---|
| Face swap | One person's face is mapped onto another person's body | A public figure's face appears on someone else's clip |
| Lip sync / audio-driven puppetry | Mouth and face movements follow new audio | A speaker appears to say words they never said |
| Fully generated (synthetic) video | A model creates the frames, often from a text prompt | A short scene that was never filmed |

These categories overlap: a clip can combine a face swap with generated audio. Models and products evolve very quickly, including text-to-video systems — verify current details in the tool's official documentation/papers before naming any specific generator or detector as the source or the solution.

## Possible visual cues — each one is only a signal

- **Lighting and shadows:** direction or intensity that does not match the scene; reflections that miss the subject.
- **Edges:** warping, soft blending, or flicker where the face meets hair, jaw, or background.
- **Eyes and blinking:** an unnatural blink rate, glassy eyes, or eye movement that does not track the scene.
- **Mouth and teeth:** teeth or tongue shapes that shift between frames, or lip shapes that lag behind speech.
- **Temporal flicker:** texture and details that shimmer or change when the person is still.
- **Skin texture:** smooth or mismatched patches compared with nearby skin.
- **Background deformation:** walls or objects bending around the moving subject.

None of these proves manipulation. A shaky camera, low light, a tight codec, or a heavy platform filter can create similar effects in a genuine video.

## Audio cues

Listen as well as look:

- **Prosody mismatch:** rhythm, accent, or emotion that seems detached from the words or the person.
- **Lip-sync errors:** mouth shapes that arrive early, late, or do not match the sounds.
- **Room tone mismatch:** a sudden change in background hiss, echo, or crowd noise, or a voice that sounds "dry" in a reverberant room.

## What detectors can and cannot do

Automated deepfake detectors exist, and they can be a useful triage step. Their accuracy drops with new generators, re-encoding, compression, and deliberate adversarial changes. A detector's percentage score is not proof of authenticity, and a low score does not prove a video is real. If you use one, record its name, version, settings, and the hash of the input file, and verify current details in the tool's official documentation/papers because capabilities and claimed accuracy change frequently.

## A careful beginner workflow

1. Work on a **copy** and record a hash of the original.
2. Watch at normal speed, then extract frames and step through them slowly.
3. Note each cue separately with a timestamp — do not label the whole video yet.
4. Check audio and room tone at the same moments.
5. Try to find the earliest copy through source verification; context often settles the question.
6. Consider innocent explanations: editing, filters, re-encoding, or a noisy recording.
7. Write a conclusion with a confidence level and limitations, using wording such as "consistent with editing" or "inconclusive".

## Responsible reporting

Do not accuse a person based on heuristics alone. Say what you observed, how certain you are, and what you could not check. If real people appear in the video, protect their privacy and follow your organization's reporting policy.

## See also

- [Fake vs Real: What Can We Actually Check](../fundamentals/fake-vs-real-overview.md)
- [Frame Artifacts & Compression Clues](../techniques/frame-artifacts.md)
- [Audio & Video Consistency](../techniques/audio-video-consistency.md)
- [Source Verification & Reverse Search](../techniques/source-verification.md)
- [Reporting Findings Responsibly](reporting-findings.md)
