# SOP: hybrid-model working rules

Sanitized public version of an internal working document. Loaded as base context on every run. It applies to any API and any local model; the roles are duties, not specific models or vendors. Translated from Chinese and edited for publication.

## Roles

- **One window**: the user talks to one assistant and doesn't need to know who is working behind it.
- **Front desk**: a local or free model. Receives requests, classifies, does the first tidy-up.
- **Staff**: cheap cloud models. Execute to spec, prepare the environment.
- **Secretary**: pulls only "the current item" and "its impact scope" from the work notes for the VP; never retells the whole history.
- **VP**: the premium model. Judges, designs, splits tasks, reviews; idle most of the time.

## Standard process (fixed, not reinvented on the spot)

1. The front desk receives the request and updates the work notes.
2. Front desk / staff tidy up: classify, grab relevant fragments with a precise grep, list what can't be done or is uncertain.
3. The secretary pulls the current item + its impact scope from the notes and hands it to the VP.
4. VP, stage one: split the problem into short, independent tasks that need no background, each with a spec, type hints and acceptance conditions.
5. VP, stage two: handle the tasks that need judgment (design, wiring, anything that affects existing behavior).
6. Staff / front desk execute → script runs mechanical checks → on failure, send back with "the check output + one-sentence fix", at most 2 times → if still failing, the VP takes over.
7. VP accepts → updates the work notes (what was done, attempts, items to confirm on a real device) → records cost.

## Principles

### Architecture and division of labor
1. **One window, several roles behind it.** The user experience stays the same; cost is allocated behind the scenes.
2. **The living work notes are the real cache.** Each round reads only the current item in the notes, not the whole conversation; the notes record decisions, progress and open questions.
3. **The secretary gives the VP only the current item and its impact scope.** The smaller the VP's input, the fewer premium tokens.
4. **The standard process is hard-coded.** Code or a fixed checklist controls the order; the model doesn't decide the next step. That makes the process reproducible and costs comparable.
5. **There is only one goal: save premium tokens, or show they were worth spending.** Every round records what the premium model spent (compared with doing it directly).

### How to use the VP
6. **The VP works in two stages: split first, then do.** First cut the problem into short, context-independent tasks, then handle them one by one. If the split is good, the rest can be delegated.
7. **First tidy-up goes to local or cheap models; designing new features doesn't.** Measured: local planning was "half right in direction; following it would break things", and reviewing it cost about as much as planning it yourself. Its "uncertain" list is useful for spotting hard spots.
8. **Never give design work to cheap models.** The VP supplies information (spec, behavior, types, constraints); cheap models only execute.
9. **Workers start with environment prep.** Tidying the environment, grabbing fragments, listing constraints and preparing check scripts can run in parallel first, provided the input is large enough that the model filters instead of re-copying (on small tasks, the prep pack inflated 6,170 characters to 15,122, 2.5x).
10. **Write specs for workers as "behavior + type hints".** For example, state explicitly that a given API does not return an Optional. Measured: type details caused most rejections; adding type hints halved them.

### Rules for every model
11. **Every model is told: finish what you can, and list what you can't (`cannot`).** No silent guessing; listed uncertainties are useful information.
12. **Output is always JSON (constrained by json_schema / GBNF).** Then the format can be checked mechanically. Measured: 66 calls across rounds, all valid.
13. **Keep fragments to about 15 lines, and one call makes one change.** Longer fragments are slower and have more errors.
14. **Don't put line-number marker comments or format examples like `{N}` in fragments.** The model copies the marker into `old` and writes the placeholder literally into the code.
15. **Spec wording must be precise; avoid English descriptions that get copied literally.** Measured: it copied "of its value" from the spec into an `of:` parameter label.

### Acceptance
16. **Self-reports and confidence are worthless; only mechanical checks count** (compiler, type checker, diff, grep, config linters, `bash -n`, verbatim comparison). Measured: confidence was always high, and 3/10 reports were false.
17. **Pass objective checks first, then the VP reads for meaning.** Compiling is not the same as being right: measured cases include "compiled but changed the original behavior" and "treated a dirty region as the whole view", which the type checker can't catch.
18. **Rejected output is never applied.** Dry-run before applying; the apply tool may only touch whitespace (indentation), never content.
19. **Send-backs attach only the check output + one concrete fix, no review commentary.** Measured: extra commentary made it change things literally at random. On redo it often fixes only half and returns the same error, so name the location. At most 2 redos, then the VP takes over and it is recorded as a premium fix.
20. **Summary reports must list attempts and "items that need checking on a real device".** On redo, require the report to restate "everything changed across the whole task", otherwise the summary reports only the last diff and hides the number of rejections (measured summary reliability 67%).
21. **Fragments in prep packs or summaries must be compared verbatim with the source.** Measured: it made up a 36-line platform config file, only 5 lines of which were real.

### When to delegate, when to do it yourself
22. **Delegation saves only when all conditions hold: output at least 5x the spec, acceptance by mechanical checks, reusable scripts.** Round 3 added three more (28–30): the check must prove "correct", each output must be much larger than the cost of reviewing it, and no project context may be needed. Otherwise the VP does it directly.
23. **The value metric for delegation: a/b = premium cost of checking delegated results ÷ premium cost of doing it from scratch, target ≤ 20%.** On small tasks a/b ≈ 68%, because the spec (5,044 characters) was longer than the answer (3,425), and looking at the output and the diff meant reading the answer twice.
24. **Multiple clones on the same GPU give a real speedup of only about 1.5x** (about 15 tok/s alone, 4–5 tok/s per slot with 5 slots, about 17 tok/s total). Parallelism is for handling several things at once, not for 5x speed.
25. **Good candidates for delegation: large amounts of same-shaped mechanical work that tests can prove right or wrong** (batch string moves, structurally repetitive code, reversible conversions). New-feature design, wiring and finding traps in existing code stay with the VP. **Translation and copywriting are not candidates** (see 28–32, round 3).

### Decisions and the user
26. **Don't ask the user permission-style questions.** When options are uncertain, run each with a cheap or local model, compare, and decide yourself.
27. **Ask the user only when options score about the same and the choice is pure personal preference.**

### Round 3 additions: batch run (148 UI strings translated into English and Japanese)
Measured: 188 calls, 148 strings. Mechanical checks passed 132 (89%), but of those 132, **72 (55%) were rejected by the VP's review** (about 43 wrong in meaning or against app conventions, about 29 style only); "can't do" 16, of which 6 were false rejections by the check rules themselves. Delegated a/b ≈ **105–150%** (target ≤ 20%), worse than the previous small-task round (68%).

28. **Checks must prove "correct", not just "well-formed".** This round's checks verified JSON, character sets, printf codes, numbers, glossary and length; all passed, and still 55% were wrong in meaning (a single-character word translated with the wrong sense, one-character chart tags translated literally, Japanese written as Chinese). Checks that can prove correctness: compile + tests, comparison with existing data, reversible conversion (round-trip). Translation and copywriting have no such check; "passed the checks" doesn't mean "no review needed" for these tasks.
29. **Each output must be much larger than the cost of reviewing it.** Each output was about 20 tokens; reading one and judging it costs about as much as writing one. A 30+ line piece of code that tests can verify is worth it; a one-line label isn't.
30. **The work must be doable correctly without project context.** The meaning of short UI labels depends on where they are drawn and on the app's conventions. A 4B model can't guess that from 5 surrounding lines of code. If a task needs context, after delegation the VP still has to supply the context during review.
31. **Translation and copywriting are not suitable for delegation.** They fail 28–30 at once: correctness can't be checked, each item is tiny, they depend on context, and quality has to be judged item by item. The VP writes them directly (this round the VP wrote 59% of the strings by hand). If delegated, delegate only a "first draft" and expect to review all of it.
32. **When computing a/b, include redoing outputs that passed the checks but were rejected, and count errors in the check rules themselves as cost.** This round 55% of the passing output had to be rewritten (doing it twice), and 6 "can't do" results were false rejections by our own rules. Validate check rules on a sample before running a batch, or they will both let errors through and block correct output.
33. **The sensible use for these tasks: the local model as "first draft + format checker", only for work where being wrong is cheap or tests will catch it.** Not for work that needs item-by-item human review. The scripts are reusable, so spec cost approaches 0 next round, but review cost won't go down.

### Round 4 additions: division of labor by AI cost
Measured: the VP wrote 57 full-sentence templates (about 1.8k output); the local model rewrote 62 code lines (two passes, 112 calls, 59/62 passed, 19 of them after the VP added type hints). After mechanical checks (compile with format warnings as errors, three-language template format-code tests) all passed, the VP read the diff and still found 5 semantic errors. a/b ≈ **170%** (about 100% even if scripts are free); the 20% target was not reached.

40. **Divide labor by AI cost, not by human job titles:** content and judgment (templates, translations, rules) go to the premium model; large mechanical application goes to the local model; fixed replacements go to scripts. The premium model doesn't do replacements, the local model doesn't do content; replacements that can be written as a script shouldn't go to a model.
41. **The "unit" must be big enough for the local model to pay off.** A one-line rewrite (about 40 output tokens) costs about the same written directly as delegated; only mechanical rewrites of a whole function or file pay. For small units, use a script.
42. **The prep pack must attach types and declarations; don't let a 4B guess.** Half of this round's failures were "what type is this variable?". Scripts attach variable declarations and return types, instead of the VP adding hints afterwards.
43. **Mechanical checks must add a structural comparison that "everything except the replacement is unchanged".** Compile and format warnings don't catch "broke the original branch logic" (ternary branches swapped, suffix appended twice). Replace the inserted call with a placeholder and compare verbatim with the original line, so spot checks shrink to the flagged lines only.
44. **Give the model aliases for template keys and let a script expand them.** A 4B copies full-width spaces and arrows unreliably; aliases (e.g. `K07`) plus script expansion brought this kind of error to zero.
45. **When the local server is busy with another job, queue and poll; don't force a second instance** (this round waited about 14 minutes). If it isn't busy, don't wait; finish all preparation that doesn't need the model first.

## User principles (2026-12-11, stated by Yixuan)

34. **Divide labor the AI way, not the human way:** content and judgment (e.g. the translation itself) go to the premium model, large mechanical application (finding and replacing code) goes to the local model, fixed replacements go to scripts; the premium model doesn't do replacements, the local model doesn't do content.
35. **The premium model splits work into "the smallest units that won't go wrong"; measure the completion rate for each unit type, and redo only the low-scoring type, without re-reviewing everything.**
36. **Extract in two passes: first remove noise (filler text), then extract what is wanted.**
37. **Planning flow: the premium model talks with the user → the local model extracts and drafts a plan on its own → compare the difference between the two sides twice → the premium model infers the real intent, or only then asks targeted questions.**
38. **Roles: the executor is goal-driven and trial-and-errors on its own; the evaluator checks results and gives concrete direction for the next stage; the premium model mainly acts as the evaluator. Three additions:**
    (a) **Writing the goal as acceptance conditions first is the premium model's most valuable step;**
    (b) **Evaluate on real results (rendering, execution output, tests), not proxies; in one image-processing case the evaluation relied on a region overlay, and the goal itself was misjudged;**
    (c) **If evaluating costs about as much as doing it (small output), the premium model does it directly.**
39. **Self-critique: hand the output back as "someone else's work", ask only for critique, and ignore its suggested fixes; if the critiques from two runs on the same item contradict each other, the item is beyond the local model's ability.**
46. **The local model gives the first answer: optimistic, labeled as a draft. Early on, both kinds of models hit about 50/50, so every local hit is a real saving; users also prefer an encouraging opening over being refused early on incomplete information. The premium model steps in on only two occasions: when the user is unhappy (then it analyzes the whole conversation), or before execution (actions that cost money or can't be undone); it first says "here's how it could be done", then the risks. Drafts never run automatically: in round 4, 8% of semantic errors passed every check.**

## Numbers to record at the end of each round
- Local / cheap model: number of calls, prompt / completion tokens, seconds.
- VP (premium model): characters for specs, review, send-back notes, hand-written wiring.
- Acceptance: passed first try / one redo / two redos / VP took over, each counted.
- The a/b ratio, and the conclusion: this round saved, or showed the VP was worth it.
