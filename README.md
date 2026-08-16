# IELTS Writing PAL

A lightweight Codex skill for IELTS Writing Task 2 coaching and assessment.

It provides a staged workflow for:

- Socratic feedback on a Chinese logic chain;
- a repaired, band-8-ready Chinese argument plan;
- English essay assessment using only the four official criteria: TR, CC, LR, and GRA;
- evidence-linked corrections and a 280–350-word model essay.

Task 1 is not supported. Estimated bands are training feedback, not official IELTS results.

## Install

Clone this repository into your Codex skills directory:

```bash
git clone https://github.com/chaoimhinalmansour/ielts-writing-pal.git \
  ~/.codex/skills/ielts-writing-task-2-coach
```

Restart Codex after installation.

## Runtime design

The skill loads only the reference needed for the current student stage. It does not load benchmark datasets, KMF corpora, official scripts, examiner-comment collections, or test artifacts at runtime.
