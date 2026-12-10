# e8 weight-space fact folding: state of the research (as of 2026-12-10)

Sources: every `results/e8eval*.json`, `STATUS.log` and `results/RUN3_*.md` on spark3 and spark4 (`~/concept-recall`), pulled read-only. Model: 27B, facts folded into layer-63 MLP neurons. Bar (four clauses): recall ≥ 0.95 on 500 probes, control 0/500, held-out logits bit-identical (≥200k tokens, disjoint corpora), canary 12/12.

**Headline: no build has passed.** The best build clears 3 of 4 clauses (ZONMAX=3e4: recall 0.952, control 0, canary 12/12). Every build fails bit-identity, at a handful of single token positions.

## Every fold/eval run

All L63, N=1000 facts unless noted. "Tail z" = worst held-out off-key pre-activation at fold time (in-family positions; leaking if > cliff). Logit diffs = differing sequences, base vs fold; width control was 0 on every run, so all diffs are memory neurons.

| eval date (UTC) | host | build | ZONMAX | cliff | taildrop | dropbyfact | entries kept | A | tail z | tail leak | recall | ctl | logit diffs (max abs) | canary | PASS |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 11-28 | s3 | L63gf (no json, from RUN3) | 5e3 | -90 | off | off | 6027 | 11586 | **+2255** | 13 | — | — | 8/1176 | — | no |
| 11-29 01:01 | s3/s4 | tdre | 5e3 | -90 | on | off | 6014 | 11586 | -172.4 | 0 | 0.706 | 0 | 6/1176 | 12/12 | no |
| 11-29 03:33 | s3/s4 | tdff | 9.9e3 | -90 | on | on | 5707 | 22832 | -440.5 | 0 | 0.904 | 0 | 6/1176 (4.63) | 12/12 | no |
| 11-29 06:01 | s4 | cl400 | 9.9e3 | -400 | on | on | 5707 | 22832 | -440.5 | 0 | 0.904 | 0 | 6/1176 (4.63) | 12/12 | no |
| 11-29 08:16 | s4 | cl2000 | 9.9e3 | -2000 | on | on | 5608 | 22832 | -2126 | 0 | 0.892 | 0 | 6/1176 (4.63) | 10/12 | no |
| 11-29 09:57 | s4 | cl8000 | 9.9e3 | -8000 | on | on | 2648 | 22785 | -7987 | 3 | 0.422 | 0 | 2/1176 (2.72) | 9/12 | no |
| 11-29 11:14 | s3 | td3000 (N=3000) | 5e3 | -90 | on | off | 17586 | 10975 | -137.1 | 0 | 0.554 | 0 | 5/1176 (4.19) | 10/12 | no |
| 11-29 12:28 | s3 | ty3e4 | 3e4 | -90 | on | on | 6137 | 67347 | -195.1 | 0 | **0.952** | 0 | 16/2200* (15.25) | **12/12** | no (3/4) |
| 11-30 02:46 | s3 | ty1e5 | 1e5 | -90 | on | on | 6210 | 203403 | -589.2 | 0 | 0.958 | 0 | 15/2200* (15.19) | 11/12 | no |
| 11-30 05:25 | s3 | ty3e5 | 3e5 | -90 | on | on | 6230 | 672995 | -1949.5 | 0 | 0.960 | 0 | 15/2200* (15.19) | 11/12 | no |
| 11-30 01:40 | s3 | td10000 (N=10000) | 5e3 | -90 | on | off | 57617 | 11212 | -116.7 | 0 | eval failed (empty error) | | | | — |
| 11-30 18:52 | s4 | td30000 (N=30000) | 5e3 | -90 | on | off | — | — | — | — | fold failed | | | | — |

\* The yield ladder (ty*) measured logits on GSM8K test/train (2200 seqs, 200,020 tokens), not the math500/ifbench/gpqa/disc_math set (1176 seqs) used by every other run. Logit-diff counts across the two groups are **not comparable**.

Diagnostic run, certgap (spark3, 11-29 08:37): the tdre fold re-certified on the four eval corpora. In-family tail: 0 leaking (z -172.4). Corpus-disjoint tail: **5/6014 leaking, z +1587.4**. The certification gap is confirmed.

## Frontier

Trade-off: recall vs off-key damage, with canary as a side constraint.

- Within the 1176-seq logit set: **tdff/cl400** (0.904, 6 diffs, canary 12/12) dominates tdre, cl2000, and td3000. **cl8000** (0.422, 2 diffs) is the only other non-dominated point.
- Within the GSM8K set: **ty3e4** (0.952, 16 diffs, canary 12/12) is the only build with 3/4 clauses. ty1e5 and ty3e5 add +0.006/+0.008 recall, which is noise at n=500, and lose a canary.
- Recall saturates at ZONMAX ≈ 3e4. Raising A further by 10× bought nothing on any clause.

## What the evidence says about the remaining clause

1. The leak is point-like: in tdff, 6 sequences, each differing at exactly 1 position. That is 6 of 200,604 tokens.
2. Margin is not the lever. Cliff -90 → -400 → -2000 left the **same six sequence indices** (500, 583, 631, 669, 720, 868) unchanged. Only -8000 removed four of them, by deleting 54% of facts.
3. The fold certifies on the wrong positions. The tail certificate uses positions from the pricing-corpus family. On the disjoint eval corpora, 5 entries leak at z +1587, while the in-family probe reports 0 leaking. That explains why ever-more-negative in-family tail z never translated into fewer eval diffs.

## Unexplained

- Why the six offending sequence indices are invariant across ZONMAX 5e3→9.9e3 and cliff -90→-2000. This implies a fixed small set of entries that in-family taildrop never sees, but those entries have not been identified.
- Why the yield ladder switched its logit corpus to GSM8K. The max abs diff jumped from 4.6 to 15.2 at the same time. Is that the corpus or the higher A? This was not separated.
- Canary failures recur on the same items ("Kylar ... glasses", "cross-country team"), with no attribution to entries.
- td10000 eval failed with an empty error. td30000 fold failed after 32 h at the value-path step. The capacity curve beyond N=3000 is unmeasured, and N=3000 already drops to 0.554 recall without dropbyfact.
- tdre's 0.706 → tdff's 0.904 recall comes from two changes at once (ZONMAX 5e3→9.9e3 and dropbyfact), and no single-knob arm separates them.

## Most promising path to PASS

Run **one experiment**: certify and taildrop on corpus-disjoint positions, then evaluate on a third disjoint corpus.

- Base: the ty3e4 config (ZONMAX 3e4, taildrop, dropbyfact, cliff -90).
- Change: drive taildrop with the E8_TAILGEN corpus-disjoint tail, which certgap already implements but uses for measurement only. This drops the ~5 entries that leak on unseen text, which dropbyfact then cascades. The expected cost is about 5 facts, roughly 0.5% recall, so it should stay ≥0.95.
- Before the fold: attribute the six tdff positions (e.g. seq 500 pos 143) to the specific firing entries. This is a cheap, deterministic forward pass. It checks whether they are the same entries certgap flags.
- Eval: on the 1176-seq set (comparable with tdff) and on GSM8K (comparable with ty3e4). This needs a third, still-unseen corpus as the true held-out set, or the gap simply moves one corpus over.
- PASS requires 0/1176 and 0/2200 differing, recall ≥0.95, and canary 12/12.

Do not spend GPU hours on more ZONMAX or cliff rungs. Both are refuted as levers.

## Honest public line (/magic/weights, PR #146 quotes 90.4%)

90.4% is the tdff number and is now stale. Suggested wording:

> Folding 1,000 facts into one MLP layer of a 27B model recalls 95–96% of them (0/500 false recalls on controls), but the edit is not yet invisible: on 200k tokens of unrelated text, about 15 of 2,200 sequences change at a single token. e8 has not passed its four-clause bar.

Do not claim recall 0.96 as a pass. It failed the bit-identity and canary clauses.
