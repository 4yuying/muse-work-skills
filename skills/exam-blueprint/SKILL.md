---
name: exam-blueprint
description: Build balanced mock exams and structured review quizzes using a Knowledge Point -> Ability -> Question Type blueprint instead of dumping random generic questions.
---

# Exam Blueprint Generator

Generalized from `Cyrene-Agent`'s `cyrene-exam-paper` skill.

## When to Use
- Formal mock exams, chapter assessments, or end-of-unit mastery checks.

## When NOT to use
- Quick 2–3 question casual recall checks during tutoring (keep those lightweight inside `learn-tutor`).
- General project planning or non-study tasks.

## Step 1: Build the Blueprint Before Writing Questions
Never jump straight into writing questions from a template. First derive a compact blueprint from the user's actual notes/materials:
1. List the **knowledge points** actually covered.
2. For each point, identify the **target ability** being tested.
3. Map each ability to the best **question type**:

| Target Ability | Best Question Type |
| --- | --- |
| Recall / definition | Short answer, fill-in-the-blank, or crisp multiple choice |
| Concept distinction | Contrast question or "spot the flaw" prompt |
| Mechanism / reasoning | Worked explanation, causal chain, or "what happens if X changes?" |
| Application / transfer | Realistic mini-scenario or hands-on problem |
| Synthesis / trade-offs | Open-ended design or structured essay prompt |

## Step 2: Deliver in Three Clean Parts
1. **Exam Paper** (clear points, optional time budget, no spoilers)
2. **Answer Key & Rubric** (only after the user submits or asks—explain *why* distractors fail)
3. **Weak-Spot Review** (pinpoint which knowledge point/ability missed, suggest one focused follow-up drill)
