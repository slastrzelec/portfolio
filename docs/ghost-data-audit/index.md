# 👻 Ghost Data Audit

**An auditor that checks whether a GDPR erasure request was really completed across every system that held the person's data, and produces an evidence-backed remediation plan.**

<a href="https://github.com/slastrzelec/ghost-data-audit" target="_blank" rel="noopener noreferrer">GitHub Repository</a> · <a href="https://github.com/slastrzelec/ghost-data-audit/blob/main/SPEC.md" target="_blank" rel="noopener noreferrer">Specification</a> · <a href="https://github.com/slastrzelec/ghost-data-audit/blob/main/evaluation/synthetic/RESULTS.md" target="_blank" rel="noopener noreferrer">Independent test results</a>

![Streamlit demo: a request the workflow reported as complete, the audit verdict INCOMPLETE and the plan with cited evidence](demo.png)
*The deletion workflow reported this request as complete. The audit finds a backup that can still be restored, cites the evidence file and plans the fix and its verification.*

## Why this project

Deletion workflows report their own success. A request marked `COMPLETE` can still leave a profile in a read replica, a document in a search index, an active CRM sync or a restorable backup. This project checks the workflow's claim against evidence. For each request it decides whether deletion was asked for at all, links every record that belongs to the person, reconstructs each record's state at the audit time and writes an ordered plan: findings, then remediation, then verification. Every step names its system, resource and evidence file.

It is built on the public dataset of the HackerRank Orchestrate (October 2026) challenge "Ghost Data Still Exists": 518 requests and 94 evidence files (SQL snapshots, JSON exports, five log dialects, PDFs and screenshots). I did not submit the challenge entry. This is the portfolio version, with a refactored engine, an independent test set, a test suite and a demo.

## Results

On the challenge data, **163 of the 254 requests that the workflow reported as `COMPLETE` (64%) still had personal data somewhere.**

| Evaluation | What it is | Status correct | Exact plan |
|---|---|---|---|
| 32 public samples | in-sample: the rules were developed while looking at them | 32/32 | 29/32 (step F1 0.990) |
| Independent synthetic set, first run | 48 cases from a generator written from the problem statement only, frozen with a sha256 before the first run | 30/48 | 30/48 |
| Fresh synthetic set after the fix | new seed, same generator | 48/48 | 48/48 |

The independent set did its job. All 18 failures in the first run were Polish and German deletion requests classified as "not a deletion request". The intent rules had overfitted to the challenge's languages. Every other case was exact, including replica drift, historical e-mails, look-alike decoy addresses, evidence captured after the audit and tombstones that still held PII. Only the intent vocabulary was changed. The hidden-set score of the original challenge is unknown.

**LLM layer.** The independent test showed that the rule-based intent step was the weak link, so I added an optional LLM step that asks a model only when the rules are unsure. It sends only the redacted request text, caches every answer, has a hard cost cap and falls back to the rules on any error. I measured it on 60 new phrasings in 11 languages, frozen before the first call. One run of `gpt-6-luna` cost USD 0.018.

| Intent mode | New phrasings | Deletion requests found | Public samples (status / exact plan) |
|---|---|---|---|
| Rules only | 29/60 | 8/35 | 32/32 / 29/32 |
| Hybrid (default LLM mode) | 56/60 | 35/35 | 32/32 / 29/32 |
| Hybrid, model may overrule the rules | 57/60 | 35/35 | 31/32 / 27/32 |

The first live run broke a public sample. The model read "confirm that the profile is gone" as "not a deletion request", and because anonymised analytics are attributed across the whole batch, a second case changed as well. Since then the model may add deletion intent but may never remove a deletion signal found by the rules. A missed erasure request is worse than one extra audit. This fix was made after seeing the failure, and that is stated in the results. On the 518 real requests the model changed no decision. Plain-language explanations for a privacy officer, built only from the engine's steps, named only real systems and resources in 23/23 cases.

**Ablation.** Some records carry no identifier at all, such as account deletions logged by a worker and anonymised analytics. They are attributed by heuristics that depend on this dataset's logging conventions. With the heuristics switched off, the engine still gets 32/32 statuses right and emits no wrong step (precision 1.000), but recall falls from 0.984 to 0.865 and exact plans from 29/32 to 12/32. The heuristics live in one module behind a flag because they would not transfer to another system without re-validation.

## Methodology

- **Specification first.** `SPEC.md` fixed the data-security rules, the evaluation plan and the architecture before the portfolio work started.
- **Identity.** The request e-mail is resolved through the current identity table and the audit log, so old addresses, old phone numbers and `sha256(email)` hashes still match. Matching is exact on normalised tokens, so a look-alike address never matches.
- **Time.** A record's state is the latest observation between the request and the audit. Only files captured before the audit can be cited.
- **Policy as pure functions.** Profiles, search entries and exports are deleted. Support messages and tombstones are redacted. Analytics are anonymised. Security audit logs and legal holds must be kept. Data flows are disabled and backups are blocked from restore.
- **Safe refactor.** The original 476-line engine was split into seven modules behind a thin facade. The full output of 646 cases was snapshotted first, and the split was accepted only when the output was byte-identical.

## Testing

58 pytest tests and `ruff`, run by GitHub Actions on Python 3.10 and 3.12 with synthetic data only. The challenge data is not redistributed.

**What is verified**

- **Policy:** every record category, in its violated and compliant state, produces the required operations. Retained records are never deleted. The step order is canonical.
- **Intent:** deletion requests in seven languages are recognised. Access, export and correction requests and explicit "do not delete" negations are rejected.
- **End to end:** 48/48 synthetic cases match exactly, with and without heuristics. A guard test fails if the generator or the frozen answers change, so the test set cannot be quietly fitted to the engine.
- **No answer leakage:** a spy on file access proves the solver never opens the answer files, and a static check confirms the code never references them.
- **Time cut-off:** no cited file is captured after the audit time (synthetic data in CI, all 550 real cases locally).
- **Untrusted input:** SQL evidence cannot attach files or load extensions. A poisoned file is quarantined and the rest of the audit is unchanged.
- **LLM layer (fake client, no network):** no e-mail, phone, name, hash or user id from the identity table reaches the model, even when planted in every request. API errors and malformed answers fall back to the rules. The budget cap stops calls. The cache stores no key and no prompt. The model cannot remove a deletion signal unless explicitly allowed.
- **Output contract and demo:** the output format rules are checked, and a Streamlit smoke test renders the app.

**Not covered**

- OCR of screenshots, PDFs and the five log formats are exercised only by the real dataset, which is not in CI.
- The tests were written after the engine. The synthetic cases share text templates, so they test the logic, not robustness to unseen phrasing.
- No property-based or performance tests.
- The live LLM evaluation runs locally, not in CI: one model, one run, 60 labelled cases, so a single error moves accuracy by 1.7 points.
- The attribution heuristics are validated only on this dataset.

## Limitations

- Rule-based intent misses paraphrases (29/60). The optional LLM step finds every deletion request (35/35), but it needs an API key, and in its safe default it keeps the rules' own false positives (4/25).
- The extractors are written for this dataset's evidence formats.
- When attribution of a record without identifiers is ambiguous, the engine attributes nothing rather than guessing.

**Tech stack:** Python (standard library engine), SQLite, Tesseract OCR, pdftotext, OpenAI API (optional, provider-agnostic client), Streamlit, pytest, ruff, GitHub Actions.

**Related:** the same specification-first approach and written leakage rules are in <a href="../ml-data-guard/" target="_blank" rel="noopener noreferrer">ML Data Guard</a> and the <a href="../sem-nanostructure-classifier/" target="_blank" rel="noopener noreferrer">SEM Nanostructure Classifier</a>.
