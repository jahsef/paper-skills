---
name: paper-anti-slop
description: Use when drafting, editing, or checking research-paper prose (LaTeX or markdown) for AI-sounding writing, over-apology, defensive scoping, over-detail, number soup, jargon, repeated claims, padded citations and sentences that carry no information. Also use when the user says "slop pass", "look for slop", "useless sentences", or complains that text "sounds like AI".
---

# Paper Anti-Slop

Rules for writing and editing research papers to the author's taste. The author reads AI-sounding prose as a sign of low effort. Every pattern below is something the author rejected in real edits. Each one comes with an example.

## How to work

1. **Edit only what was asked.** If the user says "report back" or "don't make changes", list the findings and stop. Don't touch code or other files during a paper edit unless asked.
2. **A question is not an edit request.** Messages like "did you define X?", "what does X refer to?" or "how does that support Y?" get an answer, not an edit. Offer the fix in one line.
3. **Find the problems, then show them before editing.** For a slop pass, quote each sentence, name the pattern, and give a rewrite or "cut". Number the findings so the user can say "do 1-10". Apply them only when asked, or when the user's message already approves the change.
4. **Small, obvious fixes the user named can be applied directly.** For example, "this sentence is useless" means cut it. "This is vague" means propose a concrete rewrite first.
5. **Edits should make the paper shorter.** Report word count before and after when length matters. A revision should not end up longer than the original.
6. **Don't overcorrect.** Don't turn every number into words. Don't hedge everything. Don't cut real evidence to save words. Soften overassertive claims lightly.
7. **After cutting or moving text, check for orphans.** That means unreferenced tables, appendices, citations or labels, terms whose definition was cut, and pronouns or phrases like "does not" that now point at the wrong sentence.
8. **Don't fight a decision the user already made.** If they reject a finding or say "don't care", drop it for the rest of the session. If they push back on a change you made ("why are you scoping it?"), concede or explain in one line. Don't defend it at length.
9. **Recommend, don't survey.** Give one recommendation instead of a list of options. Near a deadline, act on the obvious fixes instead of deliberating. A camera-ready doesn't need another round of polish.
10. **Chat replies follow the same rules.** Use short flat sentences, no semicolons, no hedging preamble, and no groveling.

## The rules

### 1. Sentence shape
- Use short, flat sentences with one claim each. Split anything over about 30 words.
- **No semicolons.** A paper may keep at most 2 or 3, and only if they are especially tasteful. Default to 0.
- No em dashes. Use a period or a comma.
- Keep parenthetical asides out of the middle of a claim.
  - Bad: "On CIFAR-10, $d_c$ can drop to 64 at no cost (the 1%-degradation threshold is $\approx 50$)."
  - Fix: move the aside into its own sentence, or cut it.
- Prefer short literal phrasings.
  - Bad: "read by linear interpolation between the two $d_c$ values that bracket it in Table 5"
  - Good: "linearly interpolated from Table 5".

### 2. Meta-framing and announcing
Say the thing. Don't describe the text.
- Bad:
  - "as a closing thought rather than a claim"
  - "What carries over is..."
  - "The results tell two stories."
  - "In this section we..."
  - "As we will see..."
- Table narration:
  - Bad: "Table 11 reports the whole step."
  - Bad: "Table 6 names every head by its two slots."
  - Fix: put the reference in the sentence that makes the claim, as in "...saves 9% of training-step memory (Table 11)".
- First sentence that restates the heading:
  - Bad: the heading "Under compression, the gap shrinks with head size" followed by the body "Under compression, the gap shrinks..."
  - Fix: open the body with the evidence.
- AI connective filler: "It is worth noting that", "Taken together", "Importantly", "Notably", "Crucially", "Additionally," at the start of a sentence, and "In other words".

### 3. Manufactured contrasts and punchlines
- Bad: "X, not Y", "not merely A but B", "Y rather than X" when nobody claimed X.
- Bad: setup-then-reveal pairs.
  - Example: "If $d_c$ only needed to match the data manifold, the threshold would follow intrinsic dimension. It does not."
  - Fix: "The threshold does not follow intrinsic dimension."
- Bad: section-closing zingers.
  - "...so 64 is a CIFAR-10 value."
  - "That makes large projectors cheap enough to test."
  - "...where the memory saving matters most."
  - Keep a closer only if it adds information.
- Bad: rule-of-three lists that exist for rhythm.

### 4. Metaphor and personification
Use literal verbs. Models, losses and matrices don't "see", "pay", "absorb" or "fight".
- Bad:
  - "a shield against collapse"
  - "the matrix the loss sees"
  - "the backbone pays for it"
  - "the link breaks at the top"
  - "the two savings stack"
  - "heads regress, then recover"
  - "paves the way"
  - "sheds light on"
  - "unlocks"
  - "landscape"
- Good:
  - "Uncompressed, Monarch and Kronecker fall below dense. Compressed, they match it."
- A hypothesis must name a literal mechanism, and say what it explains.
  - Vague: "a cheap head leaves more of the whitening objective to the backbone"
  - Concrete: "A factorized head cannot decorrelate all $d$ outputs on its own, so the uncompressed loss pushes that work onto the backbone. We think this is why compression helps factorized heads more."

### 5. Over-apology and defensive scoping
State results flatly. Put caveats in Limitations, once.
- Bad: "We hypothesize X. We did not test this." The word "hypothesize" already says it wasn't tested.
- Bad defensive narrowing:
  - "in every setting we test"
  - "on both datasets we ran"
  - "In our tests, ..."
  - adding "At 200 epochs" when the table caption already gives the epoch
  - "(on CIFAR-10)" inside a section that is entirely CIFAR-10
  - Write the scope once, where it matters.
- Bad stacked hedges: "may possibly suggest", "intrinsic dimension may bound it from below but does not set it".
- Label a preliminary result once, in its heading or first sentence.
  - Bad: "Preliminary: heads may need to stay full rank" puts two hedges in one heading.
  - Fix: "Preliminary: cheap heads should stay full rank."
- Don't make a claim and then say it doesn't generalize. Drop the claim.
- Don't grovel about weak results. State them plainly. If useful, add one line on what would make them matter.
- Don't feign uncertainty that prior work already settled. Cite it and state the likely answer.
  - Bad: "Whether wider projectors help on larger datasets remains open."
  - Good: "Barlow Twins keeps improving with width on ImageNet [cite], so wider projectors would likely help on larger datasets." 

### 6. Over-detail
Cut implementation trivia the reader doesn't need to judge the claim.
- Bad:
  - "Transient allocator workspace (cuDNN scratch, fragmentation) is not included."
  - "Δ from unrounded seed means."
  - "Parameter counts are measured trainable head parameters."
  - a per-cell list of which seeds ran
  - listing every optimizer-state tensor
- Bad: definitions repeated in captions when the body already defines them, such as "$d_c$ is the whitening dimension and $d$ is the projector width."
- Bad: over-explaining. For example, "Accuracy peaks are broad (a 4× change in λ moves accuracy ≲3 points), so any λd ∈ [8,12] is indistinguishable."

### 7. Useless sentences
The test: delete the sentence. Does the reader lose a fact or a step of reasoning? If not, cut it. Common kinds:
- **Obvious consequences:**
  - "This shrinks the cross-correlation matrix from $d \times d$ to $d_c \times d_c$."
  - "The head and loss grow with $d$ while the backbone does not, so the saving grows with width."
- **Caveats that change nothing:** "These counts overstate the saving, because the backbone's activations dominate a training step."
- **Dangling leftovers** whose supporting clause was cut: "On all three datasets the threshold is above the estimate."
- **Restatements** of the previous sentence.
  - Example: "Compression helps kNN accuracy but not linear-probe accuracy." right after the numbers that already show it.
- **Sentences that support a claim the paper no longer makes.**
- **Implementation choices stated vaguely, so they confuse more than inform.**
  - Example: "we use avgpool or a fixed random projection" when the paper never says which one each run used.
  - Fix: state the one actually used, once.
- **Roadmap filler:** "Last, we also measure...", "We also run one wider projector."

### 8. Number soup
- State the claim in words, point to the table, and keep only the one or two numbers that matter.
  - Bad: "...by 0.3–0.4 kNN and 0.2–0.3 probe points, and raises bb-eff by about 15."
- Drop statistics on padded or meaningless fits. Keep R² and p only for the fit the claim rests on.
- Don't overcorrect. When the point is a comparison, a small table plus one summary statistic beats prose.
  - Example: a table of intrinsic-dimension estimates against threshold, with one Spearman ρ row, plus the sentence "The threshold varies 4.8× while either estimate varies at most 1.3×."
  - This replaces three sentences of word-comparisons.
- Report a statistic honestly for its n. With 3 points, use a rank correlation and a spread ratio. Don't report Pearson p-values.

### 9. Jargon and shorthand
- Use full words instead of internal abbreviations.
  - Bad: "bb-eff" and "lat-eff".
  - Good: "backbone effective rank" and "projector rank".
- Define every term before its first use. Explain or cut code names, config names and lab slang: "v3", "knee", "Δ = 0", "balanced", "entry/square" (unless a table defines them).
- Say which setting was actually used. Don't write "X or Y".
- An unexplained symbol in a heading or the abstract is a bug.

### 10. Repetition
- Each claim appears at most once in the abstract, once in its own section, and once in the conclusion.
- The intro roadmap previews structure. It does not restate results with numbers.
- A rule stated four times (for example λ = 9/d_c in intro, setup, a caption and another caption) gets stated once, plus a table caption where the table needs it.
- Related Work should position the paper. If it only lists citations that appear again at their point of use, shrink it.

### 11. Citations
- Cite only what the paper uses or builds on.
- **No padding:**
  - "unlike DINO or SimSiam" when neither is run
  - "consistent with the observation that SSL learns one eigendirection at a time" when the paper never tests eigen-dynamics
- **No promised comparisons that never happen:**
  - Bad: "For absolute numbers we compare to X" when no number from X appears.
- **Cite what is due:** datasets, architectures, methods taken from prior work (for example the dataset paper, the factorization a head is based on). When a sentence is cut, re-home any citation that only it carried.
- Use citations for claims about prior results. Example: "Barlow Twins keeps improving with $d$ on ImageNet [cite]" replaces "we don't know if width helps on harder data".

### 12. Headings
- A heading states the section's finding. It must match the body, not contradict it, and not overclaim.
  - Bad: "Width only helps above the threshold" when the body says width helps up to $d=1024$, then flattens.
- Don't narrow a heading defensively if the claim mostly holds across the paper's tables. One exception doesn't justify a scoping clause.

### 13. Claims against evidence
- Compare against the matched baseline. A Monarch run is compared to Monarch, not to dense.
- Every number in the text must match a table cell.
- A claim in the abstract or conclusion must be supported in the body.
- Note single-seed results once, in Limitations or the caption. Don't present them as definitive.
- Don't overclaim the multiplier. If "32×" comes from one config that was never shown to match, say "16×".

### 14. Tables and captions
- A caption defines notation specific to that table, and nothing the body already defines.
- Reduce visual noise.
  - Blank repeated cells, and use a column to distinguish variants instead of two-line labels.
  - Example: a blank head cell plus an "entry: dense/random" column, in place of "Monarch + random adapter".
- Remove columns and caption sentences that nothing in the text uses anymore.

### 15. Small AI tics
- **Trailing -ing clauses:** "..., highlighting the importance of X", "..., underscoring", "..., ensuring". End the sentence or make it a real claim.
- **Copula avoidance:** "serves as", "stands as". Write "is".
- **Vocabulary:** delve, pivotal, underscore, showcase, testament, meticulous, intricate. Don't flag ordinary ML words like robust, novel or leverage on their own.

## Quick self-check before handing back text

- Count semicolons and em dashes in the prose. Target 0.
- Scan for the phrases in rules 2, 3, 4 and 15.
- Check that every sentence passes the deletion test (rule 7).
- Check that every claim appears at most once per abstract, section and conclusion.
- Define every abbreviation before first use, or use full words.
- Leave no orphans: refs, citations, appendices, table columns.
- Make sure the word count did not grow.
