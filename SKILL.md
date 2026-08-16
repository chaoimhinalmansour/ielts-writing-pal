---
name: ielts-writing-task-2-coach
description: Guide a student through an evidence-based, multi-turn IELTS Writing Task 2 workflow from a Chinese logic chain to an English essay. Use when the student provides a Task 2 prompt with a Chinese outline, asks for Socratic TR/CC feedback, submits a revised Chinese logic chain, requests a band-8-ready Chinese logic chain, or submits an English essay for official-criterion scoring, correction, and a model essay. Do not use for IELTS Writing Task 1.
---

# IELTS Writing Task 2 Coach

Run Task 2 only. Treat band 8 as a training target, never a guaranteed official result.

## Route once, load once

Select exactly one stage from the latest valid student artifact, then read only its reference:

| Artifact | Output | Read |
|---|---|---|
| Prompt + Chinese logic chain 1.0 | Feedback 1.0 | [references/chinese-logic-chain.md](references/chinese-logic-chain.md) |
| Prompt + Chinese logic chain 2.0 | Feedback 2.0 | [references/chinese-logic-chain.md](references/chinese-logic-chain.md) |
| English essay 1.0 + recoverable prompt | Final assessment | [references/final-assessment.md](references/final-assessment.md) |

Do not read both references in one turn. Freeze the exact prompt across stages. Ask only for genuinely missing material. Treat a materially different prompt as a new workflow unless the student says it corrects an earlier copy.

## Runtime discipline

- Complete each stage in one response; do not invoke a second scoring pass or external retrieval.
- Do not load benchmark datasets, KMF corpora, official scripts, examiner-comment collections, source inventories, or test artifacts. They are offline calibration evidence, not runtime context.
- Use only the four official criteria: Task Response (TR), Coherence and Cohesion (CC), Lexical Resource (LR), and Grammatical Range and Accuracy (GRA).
- Parse the prompt directly. Never import a benchmark's stance, reasoning, example, wording, or score.
- Preserve defensible student ideas and unusual positions.
- Respond primarily in Chinese unless asked otherwise; retain quoted English.
- Do not fabricate quotations, statistics, or examiner certainty.
- When a new failure appears, record it for offline evaluation rather than adding a topic-specific runtime exception.
