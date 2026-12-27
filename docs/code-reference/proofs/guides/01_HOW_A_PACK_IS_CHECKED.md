# How an evidence pack is checked

> State described: `main` at `3915af97`, read on 2026-12-27. Written by Claude from the code.

An evidence pack is the folder of one official test, under `packs/`. The code in `verify/` lets anyone check it without calling a model.

## From the results to the proofs

```mermaid
flowchart TD
  R[results.json: one row for each task and system] --> M[manifest.json: files, rules, published figures]
  M --> F[Fingerprint: SHA-256 of the canonical form]
  F --> S[Signature and time-stamps]
  F --> D[Public deposits]
  S --> I[publication-index.json]
  D --> I
  R --> V[verify/cli.mjs verify]
  M --> V
  I --> V
  R --> P[recalc/recalculate.py]
  M --> P
```

The manifest never changes once it is sealed. Everything added later goes into the publication index, which names the manifest by its fingerprint.

## What the check covers

| Part | What is checked | File |
|---|---|---|
| Files | Each file has the SHA-256 written in the manifest | `verify/pack.mjs` |
| Rows | Every task has a result for every system, or a recorded reason | `verify/pack.mjs` |
| Sealed set | The Merkle root of the rows | `verify/merkle.mjs` |
| Figures | Quality, time, cost, intervals and comparisons are calculated again | `verify/score.mjs`, `verify/stats.mjs` |
| Known answers | Exact answers, cost for each success, thresholds | `verify/known.mjs` |
| Ledger | The entry gives back its recorded hash | `verify/pack.mjs` |
| Dates | The time-stamp carries the right fingerprint | `verify/pack.mjs` |
| Public draw | The drand round and the sample it gives | `verify/drand.mjs`, `verify/sample.mjs` |

## The five results of a check

| Result | Meaning |
|---|---|
| `verified` | The check was run and passed |
| `pending` | An outside service has not confirmed yet |
| `discrepancy` | The check was run and failed. The command ends with code 1 |
| `insufficient` | The data or the tool needed is missing. The text says how to go further |
| `not_applicable` | This pack has nothing to check here |

A signature that this code does not verify is reported as `insufficient`, never as `verified`.

## Commands

Node 20 or later, and Python 3. Nothing to install.

```bash
node verify/cli.mjs verify packs/test-4
```

```bash
python3 recalc/recalculate.py packs/test-4
```

The second command shares no code with the first. It writes `recalc-report.md` and `recalc-report.json` in the current folder, or in the folder given with `--out`.

## Deposits

A deposit in Zenodo, Hugging Face, OSF, the Internet Archive or Kaggle never runs by itself. A person starts the workflow by hand and types the exact word asked for. The code checks each file against the manifest before it sends anything, and compares what the service holds with what was sent. Rehearsals use a sandbox, a private space or a test collection.

## Limits

- The code proves that the published figures follow from the published rows. It does not prove that the reviewers' scores were right.
- The statements of the tasks and the answers are not published, so nobody outside can score them again.
- A Lab Brief has no public row for each task. Its figures cannot be calculated again.
