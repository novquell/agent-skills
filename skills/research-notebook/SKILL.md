---
name: research-notebook
description: Organize research papers and notes with any AI assistant — summarize, compare, quiz, and generate slides. Works with Gemini Notebook, NotebookLM, ChatGPT, Claude, DeepSeek, or any model with document upload. Use when the user wants to digest papers, prepare for exams or presentations, or turn recordings into study material.
---

# Research Notebook

Turn scattered papers, notes, and recordings into study-ready material. Model-agnostic: use whatever AI tool is available (Gemini Notebook, NotebookLM, ChatGPT, Claude, DeepSeek, local models).

## When to use

- User drops papers/PDFs and wants the key points
- Exam or interview preparation from source material
- Turning lecture recordings into notes
- Generating slides or an overview from research

## Workflow

1. **Collect sources** — Gather the papers, PDFs, links, or recordings the user provides. One notebook/topic at a time; do not mix unrelated subjects.
2. **Summarize** — For each source, extract: research question, method, key results, limitations. Keep numbers exact; never invent results.
3. **Cross-compare** — When multiple papers cover the same topic, build a comparison table: method, dataset, metric, result.
4. **Quiz** — Generate practice questions from the material: concept checks first, then calculation/derivation, then application. Provide answers separately so the user can self-test.
5. **Slides** — Outline a presentation: title, motivation, method, results, conclusion. One idea per slide; figures referenced by source.
6. **Track citations** — Note DOI or source link for every claim so the user can verify.

## Tool notes

- **NotebookLM / Gemini Notebook**: best for source-grounded Q&A over uploaded docs.
- **ChatGPT / Claude / DeepSeek**: upload PDFs directly; for long papers, chunk by section.
- **No upload available**: paste abstract + key sections, or provide DOI for lookup.

## Rules

- Never fabricate paper contents, numbers, or citations.
- Mark anything inferred vs. directly stated in the source.
- If a source is inaccessible, say so and work with what is available.
