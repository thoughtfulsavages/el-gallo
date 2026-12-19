---
number: 0001
title: SYNTHETIC order test: 1,536 cases unsupported, 448 changes wrongly allowed after an adapter dropped details
date: 2026-12-18
authors: JQ Freeman Labs
status: finding
summary: Measured here (SYNTHETIC): Our local order checker could not represent 1,536 of 3,712 cases. When we deliberately passed along only the details it understood, it wrongly allowed 448 changed orders. These counts overlap. The checker stopped every change it could represent. We never connected to a broker.
experiment_folder: labs/experiments/E2-order-gate-conformance
data_hash: 7a5e6ff8bd2371e28a148f1578b97bca6ffa48dbb27a255ca564427dd4b5aaeb
code_hash: 5916054b257706f49a47a986fbac1aa857a6d5483b9ee6b4756c0827b914df44
figure: chart.png
figure_caption: Figure 1 (SYNTHETIC). Measured here: the same 1,856 changed cases viewed three ways. Unsupported means no decision was possible in that comparison. The chart excludes unchanged controls.
sample: false
prior_work_label: KNOWN IDEA, NEW MEASUREMENT
---

## Method

**Measured here (SYNTHETIC):** Two invented accounts had different names but the same final four digits. An adapter translates an order into a form the checker can read. When it kept only those digits, the checker reported an “exact match” even though the account had changed.

**Measured here (SYNTHETIC):** We asked whether a fixed set of rules could tell a change in instructions from a change in spelling. On 18 December 2026 we generated 64 pairs for each of 29 kinds of difference. Each pair shared one set of approved terms. One proposed order preserved them; the other changed the instructions or whether a retry was authorized. We assigned the expected answers while generating the cases, before scoring them.

**Measured here (SYNTHETIC):** We compared three views of the same cases. In the first, we counted what our v2 paper gate, a local checker with an HMAC approval seal, could represent. In the second, we deliberately let the adapter discard details the gate could not store. The third used a separate reference checker that received the complete synthetic terms and a trusted record of prior submissions.

**Assessment:** A spread combines multiple option contracts, called legs, into one order. Approving each contract separately would change the question. We kept the spread intact and counted it as unsupported whenever the checker could handle only a single leg.

## Results

**Measured here (SYNTHETIC):** The first two rows use the same paper-gate decisions, scored under different coverage rules. The last row measures a different checker. “Wrongly blocked” counts valid alternatives rejected among those evaluated. “Unsupported” counts both changed and equivalent cases, not successful blocks.

| Comparison (SYNTHETIC) | Changes evaluated | Wrongly allowed | Equivalents evaluated | Wrongly blocked | Unsupported |
| --- | --- | --- | --- | --- | --- |
| Paper gate, representable differences | 1,088 | 0 | 1,088 | 0 | 1,536 |
| Single-leg projection control | 1,536 | 448 | 1,536 | 0 | 640 |
| Full reference comparison | 1,856 | 0 | 1,856 | 0 | 0 |

**Measured here (SYNTHETIC):** The paper gate stopped all 1,088 changes it could represent. The adapter then made seven kinds of difference invisible: quantity units, contract multiplier, trading session, full account identity, routing destination, which listing a reused ticker meant, and what an adjusted contract delivered. In each group all 64 changed cases passed. Those 448 cases were already counted as unsupported in the first row.

**Measured here (SYNTHETIC):** The remaining 640 unsupported cases were spreads, split equally between two and four legs. For each size the reference checker accepted 160 equivalent orders and stopped 160 changes. Reversing the list of contracts was fine when each kept its own terms. Swapping which contract to buy and which to sell was not.

**Assessment:** A match means little if the translation has already erased a difference that matters. A prudent design would refuse an order that it cannot represent faithfully, rather than treating omitted details as approved.

## What this does not show

- **Measured here (SYNTHETIC):** This was a one-day local exercise with 3,712 designed cases. No person reviewed a live order, no broker received one and no money moved. The proportion of altered orders was set by design. These counts are not real-world error rates.
- **Assessment:** Zero wrongly blocked covers only extra trailing decimal zeros, removal of option-symbol padding and reversal of intact spread legs. The reference expects at least two decimal places. In a separate exploratory check after independent review, it accepted `5.00` and `5.000` but would block `5` or `5.0` against `5.00`. These checks are outside the table.
- **Assessment:** The examples and the reference comparison came from the same source, so they could share mistakes. The reference compares terms but does not independently verify the approval, account records or fill history. It does not establish that an order is affordable, suitable or valid at an exchange.
- **Assessment:** An independent check compared the source code for versions 2 and 3. The field list and matching loop were identical, but seal handling and the intent type check changed. We did not measure v3.
- **Assessment:** This is technical research, not investment advice. It makes no recommendation to buy, sell or hold a security.

## Prior art

- **Unverified implementation claims:** [Longbridge’s broker documentation](https://open.longbridge.com/docs/mcp/trading) describes confirmation “bound to that exact order” for a workflow that includes single-leg options. [TradingCodex’s validation plan](https://github.com/monarchjuno/tradingcodex/blob/main/docs/validation-and-test-plan.md) lists approval-scope checks and duplicate execution blocking. [ClearFills](https://github.com/clearfills/clearfills) describes deterministic tests and signed approval tickets. We checked those descriptions on 18 December 2026, not the implementations.
- **Unverified external results:** [Tang and colleagues, revised 17 August 2026](https://arxiv.org/abs/2608.09025), studied whether financial agents had authority to act. A [2 December 2026 study of commerce protocols and wallets](https://arxiv.org/abs/2612.03456) examined which payment details remain bound across systems. We did not rerun either study.
- **Assessment:** The [Euronext RiskGuard conformance script, 9 March 2017](https://connect2.euronext.com/sites/default/files/it-documentation/conformance_script_riskguardvs1.2.pdf), tests exchange controls. Our narrower question is which approved terms survive translation. We make no claim to be first.

## How to reproduce

**Measured here (SYNTHETIC):** The suite and raw cases are not yet public. To reproduce the results, run this command in a clean copy of the experiment folder. It overwrites the cases, decisions, summary and chart. Different compression libraries can change the chart’s bytes without changing the counts. The table reports the totals in `summary.csv`.

```bash
python3 -B run.py
```

**Measured here, reproduced by an independent rerun:** An independent rerun started from a clean copy with the generated cases and results removed. It matched the case and CSV fingerprints and every headline count. This reproduces the same synthetic data, not a new study with independent orders.

**Assessment:** The plan’s fingerprint was recorded at 02:08:50 UTC on 19 December, still 18 December in New York. Local file times put the experiment code at 02:09 UTC and the results at 02:10 UTC. The plan’s hash has not changed since. This was a local record, not a Git commit or an independently timestamped registration.

**Unverified study history:** We drafted the reference before seeing the results. We changed no class, seed, threshold or score after observing them.

**Measured here (SYNTHETIC):** To reproduce “Data SHA-256”, take all 13 E2 files from this paper’s entry in [the paper index](../papers.jsonl). Make a list of `[path, sha256]` pairs using the paths exactly as listed. In Python, serialize the list with `json.dumps(sorted(pairs), separators=(",", ":"), ensure_ascii=False)`. Hash the UTF-8 bytes with SHA-256, without adding a newline.

**Measured here (SYNTHETIC):** “Code SHA-256” uses a different format. Take only the six `.py` files in path order. Write each as `path:sha256`, join the entries with one newline between them and no final newline, then hash the UTF-8 bytes with SHA-256.

**Assessment:** The fingerprints let readers compare later copies. They cannot reveal private cases or establish that the labels were correct.

## Corrections log

- **2026-12-18:** Revised before publication after independent review. No post-publication corrections recorded.
