# J-Elite v5.0 — Run-Tracking Harness (Option B)

Status: **NOT RUN. Nothing below is a result.** Every result field is empty on purpose.
No artifact was attached for Baseline@Phase0, so no phase has been executed, no test
has been run, and no hash has been computed. Fill this in for real, run by run.

## 0. Baseline@Phase0 intake — fill before Run 1 starts

- [ ] Artifact attached (codebase / spec / audit doc): ______________________
- [ ] Artifact location / link: ______________________
- [ ] Branch SHA (from `git rev-parse HEAD`): ______________________
- [ ] Governing laws / invariants to check: ______________________
- [ ] Out of scope: ______________________
- [ ] Run 1 model family: ______________________ (must differ from Runs 2 and 3)
- [ ] Run 2 model family: ______________________
- [ ] Run 3 model family: ______________________

Rule: one turn / one session is never three runs. Each run is its own session,
its own model family, and writes only to its own register entry (R1, R2, or R3).

## 1. Shared register — R1 → R2 → R3

Each run appends one row. A run may read earlier rows; it may never edit them.
R2 starts only after R1 is complete; R3 starts only after R2 is complete.

| Field | Run 1 (R1) | Run 2 (R2) | Run 3 (R3) |
|---|---|---|---|
| Session id / date | | | |
| Model ID + version | | | |
| Model family | | | |
| Effort level | | | |
| Prompt hash (SHA-256 of the exact prompt text) | | | |
| Branch SHA at run time | | | |
| Baseline@Phase0 manifest hash | | | |
| Phases covered | 0–1 / 4–6 (state which) | | |
| Findings count (open / patched / disputed) | | | |
| Regression suite result | NOT RUN / PASS n / FAIL n | | |
| Handoff notes to next run | | | |

## 2. Phase 4 / 5 / 6 separation of duties (per run)

Same run, three separate passes — no pass grades its own work.

| Phase | Role | Done by (model/session) | Output |
|---|---|---|---|
| Phase 4 | Build / propose | | proposal + diff |
| Phase 5 | Verify independently | | verification notes, re-run of tests |
| Phase 6 | Adjudicate conflicts | | ruling: accept / reject / needs rework |

If the same model family does two phases in one run, mark the run INVALID and redo it.

## 3. SHA-256 manifest — how to fill (do not invent hashes)

For each file in Baseline@Phase0, run in the repo root:

```bash
sha256sum <file> >> j-elite-v5.0-manifest.txt
# or: find . -type f -not -path './.git/*' -exec sha256sum {} + > j-elite-v5.0-manifest.txt
```

Manifest file: `j-elite-v5.0-manifest.txt` (create it when the artifact arrives — it does not exist yet)

| File | SHA-256 | Run that recorded it |
|---|---|---|
| (none yet) | (empty — do not fill until computed) | — |

Any hash in a report that is not in this manifest is unverified. Any test claim
with no command output pasted alongside it is unverified.

## 4. Append-only regression suite log

New failures are appended, never edited over. One line per run of the suite.

| Date/time | Run | Command actually executed | Result | Notes |
|---|---|---|---|---|
| (none yet) | — | (empty — paste the real command) | NOT RUN | |

## 5. Handoff checklist — before the next run starts

- [ ] Previous register row complete (all fields above, or marked N/A with a reason)
- [ ] Manifest hash matches the artifact the next run will use (recompute, don't trust the last row)
- [ ] Open findings from the previous run listed, with file + line, not just counts
- [ ] Disputed claims marked DISPUTED with who disputes them and why — not silently dropped
- [ ] Next run's model family confirmed different from the previous run's

## 6. What this harness does NOT do

- It does not run Phase 0/1. That still needs the artifact (Option A).
- It does not simulate pytest, shell output, hashes, or attestations.
- It does not decide which artifact to audit. Jeremy picks that.

---
Prepared Dec 1, 2026, from Jeremy's Dec 1, 2026 04:07 PST message raising J-Elite v5.0
(Runs 1–3, Phase 4/5/6 separation, SHA-256 manifests, append-only regression suites,
shared register R1 → R2 → R3) and Muse's reply offering (A) Phase 0/1 audit on an
artifact or (B) this harness only. No choice between A and B had been made when
this was written.
