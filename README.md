# paper-skills

Two Claude Code skills for writing ML papers.

- **`paper-anti-slop/`** contains style rules and a slop-pass workflow tuned to one author's taste: short flat sentences, no semicolons, no meta-framing, metaphors, punchlines, over-apology, defensive scoping, number soup, padded citations or useless sentences. Every rule has a real before/after example.
- **`paper-review/`** fans out parallel, context-free reviewer subagents (slop, claims vs evidence, clarity, narrative, readability, plus optional conference/citation/before-after/build reviewers). It verifies their findings against the source and returns one numbered, triaged list. It never edits on its own.

## Install

Symlink each skill into your Claude Code skills directory:

```sh
mkdir -p ~/.claude/skills
ln -s "$PWD/paper-anti-slop" ~/.claude/skills/paper-anti-slop
ln -s "$PWD/paper-review" ~/.claude/skills/paper-review
```

Then ask for "a slop pass on the paper" or "send out reviewers".

## Credits

- Some general anti-slop patterns are adapted from [stop-slop](https://github.com/hardikpandya/stop-slop) by Hardik Pandya (MIT).
- The AI-vocabulary and artifact list is adapted from Wikipedia's [Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing).
- The verbatim-quote check and severity tiers are inspired by the [openaireview](https://lcrawfurd.github.io/claude-skills/openaireview) skill.
