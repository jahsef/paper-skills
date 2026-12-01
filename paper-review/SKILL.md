---
name: paper-review
description: Use when the user wants reviewer agents sent over a research paper ("send out reviewers", "launch reviewer agents", "review the paper", "before/after review", "is the new version better"). Fans out parallel read-only reviewer subagents with different focuses, verifies every finding against the source, and returns one triaged, numbered list. No edits until the user picks items.
---

# Paper Review

This skill fans out several cheap, independent reviewer agents over a paper. You verify what they report and hand the user one clean list to choose from.

## Hard rules

1. **Reviewers get no context.** Give each reviewer the file path, a one-line role ("You are a reviewer for a machine learning conference paper"), its focus, and the output format. Don't include conversation history, the user's goals, earlier findings, or your own hypotheses.
2. **Reviewers are read-only.** Every prompt says "Do not edit any files."
3. **Defaults:** 5 reviewers, model `haiku`, all launched in one message so they run in parallel. Use another model or count only if the user asks.
4. **Vary the focus.** Each reviewer looks at a different dimension (roster below). On repeat runs, rotate the slop reviewer's example patterns. Never seed it with patterns already fixed in this paper. Use fresh examples of the same kind.
5. **Verify before reporting.** Reviewer output is model output. It is often wrong, already settled, or overcorrected. Check every finding yourself (see Verification).
6. **No edits from this skill.** The deliverable is a triaged list. Edit only after the user picks items, as in "do 1-10, skip 4".
7. **Wait for all reviewers.** Don't summarize partial results as final. While waiting, say in one line how many have reported.

## Reviewer roster

The full prompt templates are in `reviewers.md`. Pick 5 by default: the first five below.

| # | Reviewer | Looks for |
|---|---|---|
| 1 | Slop | AI-sounding prose, meta-framing, punchlines, metaphors, over-apology, over-detail, citation padding (uses the patterns from the `paper-anti-slop` skill, with rotated examples) |
| 2 | Claims vs evidence | Every number and comparison in the text checked against the tables. Wrong baselines, overclaims, abstract or conclusion claims not supported in the body |
| 3 | Clarity (non-specialist) | Undefined terms, leaked code names, sentences that need two reads, unclear comparisons, settings never stated |
| 4 | Narrative and redundancy | The main story in 3 sentences, cuttable paragraphs, claims repeated more than once per abstract/section/conclusion, ordering problems, honest framing (neither overselling nor groveling) |
| 5 | Readability | Number soup, sentences over ~30 words, semicolons, interrupting parentheticals |
| 6 | Conference reviewer (optional) | A full review in the venue's form: summary, strengths, weaknesses, questions, score and confidence. Skeptical by default |
| 7 | Citation auditor (optional) | Citations that lead nowhere, promised comparisons never made, missing citations for datasets or methods, orphaned bib entries |
| 8 | Before/after (optional) | Given the original and revised files, judges which is better on each category and flags regressions |
| 9 | Build and format (optional) | Compiles the paper if a TeX engine exists. Checks page limit, undefined refs, overfull boxes, footer and anonymization state |

For a **before/after check**, back up the original before the first edit (in the scratchpad). Then run reviewer 8 with both paths and the categories the earlier reviewers covered.

## Verification (you, not the reviewers)

For each finding:
1. **Check the quote.** It must appear verbatim in the current file. If it doesn't, drop the finding.
2. **Recheck numbers yourself** against the table cells. Reviewers often compare to the wrong row, call 0.52 vs 1.02 "not half", or miscount parameters.
3. **Drop any finding that:**
   - is factually wrong
   - re-raises a decision the user already settled in this session (keep a short "settled" list as you go)
   - asks for new experiments, seeds or equivalence tests the user can't run now (mention these only as a group, in one line)
   - is an overcorrection, such as turning every number into words or adding hedges
   - concerns content the user explicitly asked for
4. **Merge duplicates** across reviewers. Keep the better-explained version.
5. **Think before believing a "contradiction".** Check whether the reviewer misread the scope. Also check whether the evidence is single-seed, which makes the reviewer's conclusion weaker too.

## Output to the user

Write one numbered list with continuous numbers across groups, so the user can answer "do 1-14, not 3". Use these groups:

1. **Factual problems** (recommend fixing all): wrong numbers, wrong baseline, unsupported claims, promises never kept. Each item gets a quote, the evidence (table cell), and a one-line fix.
2. **Slop and repeats worth cutting:** quote, pattern, rewrite or "cut".
3. **Optional:** taste calls, presented as options.
4. **Rejected:** one line each saying why. This shows the user what you filtered and lets them overrule you.

Then ask one question: which numbers to apply. Follow the `paper-anti-slop` style in this message too: short sentences, no semicolons, no preamble.

## After the user picks

- Apply exactly the chosen items. If the user questions an item ("how does that support X?"), explain or concede. Don't silently apply a different fix.
- Re-home any citations or references a cut leaves orphaned, and report what you did.
- Report the word count against the original, and confirm refs still resolve. If the user wants a PDF, recompile.
