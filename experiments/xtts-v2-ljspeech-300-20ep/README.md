# Experiment: XTTS-v2 Fine-Tuning (20 Epochs, LJSpeech-300 Subset)

- **Date:** 2026-12-31
- **Checkpoint Repo:** `kaineuralis/tts-ljspeech-ft-300`
- **Decision:** Do not promote over Base XTTS-v2 for default studio inference.

| Model | Duration | Peak | Speaker Similarity (↑) | WER (↓) | ASR Transcript |
|---|---:|---:|---:|---:|---|
| Base XTTS-v2 | 8.95s | 1.000 | 0.7597 | 0.0769 (7.7%) | `This is a voice cloning test, generated directly from our studio app.` |
| Fine-Tuned XTTS-v2 (20 ep) | 8.67s | 1.000 | 0.6768 | 0.0000 (0.0%) | `Hello, this is a voice cloning test generated directly from our studio app.` |

## Findings
- Speaker similarity dropped by `-0.0829` compared to Base XTTS-v2, so the retrained model did not beat the baseline overall.
- WER improved to `0.0%`, though the fine-tuned transcript added `"Hello,"` and omitted the comma before `"generated"`.
- Both clips hit `1.000` peak amplitude.
