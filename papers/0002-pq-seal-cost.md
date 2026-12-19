---
number: 0002
title: An ML-DSA-65 approval seal is fast to check but, as text, too big for one QR code or one push message
date: 2026-12-18
authors: JQ Freeman Labs
status: finding
summary: Measured here, reproduced by an independent rerun: on a cloud server, not a phone, checking a post-quantum (ML-DSA-65) approval seal on its own took a median 46 µs, and a full approval check took a median 114 µs against 73 µs for an HMAC seal. The cost is size. Our 3,318-byte ML-DSA-65 test seal fits no single QR code, and as 4,424 base64url characters it takes our compact push message over Apple's and Firebase's 4,096-byte limit. The smaller ML-DSA-44 seal fits in some cases. We did not test phones, camera scans or real push delivery.
experiment_folder: labs/experiments/E1-pq-seal-cost
data_hash: 9e3ee6bc47617f2026ef6968d9fea92538300dd68b52a9c065181bda5b5cb05e
code_hash: d391b4b4d7cca1ca598026bc34e9a356aceceb4d57167570b88d49ba91e1937f
figure: results/e1_chart.png
figure_caption: Figure 1. Measured here, on a cloud server CPU, not a phone. Top: approval seal size as base64url text against the largest single QR code and the 4,096-byte push limit. Bottom: one full approval check. The bars stack the median of each stage (JSON, signature check, database transaction); the label on each bar is the separately measured median total, so the stages need not add up to it exactly.
sample: false
prior_work_label: KNOWN IDEA, NEW MEASUREMENT
---

## Method

**Assessment:** Gatekeeper is our local lab tool, not a live service, that holds a payment until a person approves it on a phone. Its earlier versions sealed each approval with HMAC, a shared-secret code. Anyone who can check an HMAC seal can also forge one. The fix is a signature, ideally one that resists future quantum computers, such as ML-DSA, the standard NIST published as [FIPS 204 on 13 August 2024](https://csrc.nist.gov/pubs/fips/204/final). We asked what that move costs in bytes and in time. Gatekeeper v3 adopted Dual seals (Ed25519 plus ML-DSA-65) on the same day, 18 December 2026; this experiment did not test that code.

**Measured here:** On 18 December 2026 we compared six seals: HMAC (Gatekeeper's previous seal), Ed25519 (a common classical signature), ML-DSA at three strength levels (44, 65 and 87), and "Dual", which is Ed25519 and ML-DSA-65 together. Each seal uses our own simple format: 1 byte naming the scheme, 8 bytes naming the key and then the signature. This is not Gatekeeper's actual seal format. All keys were invented for the test, created in memory and never saved.

**Measured here:** We timed seal checks in two ways: each operation on its own ("isolated"), and as one step inside the full approval check. Each was run 2,000 times after 200 warm-up runs, and we report the median (the typical case) and the p99 (the slowest 1 in 100). A full approval check had three steps: write the payment details in a fixed JSON form, check the seal, then record the approval in one SQLite database transaction (read the running total, hash the payment details, write the approval, update the total and commit). The database used SQLite's `synchronous=FULL` setting, which asks the disk to confirm each commit; the setting does not prove the data reached permanent storage.

**Measured here:** For QR codes, we looked up the smallest code that holds each seal in the standard capacity table, as restated by [Thonky (last updated 7 August 2022)](https://www.thonky.com/qr-code-tutorial/character-capacities). We then generated each code that should fit, decoded it from the image and compared it byte for byte. For push notifications, we built our own compact message carrying the seal as base64url text (compact, not a proven minimum) and compared it to the published limits.

**Assessment:** The machine was a cloud virtual server reporting four logical CPUs (Intel Xeon at 2.90 GHz); we did not check how many physical cores those are. It ran Python 3.14.8 and the `cryptography` 51.0.1 library, which bundles OpenSSL 4.1.1. It is not a phone.

## Results

**Measured here, reproduced by an independent rerun:** Seal sizes in bytes. Base64url is the text form that a QR code or push message would carry.

| Seal | Signature | Public key | Seal | Seal as base64url text |
| --- | --- | --- | --- | --- |
| HMAC (previous) | 32 | none (shared secret) | 41 | 55 |
| Ed25519 | 64 | 32 | 73 | 98 |
| ML-DSA-44 | 2,420 | 1,312 | 2,429 | 3,239 |
| ML-DSA-65 | 3,309 | 1,952 | 3,318 | 4,424 |
| ML-DSA-87 | 4,627 | 2,592 | 4,636 | 6,182 |
| Dual (Ed25519 + ML-DSA-65) | 3,373 | 1,984 | 3,382 | 4,510 |

**Measured here, reproduced by an independent rerun:** Time for one full approval check, as a median in microseconds (µs, millionths of a second), with SQLite's `synchronous=FULL` setting.

| Seal | Check seal | Database transaction | Whole check | Whole check, slowest 1 in 100 |
| --- | --- | --- | --- | --- |
| HMAC (previous) | 3.1 | 61.3 | 72.7 | 214.1 |
| Ed25519 | 114.0 | 63.0 | 184.0 | 370.7 |
| ML-DSA-44 | 35.3 | 59.3 | 101.9 | 564.5 |
| ML-DSA-65 | 50.1 | 56.4 | 114.1 | 304.4 |
| ML-DSA-87 | 74.6 | 64.3 | 146.7 | 795.0 |
| Dual | 166.6 | 85.6 | 261.9 | 434.5 |

**Measured here:** Every scheme's whole check stayed under 1 millisecond even at p99. The worst was 795 µs, for ML-DSA-87. Across two retained repeats, the largest change in isolated seal-check medians relative to the main isolated run was 2.52% (rounded). In the full approval check, seal-check medians moved by up to 9.48% (HMAC, 3.06 to 2.77 µs) and whole-check medians by up to 9.68%. Signing, which in use would happen on the approver's phone but was timed here on the server, had a long tail: ML-DSA-65 took a median 181 µs and 880 µs at p99. This is expected, because ML-DSA signing retries a random number of times.

**Measured here:** Before measuring we had said that a p99 above 10 ms would matter, and no check came close. **Assessment:** That is not the full registered null. The plan (`PREREG.md`) counts a result as null only if prediction P1 (all seal-check medians under 1 ms) and P2 (below) both hold, and P2 failed. The frozen `RESULTS.md` uses "null" as shorthand for the 10 ms time threshold alone.

**Measured here:** Checked in isolation, an Ed25519 seal (median 109 µs) was slower than any ML-DSA seal (isolated medians 31 to 70 µs). The table above shows the same ordering inside the full approval check. We did not expect this. A separate test with the machine's own OpenSSL 3.5.5 (`openssl speed`) agreed, at about 107 µs per Ed25519 check. So in Dual, the classical half costs more than the post-quantum half.

**Measured here:** That same separate test also showed how much the software build matters. The system OpenSSL 3.5.5 checked ML-DSA-65 seals in about 199 µs each, roughly four times slower than the 46 µs isolated median from the OpenSSL 4.1.1 bundled in `cryptography`. The `openssl speed` tool reports averages rather than medians, so this comparison is rough. **Assessment:** These speed rankings belong to these builds on this processor, not to the algorithms in general. We did not investigate why.

**Measured here:** One of our four advance predictions failed. We predicted that the database transaction would take longer than the seal check for every scheme, so that disk, not cryptography, would dominate. That held for HMAC, ML-DSA-44 and ML-DSA-65, though only narrowly for ML-DSA-65 (56.4 µs for the database against 50.1 µs for the check), so a slightly faster disk would flip it. It failed for Ed25519, ML-DSA-87 and Dual, where checking the seal took longer. The other three predictions held: all seal-check medians were under 1 ms, and the QR and push predictions below both held.

**Measured here:** QR codes. The largest standard QR code (version 40) holds 2,953 bytes at the lowest error-correction level (L) and 2,331 at the usual medium level (M). The ML-DSA-65, ML-DSA-87 and Dual seals fit no single code at any level, in any of the three encodings we tried. ML-DSA-44 fits only at level L, in a version 36 code as raw bytes or a version 37 code as Base45 text. Every one of the 26 codes the table said would fit was generated, decoded and matched byte for byte. The table never disagreed with the generated code.

**Measured here:** Animated QR codes split the seal across frames shown one after another. ML-DSA-65 would need 34 frames at the 100-byte default of the [ngraveio bc-ur library](https://github.com/ngraveio/bc-ur/blob/main/README.md). At [ERA Wallet's stated "about 180 bytes per frame, a new frame every 125 ms"](https://guide.era-wallet.com/10-dev-qr-protocol.html), it needs 19 frames, about 2.4 seconds per pass. [NGRAVE recommends 200 characters per frame every 150 ms](https://github.com/ngraveio/Research/blob/main/papers/nbcr-2023-002-multi-layer-sync.md); assuming each frame carries 200 raw bytes, it needs 17 frames, about 2.6 seconds. All frame counts divide the 3,318 raw bytes by the bytes per frame. These are lower bounds, because we did not count the headers and extra frames that real animated-QR formats add.

**Measured here:** Push messages. Apple states that "the maximum payload size is 4 KB (4096 bytes)" ([Apple Developer](https://developer.apple.com/documentation/usernotifications/generating-a-remote-notification)), and Firebase states that the "Maximum payload for both message types is 4096 bytes" ([Firebase](https://firebase.google.com/docs/cloud-messaging/customize-messages/set-message-type)). We read both pages on 18 December 2026. The raw ML-DSA-65 seal (3,318 bytes) is under 4,096 bytes; the message carries it as 4,424 base64url characters. Our compact Apple message carrying it was 4,492 bytes, and for Dual it was 4,578 bytes; both are over the limit. ML-DSA-44 fits at 3,307 bytes, but not if the message must also carry the signer's public key (5,065 bytes). **Assessment:** These sizes are for our simple seal format. Gatekeeper's actual Dual seal is 4,572 characters (found in independent review and rechecked by us), so on its own it is already over the push limit.

**Assessment:** At the median, a post-quantum seal costs little time on this server, but it changes how the approval has to travel. A practical design would put only a short reference, such as a fingerprint of the payment plus a request number (under 200 bytes), in the QR code or push message. The phone would then send the full signature to Gatekeeper over an ordinary encrypted web connection, with public keys exchanged once during setup. Because speed differed about fourfold between two builds of the same algorithm, the library version should be fixed and recorded.

## What this does not show

- **Measured here:** All timings come from one cloud virtual server, one process at a time, on 18 December 2026; we did not check what else the server was running. Three full runs were retained: the final one and two repeats. This was not a phone, and we did not measure phone signing. For context only, ERA Wallet reports ML-DSA-65 on its hardware wallet at "19.3 ms expected" to sign ([ERA Wallet, 16 December 2026](https://blog.era-wallet.com/post-quantum-signatures-hardware-wallet/)). That is their figure, which we have not checked (**Unverified**).
- **Assessment:** The disk numbers are probably optimistic. A raw 4 KiB write with a disk flush took a median of only 37 µs on this machine. We did not check whether the data truly reached permanent storage (**Unverified**). On a laptop or phone the database transaction is likely to cost more, which would make the disk a larger share of each check. The conclusion that the seal costs little time does not depend on this, because every seal-check median was under 0.2 ms. Individual checks were sometimes slower: Dual's isolated check had a p95 of 240.65 µs, a p99 of 322.99 µs and a maximum of 383.84 µs, all still under 1 ms.
- **Measured here:** QR codes were decoded from clean images on the computer, not through a camera. A version 36 code decoding here says nothing about whether a phone can read it from a screen.
- **Assessment:** We sent no real push notifications, because that would have needed Apple or Firebase accounts. Firebase does not say exactly how it counts bytes, so we used the length of compact JSON text (**Unverified** as Firebase's rule).
- **Assessment:** The seal format is our own simple one, not Gatekeeper's. We did not test Gatekeeper's signed message frame or its ML-DSA context setting. Dual uses two separate signatures, not the format in the [IETF composite-signature draft (22 August 2025)](https://datatracker.ietf.org/doc/draft-prabel-jose-pq-composite-sigs/04/), which differs by a few bytes. We did not test other post-quantum schemes such as SLH-DSA or Falcon, concurrency, or battery use.
- **Assessment:** We added two checks after the first full run: the disk-flush test and the `openssl speed` comparison. They are exploratory and listed as dated deviations in the plan. Three early result runs were overwritten while these were added; their logged whole-check times were within about 20% of the final run.

## Prior art

- **Unverified external results:** The size problem is well known. [Affinidi (7 October 2026)](https://www.affinidi.com/blog/post-quantum-verifiable-credentials-deep-dive/) writes that an ML-DSA-44 signature "eats ~82% of a QR code's byte budget". The [pqqr project (5 December 2026)](https://github.com/cB-Sigma/pqqr) says such a code "does not fit at the usual error-correction level, and barely fits at the lowest one". [Unmitigated Risk (14 March 2026)](https://unmitigatedrisk.com/2026/03/signed-auditable-offline-tolerant-pq-secure-qr-codes/) moves the signature out of the QR code entirely. A [paper in JSAN (9 December 2026)](https://www.mdpi.com/2224-2708/15/6/96) puts only a token ID in the code. Post-quantum signing over QR codes already ships in the [Quantus command-line wallet (page dated 10 September 2026)](https://crates.io/crates/quantus-cli/2.2.2).
- **Assessment:** The Unmitigated Risk post gives about 1,273 bytes for a version 40 code at medium error correction. The standard table gives 2,331 bytes at medium, and 1,273 is the high-level figure. This does not change that post's conclusion.
- **Assessment:** Searching the open web on 18 December 2026, we found no published comparison of post-quantum approval seals with the 4,096-byte push limits, and no breakdown of an approval check into its steps. We did not search paywalled venues, so we make no claim to be first. Our contribution is modest: reproducible numbers for a simple seal format, not for Gatekeeper's own.

## How to reproduce

**Assessment:** First install the dependencies. This step can need network access. The run recorded `cryptography` 51.0.1 (bundling OpenSSL 4.1.1), segno 1.6.6 and zxing-cpp 3.2.2. The chart also needs matplotlib and the QR decoding needs Pillow; their versions were not recorded in the results (matplotlib 3.11.2 and Pillow 13.0.0 were installed on our machine on 19 December 2026).

```bash
pip install cryptography==51.0.1 segno==1.6.6 zxing-cpp==3.2.2 matplotlib Pillow
```

**Measured here:** Then, offline, in a scratch copy of the experiment folder, run the command below. It regenerates the tables, the chart and the CSV and JSON summary files in `results/` in about two minutes, with no network calls. It does not regenerate the saved logs. The timing files hold summaries only; per-iteration timings were never saved.

```bash
python3 -B run.py
```

**Assessment:** Timings will differ on other machines, so compare orderings and shares rather than exact microseconds. Sizes, QR fits and push sizes should match exactly.

**Measured here, reproduced by an independent rerun:** In an independent check, someone who did not write the code reran the command on a clean copy of the same kind of cloud server. The size, QR and push files were byte-identical, all 26 QR codes decoded, the isolated seal-check medians given as examples in their report were within about 1% (ML-DSA-65 46.8 against 46.45 µs, Dual 155.7 against 154.40 µs), Ed25519 was again the slowest single signature to check, and the failed prediction failed in the same rows. The check first asked for changes; after they were made, it was repeated and cleared the paper. This reproduces the same experiment; it is not an independent replication on different hardware. The checks were not fully independent: some shared an underlying model family and all ran on one machine.

**Assessment:** The plan (`PREREG.md`) was kept locally, not recorded in version control, so it has no trustworthy timestamp. The earliest independent copy was taken at 02:13:28 UTC, about two minutes after the first quick test run, so it cannot prove the plan came before every measurement. Compared with that copy, only the registration-time line and the dated deviations section have changed; the method, predictions and null criteria have not. We recommend recording a plan in version control before the first measurement.

**Unverified author statements:** We wrote the predictions and null criteria before seeing any results, and changed no threshold after seeing them.

**Assessment:** Readers can recompute the published fingerprints from the file list in [the paper index](../papers.jsonl), using the same method as paper 0001. The code fingerprint covers only `run.py`.

## Corrections log

- **2026-12-18:** Initial paper. Before publication, after independent review: Gatekeeper's HMAC seal is now described as previous, because v3 uses Dual; the claim to measure Gatekeeper's exact seal format was removed and its real length noted; "run once" was corrected; and the IETF draft date was corrected in the results file. No post-publication corrections recorded.
- **2026-12-19:** Before publication, after independent review: the size claims were scoped to ML-DSA-65 and its base64url text form; time claims were limited to medians, with Dual's p95, p99 and maximum given; the registered null was separated from the 10 ms time threshold; repeat deviations were given exactly; the database stage was described as a whole transaction; the CPU was described as four logical CPUs; and the reproduce steps now separate installation from the offline run.
