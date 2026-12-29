---
name: technical-writing
description: >-
  Guidelines and accumulated user preferences for authoring and revising technical
  texts, project reports, and engineering documentation. Use when drafting,
  structuring, or editing technical reports, academic/engineering write-ups,
  or documentation derived from user-provided assignments or source material.
---

# Technical Writing Guidelines

Follow these rules whenever drafting, structuring, or revising technical texts (project reports, engineering documentation, academic papers). This skill is a living set of instructions built from the user's review notes—apply every rule strictly and append new rules as the user provides additional feedback.

## Authoring Rules

### 1. Verbatim Reproduction of Assignments and Provided Specifications
When a technical document includes a user-provided assignment, problem statement, or official specification (e.g., a *Zadání* section from a PDF or prompt):
- **Copy the text verbatim**: Preserve the exact wording, sentence structure, numbers, units, punctuation, and even original quirks or typos from the source text.
- **Format only, do not rewrite**: You may adapt typographical and structural formatting to fit the target format (for example, Markdown blockquotes, headings, or LaTeX math formatting for symbols such as `$\varepsilon_r$`, `$\tan(\delta)$`, or `$\Omega$`), but **never** paraphrase, summarize, reword, or normalize the wording.
- **Do not substitute with a summary**: Do not replace the verbatim text with a reworded summary or derived parameter table. If a structured summary is helpful, only add it when explicitly asked, and always keep the verbatim text intact.

### 2. Concise, Cause-and-Effect Technical Prose (No Filler)
Write technical and analytical sections concisely, without filler phrases, redundant restatements, or unmotivated equations:
- **Lead with a one-sentence physical overview**: Begin calculation or design sections with a single clear sentence connecting the physical approximation, the resulting modified parameter, and the governing condition that uses it (e.g., effective permittivity $\to$ effective length due to fringing $\to$ physical length solved from the target resonance frequency).
- **Follow forward design order**: Always compute unknown physical dimensions from the given target specifications (e.g., target frequency $f_c$, characteristic impedance $Z_0$, and substrate parameters $\varepsilon_r, h$) using synthesis formulas, rather than assuming the output width/length and plugging it into an analysis formula to verify the already-given specification.
- **Order derivations as a physical chain**: Present each step sequentially as *physical reason (why) $\to$ equation $\to$ numerical result $\to$ next dependent quantity*, rather than dumping formulas first and numbers afterwards.

### 3. Explicit Numerical Substitutions for Every Calculation
Never present analytical design calculations solely as symbolic formulas followed by a bare result or summary table:
- **Show `formula = substituted values = result` with units**: Every calculation step must explicitly show the numbers substituted from the active baseline/reference model (for example, the primary assignment variant such as `urel`) so the reader can follow and verify every intermediate value.
- **Keep one consistent reference model**: Anchor all baseline analytical calculations to the single primary target configuration unless explicitly comparing multiple variants.

## Verification Checklist

Before presenting or finalizing a technical text draft:
1. Compare any quoted assignment or specification section word-for-word against the source provided by the user to confirm zero unintended edits beyond formatting.
2. Check that calculation sections are concise, physically motivated in sequence, and free of filler prose.
3. Confirm that every analytical equation includes explicit numerical substitutions (`symbol = numbers = result [unit]`) consistent with the chosen baseline model.
4. Verify that all referenced files, figures, or data placeholders are clearly marked when experimental or measurement inputs are still pending.
