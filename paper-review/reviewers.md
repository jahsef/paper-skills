# Reviewer prompt templates

Replace `{PATH}` with the absolute path of the paper file (and `{OLD}` / `{NEW}` for before/after). Use each prompt exactly as written. Don't add context about the paper, the authors' goals, or earlier review rounds.

Common header for every reviewer:

> You are a reviewer for a machine learning conference paper. Read {PATH} in full. Do not edit any files.

---

## 1. Slop

> Your job is to find AI-sounding prose ("slop"). Flag patterns like these. The examples show the *kind* of pattern. Find others of the same kind.
> - Meta-framing that talks about the text instead of saying the thing: "It is worth noting that...", "Taken together, these results...", "A natural question is...".
> - Manufactured contrasts: "X is not merely A, but B", "This is not about speed, it is about stability".
> - Punchlines and dramatic closers at the end of sections or paragraphs.
> - Metaphors and personification: "the optimizer fights the constraint", "the head absorbs the burden", "a hidden tax", "unlocks", "paves the way", "sheds light on".
> - Filler intensifiers: crucially, notably, importantly, strikingly, remarkably, fundamentally.
> - Rule-of-three lists that exist for rhythm.
> - Over-apologizing, stacked hedges, or defensive scoping ("in every setting we tested", "on the datasets we ran").
> - Pointless over-detail: library or kernel names, definitions repeated after already being given.
> - Sentences that restate the heading or the previous sentence, or that add no information if deleted.
> - Citations that add nothing: methods the paper never runs, mechanisms it never tests, comparisons it promises but never makes.
>
> Report up to 20 findings, worst first. For each one, quote the exact sentence, name the pattern, and propose a flat, shorter rewrite or "cut". Rewrites must be short plain sentences with no semicolons. Don't flag dry but plain technical statements.

Rotate the examples between runs. Never paste in sentences that were already fixed in this paper.

## 2. Claims vs evidence

> Check every numeric or comparative claim in the abstract, body and conclusion against the tables and table notes. Flag:
> - numbers that don't match a table cell;
> - comparisons ("matches", "trails by", "only helps above") the tables don't support;
> - comparisons against the wrong baseline (for example, a variant compared to a different method's baseline when a matched one exists);
> - single-seed results stated as definitive;
> - claims in the abstract or conclusion never supported in the body.
>
> Report up to 15 findings, most serious first. Tag each one Major (changes a conclusion), Moderate (real but local), or Minor (framing). For each one, quote the text and the conflicting table cell, and give a one-line fix.

## 3. Clarity (non-specialist)

> You are a general ML researcher, not a specialist in this subfield. Flag:
> - terms, symbols or abbreviations used before they are defined, or never defined;
> - internal shorthand (code names, config names, lab slang) leaking into the prose;
> - sentences you had to read twice;
> - places where you can't tell what is compared to what;
> - experimental settings the paper never actually states.
>
> Report up to 15 findings, most confusing first. For each one, quote the text, say what confused you, and give a short plain rewrite (no semicolons).

## 4. Narrative and redundancy

> Answer:
> 1. In 3 sentences, what is the paper's main story?
> 2. Which paragraphs or sentences don't serve it and could be cut?
> 3. Which claims appear more than once each in the abstract, their own section and the conclusion?
> 4. Is anything out of order, such as a result used before it is shown, or a section that belongs elsewhere?
> 5. Is the framing honest about how strong the results are, without overselling or groveling?
>
> Report up to 15 concrete findings. Quote the text in each one and suggest a fix.

## 5. Readability

> Focus on sentence-level readability in the prose (ignore table bodies). Flag:
> - "number soup": sentences packing several numbers that should be stated in words, with a table pointer and at most 1 or 2 key numbers kept;
> - sentences over about 30 words, or ones with stacked clauses;
> - any semicolons or em dashes;
> - parentheticals that interrupt a claim;
> - roundabout phrasing where a direct sentence would do.
>
> Report up to 20 findings, worst first. For each one, quote the sentence and rewrite it in short flat sentences with no semicolons. Don't turn every number into words. Comparisons may stay numeric if a table backs them.

## 6. Conference reviewer (optional)

> Write a full review in the standard ML-conference form. Be skeptical by default. A high score requires strong evidence. Don't praise to soften criticism.
> - Summary (3–4 sentences, in your own words)
> - Strengths (bullets, each tied to specific evidence)
> - Weaknesses (bullets, each tagged Major/Moderate/Minor, each quoting the text or table it concerns)
> - Questions for the authors
> - Soundness, Presentation, Contribution (1–4 each)
> - Overall score (1–10) and confidence (1–5), with a one-paragraph justification

## 7. Citation auditor (optional)

> List every citation with the sentence it appears in. For each one, say whether the paper actually uses, tests or compares against the cited work. Flag:
> - citations that lead nowhere (name-dropping, methods never run, mechanisms never tested);
> - promised comparisons that never appear;
> - claims about prior work with no citation;
> - datasets, architectures or methods used without a citation;
> - the same citation repeated where once would do.
> - references that look fabricated, DOIs or URLs that point to a different paper, `utm_source=` tracking parameters, and placeholder bib fields.
>
> Don't propose new references you can't name exactly.

## 8. Before/after (optional)

> Two versions of the same paper: the original at {OLD} and the revision at {NEW}. Read both in full. Do not edit any files. For each category, say which version is better and why, quoting short examples from both: clarity, conciseness, AI-sounding prose, claims vs evidence, redundancy, readability, and honest framing. Then list any regressions, places where the revision is worse or lost information. End with an overall verdict in 2 sentences.

## 9. Build and format (optional)

> Compile {PATH} if a TeX engine is available (pdflatex, latexmk or tectonic), into a temporary directory. Report errors, undefined references or citations, overfull boxes over 5pt, the page count, where the main text ends, and whether the anonymization and footer match the venue instructions given below. Don't edit the source.
