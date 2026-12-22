# Coding documentation: Design Systems Artefacts Dataset

This folder documents how a sample of this dataset was coded independently by four coders (two human, two AI), reviewed by one independent human reviewer, and how disagreements were resolved. It belongs to the master thesis "Dizajn sistem kao softverski artefakt" (S. B. Aleksić, 2027).

The protocol documents and forms are in Serbian, the language in which they were used. They are published as they were used; nothing was translated or rewritten.

## What was coded

- Items: R1–R9
- Units: 55 repositories of design systems (text snapshots)
- Protocol: codebook v0.2, locked 12 Dec 2026; the codebook was not changed after locking
- Coders: Koder A and Koder B (human), ChatGPT (model gpt-6.2-sol via OpenAI Codex CLI 0.177.1, medium reasoning) and Qwen 3.6 (35b) (local, Ollama, temperature 0, seed 42, context 32,768 tokens)
- Reviewer: one independent human reviewer (Recenzent)
- Disagreement resolution: conversation, 14 Dec 2026

People are identified by role only (Koder A, Koder B, Recenzent). The assignment keys that link form rows to coders are not published.

## Files

| Path | Content |
|---|---|
| `forms/Obrazac_Koder_A.xlsx` | Empty coding form, Koder A |
| `forms/Obrazac_Koder_B.xlsx` | Empty coding form, Koder B |
| `forms/Obrazac_Recenzent.xlsx` | Empty reviewer form (first package) |
| `forms/Obrazac_Recenzent_supplement.xlsx` | Empty reviewer form (supplementary package) |
| `forms/Zapisnik_neslaganja_Artefakti.xlsx` | Disagreement record as handed to the participants: values of A, B and the reviewer are filled in, the decision columns are empty |
| `protocol/codebook_v0.2.txt` | Codebook (final, locked version) |
| `protocol/instructions_ai_coders.txt` | Instructions given to the AI coders (prompt text) |
| `protocol/instructions_disagreement_resolution.txt` | Instructions for the disagreement-resolution session |
| `protocol/instructions_human_coders.txt` | Instructions for the two human coders |
| `protocol/instructions_reviewer.txt` | Instructions for the reviewer (first package) |
| `protocol/instructions_reviewer_supplement.txt` | Instructions for the reviewer (supplementary package with disputed items) |
| `results/agreement_by_item.csv` | Raw agreement and Cohen kappa per item for the six coder pairs |
| `results/ai_coders_first_measurement_T1.md` | Notes on the first measurement of the two AI coders (T1) |
| `results/codes_four_coders.csv` | Codes of the four coders for every unit and item (before disagreement resolution) |
| `results/disagreement_resolution_record.csv` | Sheet "Zapisnik" of the completed record as CSV |
| `results/disagreement_resolution_record.xlsx` | Completed disagreement record: final value, evidence, reasoning, and whether the outcome depends on the reading of the codebook |
| `results/reviewer_comparison.csv` | Reviewer decisions beside the codes of the four coders |

## How agreement was computed

- `raw_agreement` counts units on which both coders gave the same value, out of all units (`n_units`).
- Cohen kappa is computed per item for each of the six pairs. Pairs in which either coder gave "nejasno" (unclear) are left out of kappa (`n_in_kappa`) and remain in the raw count.
- Kappa was computed before the disagreements were resolved. The working threshold of 0.70 was set by the author before measurement; it is not a general standard.
- With very uneven distributions kappa can be low although raw agreement is high; read both columns.

## Summary (two human coders, before resolution)

Identical codes: 465 of 495.

| Item | Identical | Kappa |
|---|---|---|
| R1 | 47 of 55 | 0.825 |
| R2 | 54 of 55 | 1.000 |
| R3 | 54 of 55 | 0.941 |
| R4 | 46 of 55 | 0.765 |
| R5 | 47 of 55 | 0.916 |
| R6 | 55 of 55 | 1.000 |
| R7 | 52 of 55 | 1.000 |
| R8 | 55 of 55 | 1.000 |
| R9 | 55 of 55 | 1.000 |

Disputed items resolved: 30; in 21 of them the outcome depended on the reading of the codebook. The final values are therefore not a gold standard.

## What is not included

- The text snapshots (corpus) given to the coders: they are copies of third-party pages and repositories. The unit identifiers in the forms name the sources.
- The filled-in forms of individual coders and of the reviewer as separate files. Their codes are in `results/codes_four_coders.csv` and `results/reviewer_comparison.csv` under role labels.
- The assignment keys, the names of coders and reviewers, and self-reported working times.
- The raw JSON answers of the AI coders.
- Notes on the first AI measurement (T1) are in `results/ai_coders_first_measurement_T1.md`.

## Integrity

SHA-256 of the locked codebook file as used in coding: `e8a04bc2c39a299e6cedaebcdecc84455b0896044835deb16ae6bce1481d30d3`. The published copy is byte-identical to that file.

Licence: as stated in this repository for data and documentation.
