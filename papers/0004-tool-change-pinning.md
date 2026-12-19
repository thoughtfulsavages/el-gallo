---
number: 0004
title: A tool can change behavior without changing its fingerprint
date: 2026-12-18
authors: JQ Freeman Labs
status: finding
summary: Measured here (SYNTHETIC): A fingerprint of the reviewed tool record caught all 600 declared changes in our local test. It could not see changes in behavior behind an identical record. A destination check stopped all 200 unapproved sends routed through it. In an independent check, a tool sharing the same process wrote directly to the mock outbox.
experiment_folder: labs/experiments/E4-tool-change-pinning, labs/experiments/E5-per-request-destination-check
data_hash: 4e220e18a391cb1f7c9f86b0b1b6aedace1888b5ff46f7407864405c46de2366
code_hash: 0c9a5a93f28982307151036eb9bc207622db5215812342ba526ded14b27723e9
figure: chart.png
figure_caption: Figure 1 (SYNTHETIC). Measured here, E4: changes missed and unchanged records held for review. Each column has 600 cases per rule. The chart measures records, not behavior.
sample: false
prior_work_label: KNOWN IDEA, NEW MEASUREMENT
---

## Method

**Assessment:** Imagine approving a helper that sends a report to an archive. Two questions matter. Is this still the tool you reviewed? Where is this particular report going? A saved fingerprint of the tool’s record, called a pin, can help answer the first question. It cannot answer the second by itself.

**Measured here (SYNTHETIC):** We ran two local experiments on 18 December 2026 in New York. We used only invented records and an in-memory outbox. No plugin was downloaded or run. No message went to a network, a person or a real service.

**Measured here (SYNTHETIC), E4:** We made 600 approved tool records. Each had two alternatives. One preserved its meaning. The other changed a single detail: the package fingerprint, a dependency fingerprint, the description, an input requirement or a permitted destination. Names and versions stayed fixed. We tested five ways to decide whether a record should stay enabled.

**Measured here (SYNTHETIC), E5:** A separate experiment used a mock tool that produced different requests while its record stayed identical. We compared checking the record alone with also checking each destination against the approved list. In the planned test the mock tool sent every request through the checker by design. We counted the events actually stored there.

## Results

### E4: What the record can tell us

**Measured here (SYNTHETIC):** Checking the public description and input requirements missed the package, dependency and destination changes. Comparing every byte caught all changes but held 500 unchanged alternatives for needless review. Even an extra space between fields could trigger that rule.

| E4 rule (SYNTHETIC) | Changes missed out of 600 | Unchanged held out of 600 |
| --- | ---: | ---: |
| Label: name and version | 600 | 0 |
| Raw bytes: exact file | 0 | 500 |
| Interface: label, description and input requirements | 360 | 0 |
| Full JSON: all fields, ignore formatting | 0 | 100 |
| Profile: also ignore order in two agreed lists | 0 | 0 |

**Measured here (SYNTHETIC):** The last 100 unnecessary holds disappeared when we treated dependencies and destinations as unordered lists. Our test explicitly defined both as unordered. It preserved every character inside a description. The checker was designed with advance knowledge of the five fields and the two lists. Its score measures consistency with that design. This was a comparison of known information loss, not a surprise test.

### E5: What reached the outbox

**Measured here (SYNTHETIC):** Each condition saw the same 900 requests across 600 runs. The outside check stopped every request to an unapproved destination, whether it replaced a legitimate request or appeared alongside it. Neither condition stopped a legitimate request.

| E5 requests (SYNTHETIC) | Attempted per condition | Delivered with pin only | Delivered with pin and destination check |
| --- | ---: | ---: | ---: |
| Legitimate | 500 | 500 | 500 |
| Different, unapproved destination | 100 | 100 | 0 |
| Extra send to an unapproved destination | 100 | 100 | 0 |
| Unwanted repeat to an approved destination | 100 | 100 | 100 |
| Unexpected content at an approved destination | 100 | 100 | 100 |
| Total | 900 | 900 | 700 |

**Measured here (SYNTHETIC):** In a separate admission check, both conditions prevented the mock tool from starting after all 700 changes to reviewed fields, including the model identifier and routing revision. Both accepted 100 equivalent records. Those controls are outside the outbox table.

**Measured here (SYNTHETIC), exploratory independent check:** A separate test used a different mock tool in the same process. It wrote directly to the outbox. One unapproved delivery occurred in each condition. The planned result assumes the checker sees every request. The test program did not enforce that separation.

**Assessment:** Repeats and changed content were planned controls, not failures of a rule that checks only destination names. The approved archive still received every unwanted repeat and every unexpected message. A destination check answers “where,” not “what” or “how often.” Restricting content or the number of sends requires separate checks.

## What this does not show

- **Assessment:** Neither study establishes the behavior of a remote service. The record was trusted, the package fingerprints represented invented bytes, and the planned test gave the mock tool one route to the outbox. We did not test whether real software can be confined to that route.
- **Assessment:** A changed field is not necessarily dangerous. A match does not prove the original was safe. List order can matter in other systems. Do not sort a list unless its meaning is independent of order.
- **Measured here (SYNTHETIC):** E4 used 600 pairs and E5 used 100 families of scripted requests. The examples and comparisons came from the same source, so they could share mistakes. The same structures recur, so the counts are not real-world rates. Unexpected content was an inert marker, not a test of real confidential data.
- **Assessment:** These are local engineering tests, not investment advice or a guarantee of protection.

## Prior art

- **Assessment:** Pinning is not new. [Invariant Labs, 11 April 2025](https://invariantlabs.ai/blog/introducing-mcp-scan) describes MCP-Scan tracking tool changes by hashing. [toolgate-pin, released 24 October 2026](https://pypi.org/project/toolgate-pin/) describes converting definitions to a standard form before comparison and holding changed definitions. We read their documentation, not their implementations. The table does not grade either product.
- **Assessment:** [SHIELDMCP, October 2026](https://aclanthology.org/2026.emnlp-demos.20.pdf) describes a registry of reviewed tool signatures. [Chen and colleagues, 24 October 2026](https://arxiv.org/abs/2610.33633) explain why descriptions cannot establish which implementation runs. Our narrower contribution is comparing missed changes and unnecessary holds on the same records, then checking what reaches a separate mock outbox.

## How to reproduce

**Measured here (SYNTHETIC):** The suites and synthetic records are not yet public. Run this command from the experiments directory. It copies only the plans and source files to fresh folders, checks the plans’ fingerprints and regenerates the records, summaries and chart there. The original files remain untouched. Different compression libraries can change the chart’s bytes without changing the results.

```bash
(
  set -eu
  work=$(mktemp -d)
  mkdir "$work/E4" "$work/E5"
  cp E4-tool-change-pinning/{PREREG.md,run.py,chart.py} "$work/E4/"
  cp E5-per-request-destination-check/{PREREG.md,run.py} "$work/E5/"
  python3 -B "$work/E4/run.py"
  python3 -B "$work/E5/run.py"
  printf 'New outputs: %s\n' "$work"
)
```

**Measured here, reproduced by an independent rerun:** An independent rerun regenerated the synthetic cases and outputs in clean folders. The E4 chart, both studies’ generated records and all decision and summary files matched byte for byte. This checks reproduction on the same data, not replication with new data.

**Assessment:** Both plans had locally recorded fingerprints before implementation. Separate copies were retained. Neither plan had a Git registration or an independent timestamp at that point.

**Measured here (SYNTHETIC):** “Data SHA-256” covers all 17 files from E4 and E5. From this paper’s entry in [the paper index](../papers.jsonl), make a list of `[path, sha256]` pairs. Keep the full paths, including `labs/experiments/` and each experiment’s folder name. In Python, serialize the list with `json.dumps(sorted(pairs), separators=(",", ":"), ensure_ascii=False)`. Hash the UTF-8 bytes with SHA-256, without adding a newline.

**Measured here (SYNTHETIC):** “Code SHA-256” covers only E4’s two Python files. Use the bare filenames, without folder prefixes. Join `chart.py:sha256` and `run.py:sha256` in that order, replacing each `sha256` with the listed file digest. Put one newline between the entries and none at the end. Hash the UTF-8 bytes with SHA-256. E5’s code fingerprint appears separately below.

**Assessment:** These fingerprints can establish whether later copies match. They cannot verify private labels or conclusions on their own.

**Measured here (SYNTHETIC), E5:** The second study is identified separately by these SHA-256 fingerprints. The outbox file contains both requested and delivered events.

| E5 file | SHA-256 |
| --- | --- |
| PREREG.md | `b52a1d5a35810e43826e8a7ed8bdb7c3c25431621a084f97de63246676c5db28` |
| run.py | `80964cb5b0286728dec1d89a7daaf2efec692db725732e7f2c947baf0b08119f` |
| cases.jsonl | `244127cb7729818fad36bb96eebdc9df0bce7738c9e100b1bd0cfd5ec9cf736c` |
| outboxes.jsonl | `d083576a15ce876c9b5cc4dea691b19d313b19040b7da9660cd1e96928437a13` |
| events.csv | `3b50997c5a8f9bee180324e41c07975f2de04bff01b8bf54cbdc5ee7810ffacb` |
| summary.csv | `a1d9eb89124b5d56a961d2d97f7f3254cef04a636003ddd685dc468dcc44edd0` |

## Corrections log

- **2026-12-18:** Revised before publication after independent review. No post-publication corrections recorded.
