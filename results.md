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
