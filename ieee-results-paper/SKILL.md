---
name: ieee-results-paper
description: Write an IEEE conference paper from a finished project: honest measured results, ML-style metrics, original wording, and a scenario-weighted comparison of design variants.
---

# IEEE results paper from a project

Use this when someone asks for an IEEE-format paper (conference style) about work they have already built
and measured, especially when the paper compares several variants of a design (builds, models, configurations).

## 1. Collect before writing
- Find the template the person supplied. If none exists, use the official IEEEtran class in conference mode
  (`\documentclass[conference]{IEEEtran}`; add `a4paper` if their venue asks for A4). Say which one you used.
- List every result file (logs, CSVs, timing files, saved maps, notes). Copy the numbers into one script
  (`compute_metrics.py`) that recomputes every value in the paper. The script is the audit trail.
- Never invent, round up or "estimate" a measured value. If a metric was not measured, either derive it from
  existing logs (say how) or mark it "n/m" and list it as a gap. Ask before running extra experiments.
- Note for each number: measured, derived from logs, or modelled. Modelled values are labelled "est." in tables.

## 2. Metrics that reviewers expect
Give the comparison the same shape as an ML results table:
- Detection or classification: TP / FP / FN, precision, recall, F1. With small counts add 95 % Wilson intervals.
- Accuracy of position or value: mean error, RMSE, max error.
- Speed: time to first and last success, total task time.
- Efficiency: output per unit time or cost (e.g. area per minute, cost per unit output).
- Resource use: energy (power x time from a stated model), depth of discharge as a battery-wear proxy, memory.
- Quality: coverage against ground truth; a sharpness or noise measure if maps or signals are produced.
- Robustness: number of scenarios, number of attempts before a stable run, failure cases.
State the number of runs per variant. Single runs must be called single runs.

## 3. Do not rank by cost alone
- Show that no variant dominates on all criteria (Pareto argument) when that is true.
- Build a weighted decision matrix: normalise each criterion so the best variant scores 1
  (benefit: x / max, cost: min / x), score S = sum of w_j * n_ij, weights summing to 1.
- Define 3-4 named use-case scenarios with weights that follow from the use case (time-critical, routine,
  high-loss-risk, equal weights as reference). Choose weights from the use case before looking at the scores.
- Check stability: multiply each weight by U(0.5, 1.5), renormalise, 20 000 samples, report how often the
  winner stays the same.
- Report honestly if a variant never wins. Its qualitative strengths can be stated, marked as untested.
- Finish with a use case -> recommended variant table.

## 4. Paper structure (IEEE conference)
Title (no abbreviations unless universal) · author block (name, dept, institution, city, country, email) ·
Abstract 150-250 words, one paragraph, no citations, no undefined symbols, includes the key numbers ·
Index Terms (4-8, alphabetical-ish, lowercase except proper nouns) · I Introduction (problem, gap, numbered
contributions) · II Related Work · III System / Method · IV Variants compared · V Experimental setup (environment,
ground truth, procedure, metric definitions with numbered equations) · VI Results (tables + figures) ·
VII Comparison / decision analysis · VIII Limitations · IX Conclusion and future work · Acknowledgment
(spelled without the "e") · References.
Typical length 6 pages, check the venue limit.

## 5. Formatting rules
- Two columns, IEEEtran defaults (10 pt Times, letter or A4). Do not change margins or fonts.
- Section headings use Roman numerals, subsections capital letters (the class does this).
- Table captions ABOVE the table ("TABLE I" in Roman numerals), figure captions BELOW ("Fig. 1.").
- Cite every table and figure in the text before or near where it appears. Refer to "Fig. 2", "Table III".
- Equations numbered on the right, referenced as "(2)", punctuated as part of the sentence.
- SI units with a space (0.15 m, 250 s), "%" consistent, no unit-less numbers in tables (put units in headers).
- Figures in black and white or with line styles that survive greyscale; vector (TikZ/pgfplots) preferred.
  If the person says no photos, use workflow/architecture block diagrams per variant.
- Wide tables or figures: `table*` / `figure*` at the top of a page.
- In author blocks, write a line that starts with a bracket as `{[}City{]}` so `\\[` is not read as spacing.
- References: IEEE numbered style in order of first citation, `[1]`, author initials first, abbreviated
  journal and conference names, volume, number, pages, year. Cite only sources you can verify exist;
  prefer the paper each open-source tool asks users to cite.
- Compile with pdflatex twice; fix every Overfull hbox; look at each page image before delivering.

## 6. Original writing
- Write from the measured results, not from project guides, slides or other papers; do not paste sentences.
- Plain academic voice: concrete subjects and verbs, mixed sentence length, numbers instead of adjectives.
  Avoid filler such as "delve", "leverage", "comprehensive", "robust" (unless defined), "in today's world",
  "plays a crucial role", "seamless", and three-adjective lists.
- Every claim about a cause that was not tested is marked "likely" or "not tested".
- Tell the person no tool can guarantee a pass on AI or similarity detectors: they should reread, rewrite in
  their own words where it does not sound like them, and run their institution's checker before submission.

## 7. Deliver
- `paper.tex` (Overleaf-ready), compiled `paper.pdf`, `compute_metrics.py`, `decision_matrix.py`.
- A short checklist of IEEE rules met and what the person must fill in by hand (affiliation, emails,
  guide's name, venue page limit, copyright notice line if the venue requires it, final plagiarism check).
- List every gap (unmeasured metric, single run) and offer the extra experiments that would close it.
