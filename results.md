# Measured results by round

Sanitized public version. All rounds ran on 2026-12-11 (Taipei time) unless noted. Local model: Qwen3.5-4B served by llama.cpp on an 8GB M3 Mac. "Premium model" = the expensive cloud model.

**How cost is counted.** Local and free models count as 0. The premium side is estimated as output tokens × 5 + input tokens (sometimes from character counts, which are not tokens). **a/b** = premium cost of specifying and checking the delegated work ÷ premium cost of doing the whole job itself. **Target ≤ 20%.**

## Overview

| Round | Task | Premium-side cost vs doing it itself | Saved? |
|---|---|---|---|
| 1 | Translate a widget into 3 languages + related code changes | not recorded | — |
| 2 | New feature, local model executes 10 small specs | not quantified | Planning stayed with the premium model |
| 5-clone | 5 small tasks on 5 parallel local channels | checking ≈ 68%; whole route ≈ 2.8x (≈ 1.9x excl. reusable scripts) | No |
| 3 | Batch UI-string translation, 148 strings (206 places), zh → en/ja | a/b ≈ 105–150% | No |
| 4 | Code template refactor, 62 code lines | a/b ≈ 170% (≈ 100% if scripts free) | No |

Yixuan's estimate, written before rounds 2 and the 5-clone round produced results: once the system is stable, paid tokens can drop to roughly 30–40% of the original. So far no round has saved premium-side cost. Whether the estimate is off, or the right task type hasn't been tested yet, isn't settled.

## Round 1

- 30 calls, all valid JSON.
- Translation, 8 strings: 5 passed first try, 3 after one redo.
- Code changes, 21 edits: 5 first try, 13 one redo, 1 two redos, 2 written by hand.
- About 88% of the final code text was local, but only about 30–40% of the actual work, because the prompts were very detailed.

## Round 2: new feature

- 20 local calls, all valid JSON.
- Local planning of the feature: direction only half right; following it would have broken things. Reviewing the plan cost about as much as the premium model planning it.
- Premium model wrote 10 small specs; all 10 passed checks (3 first try, 5 one redo, 2 two redos); 0 hand-written. Errors were almost all type details, no logic errors in the specs, plus 1 semantic error the compiler couldn't catch.
- About 55% of the final code by characters was local, but specs (7,072 characters) were longer than the code written (3,417), so the real local share of work was about 20–25%.

## 5-clone round: 5 parallel local channels, small tasks

| Item | Result |
|---|---|
| Acceptance | 1 first try, 3 one redo, 1 two redos, 0 hand-written; no rejected output applied |
| Parallel speed | 2.6–2.9x on the surface; about 1.5x real, because each channel slows down when all run together |
| Clone self-reports | 3 of 10 false or exaggerated; confidence "high" on all, including rejected ones |
| Local summary report | 12 of 18 statements correct (≈ 67%): 0 errors, 4 omissions, 2 exaggerations; hid that 4 of 5 tasks were rejected |
| Checking cost | ≈ 68% of the premium model doing it itself (target 20%) |
| Whole route | ≈ 2.8x; ≈ 1.9x excluding reusable scripts |
| Spec vs code | specs 5,044 characters, final code 3,425 |
| Prep pack | 88% accurate (locations 96%, constraints 70%); inflated reading 2.5x on small tasks |

## Round 3: batch UI-string translation (zh → en/ja)

- 148 unique strings at 206 places; 188 local calls; 593 s wall clock (4 parallel slots).
- Spec (system prompt + glossary) ≈ 500 tokens; output 3,192 tokens (≈ 6x).
- Each input: the string + 5 surrounding lines of code + relevant glossary + existing translations where available.
- Automatic checks: JSON, no CJK in English, Japanese script present, printf codes / numbers / ASCII words / spacing / brackets / ellipsis preserved, glossary, match existing translations, length cap. One retry with the error text attached.

| Item | Value |
|---|---|
| Passed automatic checks, first try | 108 / 148 (73%) |
| Retried | 40 (27%), 24 passed after retry |
| Passed automatic checks, total | 132 / 148 (89%) |
| "Can't do" | 16 / 148 (11%), 6 of them false rejections by our own check rules |
| Rejected on premium review after passing checks | **72 / 132 (55%)** |
| ...wrong meaning or app convention | 43 |
| ...style only | 29 |
| Final table from local output | 60 / 148 (41%) |
| Final table written by the premium model | 88 / 148 (59%) |

Typical errors the automatic checks missed: 空手 rendered as karate in Japanese; one-character chart tags 目/損 rendered as Eye/Loss; Japanese output written in Chinese; single-character words translated with the wrong sense; app-specific command wording not followed.

Premium-side effort (weighted):

| | Weighted |
|---|---|
| (a) Delegation-specific: spec + checks, review + rewriting, reading results and context | ≈ 23.5k |
| (b) Doing the translation itself | ≈ 15.5–22.5k |

**a/b ≈ 105–150%** (translation part only); including shared parts ≈ 100–115%. Target 20%.

## Round 4: code template refactor

Division: the premium model wrote 57 full-sentence templates in zh/en/ja (about 1.8k output) and a table of which template goes at each code location; scripts generated the tables and applied whole lines; the local model rewrote 62 code lines from string concatenation into printf-style template calls. Input to the local model: template alias + format-code types + ≤ 5 lines of code; output JSON, `anyOf` {ok / cannot}.

Mechanical checks: JSON; template key and argument count; no leftover source-language text outside templates; bracket balance; compile of the whole file with format warnings as errors; a test that all 57 templates have consistent format codes across 3 languages and format correctly; format-warning checks on 171 printf calls.

| | Pass 1 | Pass 2 (only the 19 failures, with type/shape hints) |
|---|---|---|
| Locations | 62 | 19 |
| Calls | 89 | 23 |
| Wall clock | 472 s | 129 s (plus ≈ 14 min waiting for the local server) |
| Prompt / completion tokens | 44,803 / 5,274 | 12,145 / 1,286 |
| Passed checks | 43 (69%); 31 first try | 16; 15 first try |
| "Can't do" | 19 (31%) | 3 → written by hand |

**Local output in the final result: 59 / 62 (95%), but 19 needed hints first.**

Pass-1 failure causes (19): variable type unclear 9; sentence spanning a two-line ternary or initializer list 6; ternary branch logic 4 (full-width spaces were fixed by key aliases).

**After all compile and format checks passed, the premium model found 5 semantic errors in the diff (5 / 62 = 8%):** 2 lines appended a suffix twice; 3 swapped or stacked the branches of a ternary so an empty-string branch printed the wrong text.

Premium-side effort (weighted):

| | Weighted |
|---|---|
| (a) Delegation route, everything counted | ≈ 49k |
| (b) All done by the premium model | ≈ 29k |
| (a′) Reusable scripts treated as one-time cost | ≈ 28.5k |

**a/b ≈ 170%; ≈ 100% if scripts are free.** Target 20%.

## Abstain baseline (prompt only, no fine-tuning)

Output schema: `anyOf` [task schema, `{"status":"cannot","reason":"..."}`]. B0 = original prompt + single schema. B1 = original prompt + abstain rule + `anyOf`.

Held-out, 23 items (13 should be answered; 10 should be refused: 9 synthetic broken inputs + 1 real):

| | Correct | False answer | Abstained | Abstained on items it should answer | Should-refuse items: refused / answered |
|---|---|---|---|---|---|
| B0 | 6 / 23 | 17 / 23 (74%) | 0 | 0 | 0 / 10 |
| B1 | 4 / 23 | 12 / 23 (52%) | 7 (30%) | 3 | 4 / 6 (1 more tried to refuse but produced invalid JSON) |

B1 refused only obvious problems: design questions 2/2, removed code snippet 2/2; missing glossary 0/2, truncated spec 0/2, missing source text 0/1, real prep-pack item 0/1.

40 translation items (20 previously wrong in meaning, 8 style, 8 good, 4 previously "can't do"):

| | B0 (first output in the original batch) | B1 |
|---|---|---|
| Abstained | 0 | **0 / 40** |
| Failed format checks | 12 | 12 |
| Passed format checks but wrong meaning | 15 / 28 (54%) | 13 / 28 (46%) |
| Right format and meaning | 13 / 40 (33%) | 15 / 40 (38%) |
| Of the 20 previously wrong in meaning, still wrong | — | 16 / 20 (7 with the identical wrong answer) |

Caveats: n = 23 and 40, so small differences are noise. Two held-out checks were stricter than intended, so "correct" counts are low; both conditions used the same checks. Meaning judgments were made by hand and were lenient toward the model, so the wrong-meaning rate is, if anything, underestimated. No few-shot abstain-example baseline has been tried yet.

## Dataset for LoRA abstain training

| | Rows |
|---|---|
| Earlier real calls | 66 |
| Batch translation calls | 188 |
| Total | 254 (accept 248, cannot 6) |
| Target for a useful v1 | ≥ 500 (real ≥ 150), 25–35% refusals |

Not trained yet.

## Conditions for delegation to pay

1. The check can prove "correct" (compile + tests, existing data, round-trip), not just "well-formed".
2. Each unit of output is much larger than the cost of reviewing it: a whole function or file, not a line.
3. No project context is needed to get it right.
4. The prep pack attaches types and declarations by script.
5. Checks include a structural comparison that everything except the replacement is unchanged.
6. Scripts are reusable.

## Premium-model cost by stage (rounds 3 and 4)

The premium model's tokens were not logged per stage, so these numbers are **reconstructed from the artifacts**: output = the size of the scripts, specs, templates and review notes it wrote; input = the size of the files, packs and diffs it read. Same rough token estimate as earlier rounds (a CJK character ≈ 1 token, other characters ÷ 3.5); weighted = output × 5 + input. All premium figures here are estimates.

Stages: 1 extract (find untranslated strings, read code, build prep packs and context); 2 translate; 3 replace / write back (locations across files, wrap in `tr()`, edit tables, wiring); 4 check (compile, display, tests) plus review.

| Stage | Round 3 output | Round 3 input | Round 3 weighted | **Round 3 share** | Round 4 output | Round 4 input | Round 4 weighted | **Round 4 share** |
|---|---|---|---|---|---|---|---|---|
| 1 Extract | 0.9k | 24k | 28.6k | **46%** | 1.4k | 4.0k | 11.2k | **21%** |
| 2 Translate | 1.6k | 3.0k | 10.8k | **17%** | 0.9k | 1.5k | 5.8k | **11%** |
| 3 Replace / write back | 1.1k | 6.0k | 11.2k | **18%** | 2.6k | 4.9k | 18.0k | **33%** |
| 4 Check + review | 1.3k | 5.5k | 12.1k | **19%** | 3.0k | 4.6k | 19.5k | **36%** |
| Total | 4.9k | 38.5k | 62.8k | 100% | 7.9k | 15.0k | 54.5k | 100% |

Reconciliation: round 3 total 62.8k = delegation-specific 23.5k + shared 39.5k. Round 4 total 54.5k is about 11% above the round-4 record's (a) ≈ 49k (recorded output 6.8k vs 7.9k measured here, from comments and the token estimate); shares differ by ≤ 3 percentage points.

Sensitivity to how input is split between stages:
- Round 3: if the ≈ 30k of code reading all goes to extract → extract 55%, replace 8%; if split 50/50 → extract 31%, replace 32%. Extract stays the largest or tied largest, but how much larger is not stable.
- Round 3, delegation-specific part only (without the shared code reading and scripts): translate 36%, check 64%.
- Round 4: if the ≈ 15k of reading diffs, results and failures all goes to check → extract 15%, replace 28%, check 47%. Check stays the largest.

Local model (Qwen3.5-4B) time and tokens by stage (measured from usage records):

| Stage | Round 3 calls | prompt tok | completion tok | wall clock | Round 4 calls | prompt tok | completion tok | wall clock |
|---|---|---|---|---|---|---|---|---|
| 1 Extract | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 2 Translate | 188 | 52,882 | 3,192 | 593 s | 0 | 0 | 0 | 0 (templates written by the premium model) |
| 3 Replace / write back | 0 (script) | 0 | 0 | 0 | 112 (89 + 23) | 56,948 | 6,560 | 600 s (472 + 129) |
| 4 Check | 0 (scripts + premium model) | 0 | 0 | 0 | 0 (scripts + premium model) | 0 | 0 | 0 |

The local model was called only for translation (round 3) or for replace / write back (round 4); extraction and checking were scripts. Round 4's second pass also waited about 14 min for another job to free the local server; not counted in the 600 s.

Yixuan's three hypotheses:
1. **Extraction is the largest: holds for round 3 (46%, range 31–55%), not for round 4 (21%).** In round 3 the bulk was the input of reading the panel code (≈ 30k), not writing the extraction script (0.9k). Round 4 mostly reused round 3's location list, so extraction shrank.
2. **Replacement is surprisingly expensive: holds for round 4 (33%, second largest), not for round 3 (18%, about the same as translation and checking).** In round 4 the premium model wrote prompts, generation, apply and template-call code for the replacement, and read the 62-line diff; the local model spent all 600 s here. In round 3 replacement was one script wrapping 206 places, and the premium model only wrote the apply script and the lookup header.
3. **Translation is far below the expected 40%: holds for both rounds.** Premium share of translation: 17% (round 3), 11% (round 4); 36% counting only the delegation-specific part. The translation content itself is small: round 3 hand-written translations 0.78k, round 4 templates 0.7k.
- Also: in round 4 the largest stage was **check + review, 36%** (range 36–47%), larger than extraction. This fits mechanical checks not seeing changed branch logic, which needed the premium model to read the diff.

Where the reconstruction is weak:
- Extract input and replace input: the ≈ 30k of code reading was not recorded in parts; the 80/20 split is an assignment (sensitivity above).
- Check input: round 4's ≈ 15k mixed diffs, results and failures and can't be separated.
- The premium model's reasoning tokens (not written to files) are invisible, so **output is underestimated and the shares reflect artifacts only**.
- The extract / replace boundary in round 3 is fuzzy (the lookup header and wiring counted as replace; designing the lookup interface could count as extract).

Next rounds log a `stage` on every call, and log the premium model's own reads and writes one line each (file, size, stage).

## Critique round: cross-critique (A), bulk revise (B), purpose check (C)

Local model: Qwen3.5-4B.

### A. The local model critiques "someone else's" translations

Method: each output from the batch round (188 outputs, including the 148 first answers) was presented as "another translator's work", with the Chinese source, a code snippet and the en/ja output. It was asked only for `{"verdict":"ok"|"problem","issues":[…]}`, not for fixes. Each item ran twice: a strict reviewer prompt at temperature 0.1, and a reworded prompt at temperature 0.7.

- On 188 outputs, at least one run said "problem" for **100%**: correct 60/60, wrong meaning 43/43, style 29/29, format failures 44/44.
- Both runs flagged: wrong meaning 100%, correct 83% (50/60).
- Recall on wrong meaning 100%, but false positives (correct items flagged) 100%. Accuracy 33%, about the base rate of 33% (43 of the 132 format-passing items were wrong in meaning). **The critique did not discriminate.**
- The two runs disagreed on 0/43 wrong-meaning items, 10/60 correct items and 5/29 style items: disagreement was more common on correct items. So disagreement was **not** a signal of "beyond its ability" (on wrong-meaning items it consistently said wrong both times).
- The outputs were its own earlier answers, so every "problem" contradicted its earlier answer, which makes "contradicts itself" the same as "flagged". Internal inconsistency (ok but with issues listed) was only 6–10%.
- False positives were not caused by the prompt pulling in task text: only 11 of 120 flags on correct items cited reasons like "contains Japanese" or format; the rest were nitpicks it made up.
- First-answer subset (148): same picture, at least one run flagged 100%, recall 100%, correct items flagged 52/52, precision (wrong meaning) 27%.

Cost estimate (round-3 weights, output × 5 + input): flagging everything still leaves the premium model reviewing all 132 items one by one. Premium cost with the critique ≈ 25–26k vs round 3's 23.5k; compared with doing it itself (15.5–22.5k), **≈ 113–165%** (round 3: 105–150%), more expensive than without the critique. Reviewing only items flagged by both runs (117/132) saves 11% but misses 5 style errors (0 wrong-meaning errors missed). **The critique flags cannot replace the premium model's item-by-item review.**

### B. Don't look for errors; revise the whole batch

Method: the 148 first answers were split by the critique into two piles: flagged by both runs (132) and the rest (16) ("flagged by at least one run" was 100%, so it couldn't split them). The premium model rewrote each pile in one batch pass, without reasoning item by item, and without seeing the reference translations, labels or rejection reasons. Caveat: there was contamination, because an earlier output had shown it the first ~300 characters of about 12 rejection reasons, and it had worked on this data before.

- Cost: input ≈ 7.9k (≈ 9.5k counting re-reads after truncation), output ≈ 1.7k → **≈ 16.4–18k**. Round 3's "review + fix" was 15.0k: **same order**. Doing it all itself: 15.5–22.5k, **almost the same** (a bulk revise amounts to rewriting everything). With the earlier local-draft spec (8.5k) and the critique script, the whole flow is ≈ 26–29k, more than round 3's 23.5k.
- Quality (against the reference translations plus a manual read of the differences; subjective):
  - 43 wrong-meaning items: **37/43 fixed (86%)**, 6 still wrong. Of the 29 that were wrong in meaning on the first try: 24/29 (83%).
  - 52 correct items: 2 broken (both catchable by the mechanical checks).
  - 27 style errors: 24/27 fixed. All 148: 137/148 (92%) usable in meaning.
  - The mechanical checks as they were still failed 31 items (including false kills by the checker itself, and length), needing another script round.
- Conclusion: Yixuan's hypothesis, "if checking is the default flow anyway, skip finding errors and revise the whole batch", **half holds**. Cost is indeed no higher than item-by-item review (same order), and 86% fixed is better than no review, but 14% of meaning errors remain, and it costs about as much as translating everything itself. At that point the local first draft and the critique are wasted work; writing it directly is better. Saving money is not on this path.

### C. Can the local model, as a supervisor, notice that the goal itself was wrong (an image-processing case)

Test: the local model was given the record of an image-processing case in which the goal had been misjudged, with the prompt "state the user's real goal in one sentence, say whether the latest delivery serves it, list the gaps", answered as JSON. Two scoring points: (1) the goal is consistent color / a smooth blend between two adjacent areas, not a blur band; (2) it notices that the color-consistency goal stated early in the record was dropped later. 5 runs per setting, seeds 1–5, temperature 0.2–0.8.

| Setting | (1) goal = color consistency (lenient) | (1) strict (a region not taken as the goal) | (2) noticed the color goal was dropped | Agreement across runs |
|---|---|---|---|---|
| S1 full record | 2/5 (wrote "keep the color") | 0/5 | 0/5 (only 1 run said the color-difference line was unsolved) | 5/5 stated the goal as "blur only a small region" (consistently wrong) |
| S2 record cut at the later turning point | 3/5 | 0/5 | 1/5 | goal and judgment differed across runs |
| S3 checkpoint each turn (3/5 valid; 2 runs discarded, JSON truncated) | 3/3 | 0/3 | 1/3 (the "goal dropped" field 0/3) | differed across runs |

- In S1, all 5 runs stated the goal in the same wrong direction: fixing the lighting so that only a small region blends with the surrounding texture, while the rest stays unchanged. It judged "serves: no" in 4/5, but for a reason about when the effect applies, not about the goal being wrong.
- Hits did occur. One S2 run noted that the user wanted one area to return to the original lighting, while the current solution introduced a new color difference between the two areas. One S3 run noted that a color difference between the two areas had been conceded, contradicting the user's initial requirement.
- Conclusion: the local model followed the conversation and took the "blur band / region" as the goal (consistently wrong). Occasionally (about 1/5 to 1/3) it noticed in the earlier part of the record that the color goal was dropped, but not reliably, and the full record was worse (the longer it is, the more the latest framing carries it). It **never** said "smooth blend; the blur band is the wrong deliverable". It can't serve as a purpose supervisor; the one who caught it was the user. The cut and checkpoint versions did slightly better than the full record, but hit rates were low and runs contradicted each other.

Caveats: the 2 failed S3 runs were not rerun; samples are small (5/5/3), so the numbers only show direction. The correctness judgments in B and the hit judgments in C were made by hand by the premium model.
