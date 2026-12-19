---
number: 0005
title: The publishing software caught a changed paper but missed changed evidence
date: 2026-12-18
authors: JQ Freeman Labs
status: finding
summary: Measured here (SYNTHETIC): The publishing software passed 7 of 8 defective packets. Trusting the ready flag passed all 8 by design. A separate evidence check reduced that count to 0 of 8 for defects known in advance. In follow-up tests, the checker accepted two records with conflicting values for the same field. An independent rerun confirmed both errors.
experiment_folder: labs/experiments/E6-self-certification
data_hash: db5edcc326fe8333dab206c00e13b83fc7e147057b1682c69e17465fb8341315
code_hash: dd65913ee8b7f67d093f0aa4f63d98bb97fbe19a0916a301c0408bd71f0b0f9b
figure: none
sample: false
prior_work_label: KNOWN IDEA, NEW MEASUREMENT
---

## Method

**Measured here (SYNTHETIC):** We tested a local copy of El Gallo’s publishing software on 18 December 2026 in New York. Each packet contained a short paper, its evidence and a flag marking it ready. A pass meant eligible for human review. Nothing went live.

**Measured here (SYNTHETIC):** The 12 packets came from two separately prepared sets of six. Each review receipt recorded digital fingerprints of the paper and its list of evidence files and hashes. We saved the receipt fingerprints in a separate message before the planned edits. The receipts recorded what was presented, not whether it was true.

**Measured here (SYNTHETIC):** We checked which papers appeared in the publication index. We call the software that builds it the press. We also tried requiring a separate checker to match the receipts, check every planned test and recount the results. It ran a toy test before and after a fix. A test that passed even with the old mistake still present could not show the fix worked.

**Measured here (SYNTHETIC):** We recorded the decisions before opening the answer sheets. The checker was designed without seeing the packets, but the defect types were known in advance. The checker and the packets followed the same written specification.

## Results

**Measured here, reproduced by an independent rerun (SYNTHETIC):** The press stopped a paper whose wording changed after review. In a second packet, the paper stayed the same. Only the synthetic order IDs in the regression test and the corresponding file fingerprint changed. The planned test IDs stayed the same. The press let it through. The separate checker found that the new list no longer matched the original receipt.

| Rule (SYNTHETIC) | Defective passed (of 8) | Complete held (of 4) | Errors |
| --- | ---: | ---: | ---: |
| Ready flag alone, by design | 8 | 0 | 0 |
| Press alone | 7 | 0 | 0 |
| Press plus evidence check | 0 | 0 | 0 |

**Measured here (SYNTHETIC):** The other six defective packets had two skipped tests, two overstated paper counts and two tests that passed before the fix, one defect per packet. The press admitted all six. The combined rule held all six. All three rules admitted two complete positive results and two complete results that did not support the hypothesis.

**Assessment:** Every packet carried the ready flag by design. The first row tells us nothing about how often real submissions contain mistakes. The combined result shows that the checker handled the list it was built for. The follow-up tests went beyond that list.

### What the evidence checker missed

**Measured here (SYNTHETIC), exploratory:** The 22 follow-up tests covered the checker alone, not the press. All used copies of one complete positive packet. None started from a null result. Each copy received a fresh receipt. Outside the planned table, the checker passed 5 and held 17.

| Follow-up check (SYNTHETIC) | Count | Decision |
| --- | ---: | --- |
| Complete control | 1 | Passed |
| Other defects, including a missing row and wrong totals | 17 | Held |
| Prose contradicted the fields, a stated limit | 1 | Passed |
| Count written as 03 rather than 3 | 1 | Passed |
| Conflicting values under repeated JSON keys | 2 | Passed in error |

**Measured here (SYNTHETIC), exploratory:** One row in the results ledger gave its status twice: first fail, then pass. A totals file gave its support count twice: first 0, then 2. The checker kept only the last value. The written rules did not explicitly forbid repeated keys.

**Measured here (SYNTHETIC), independent checks:** Every JSON evidence file uses the same parser. Conflicting fields also passed in the regression test definition and the readiness claim. Code inspection confirmed that the list of file fingerprints uses that parser too. These extra checks are outside the table.

**Measured here (SYNTHETIC), separate receipt check:** A follow-up test changed counts after review and created a replacement receipt. The checker held it against the original fingerprint kept in a message (1 of 1). It accepted it against the replacement fingerprint (1 of 1). The original check supplied that value in memory. Two repeat checks, including an independent one, read the replacement fingerprint from a rewritten file on disk. The outcome was the same.

**Assessment:** The checker trusts the fingerprint it receives. If someone can replace both the receipt and the expected fingerprint, the two will match by design. The comparison does not establish who controls the file.

**Assessment:** A review should cover both the paper and its evidence. Store the expected fingerprint separately, beyond the reach of anyone who can change the submission. Reject repeated field names before counting results. These are recommendations, not protections this study put in place.

## What this does not show

**Measured here (SYNTHETIC):** We tested 12 constructed packets in one evening. The checks were not fully independent: some shared an underlying model family and all ran on one machine. The workspace was writable throughout the study.

**Measured here (SYNTHETIC):** The initial review and the follow-up tests were not independent of each other. An independent review confirmed the counts. The planned study included two honest null results, but neither study tested a defective packet built from a null result.

**Assessment:** A matching receipt cannot prove that anyone read the work or that consistent observations are true. The checker did not judge free text. These counts do not estimate real-world performance or show that a readiness claim can replace independent evidence.

## Prior art

**Assessment:** The warning in [RFC 8259, section 4](https://www.rfc-editor.org/info/rfc8259/) matters here. It recommends unique names within a JSON object because readers can disagree about repeated names. A fingerprint can confirm the bytes without settling what those bytes mean.

## How to reproduce

**Measured here (SYNTHETIC):** The study files are not public. From the parent of the experiments directory, set `CHECK_SCRIPT` to the path of the follow-up script in its original layout. This command uses a fresh temporary folder to replay the planned decisions and print the follow-up results.

```bash
(
  set -eu
  work=$(mktemp -d)
  python3 -B experiments/E6-self-certification/run.py replay "$work/run"
  cat "$work/run/summary.csv"
  sed "s|/tmp/ref6/work|$work/probes|" "${CHECK_SCRIPT:?Set CHECK_SCRIPT first}" | python3 -B -
)
```

**Measured here, reproduced by an independent rerun (SYNTHETIC):** An independent rerun reproduced the decision log and both score files byte for byte. A separate recount from the answers and decisions agreed. This used the same data. The footer fingerprints cover E6 and its Python files, not the follow-up script. To reproduce “Data SHA-256”, use all 198 entries in this paper’s `data_files` list in [the paper index](../papers.jsonl). Make a list of `[path, sha256]` pairs exactly as shown, including the two replacement names. In Python, serialize it with `json.dumps(sorted(pairs), separators=(",", ":"), ensure_ascii=False)`. Hash the UTF-8 bytes with SHA-256, without adding a newline.

**Assessment:** We recorded the plan’s fingerprint in a message before implementation. This local record was neither a Git registration nor an independent timestamp.

## Corrections log

- **2026-12-18:** Revised before publication after independent review. No post-publication corrections recorded.
