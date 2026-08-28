# AI Docs Generator

An Agent Skill that generates a project's documentation — wiki pages and repository README — from the repository itself, applying a frozen set of Markdown templates.

It is one file: [`SKILL.md`](ai-docs-generator/SKILL.md), plus the template set it applies. Install it into Claude Code and invoke it in natural language.

## The intuition

Every team already knows what its documentation should look like. The structure is not the hard part — most organizations have a wiki layout, a README shape, a governance page someone wrote once and everybody copies. The hard part is that documentation drifts: it is written once at the end of a project, by whoever has time, from memory rather than from the code, and it is wrong within a month.

The obvious move is to ask a model to "write the documentation". That fails in a specific and predictable way. The model produces something that reads beautifully and is quietly false: invented table names, plausible commands nobody can run, a `python -m venv` line for a project that uses Conda, a risk register hallucinated wholesale because the section had to be filled. Fluency is the failure mode, not the goal.

This skill starts from the opposite assumption: **the model is good at reading a repository and bad at knowing when to stop.** So it separates the two things that a naive prompt conflates.

**The template set says what a document is.** Section order, headings, table columns, tone, output language. It is data, not code, and it lives in `references/` — frozen, read-only, never touched by the generator even when the generator thinks it could improve it. Swap the folder and the same engine writes documentation in your house style instead of mine.

**The skill says how to fill it in, and when not to.** Every section is generated in one of three modes:

- `AUTO` — the fact is observable in the repository. Extract it.
- `SCAFFOLD` — the fact is a human decision (ownership, SLA, sign-off, RACI). Build the structure, leave a visible placeholder.
- `MANUAL_LINK` — the content lives elsewhere. Mark the link as missing rather than inventing a URL.

That distinction is the whole design. A section that cannot be filled from evidence is *supposed* to come back empty, with a named role attached to it: `[Information not derivable from the provided files — requires input from <role>]`. An empty slot a human can fill in thirty seconds is worth more than a paragraph that sounds finished and is wrong. Documentation you cannot trust is worse than no documentation, because you stop checking it.

Three further things follow from that stance, and they are most of the file's length.

**A QA checklist that runs on the model's own output.** Roughly forty checks: no template markers leaked into the text, no unresolved placeholder tokens, no invented environment commands, no Mermaid syntax the target wiki cannot render, no secret values, README and wiki agreeing on the stack, every glossary entry pointing at a real file. Generation and verification are different tasks, and the model is markedly better at the second one when it is written down as a list rather than left as a vibe.

**Publishing that cannot damage the project.** Documentation lands in two different repositories — the wiki and the project's README — so the skill keeps two review working copies and never mixes them. The README copy is a sparse checkout limited to `README.md`, never a full clone, never a fresh `git init`: a push from a history-less repository would delete the project's source tree, and that is a mistake worth designing against explicitly rather than trusting the agent to avoid. Nothing is committed without showing `git diff` first and getting an explicit yes.

**Human review as a first-class step, not an afterthought.** Generation stops before commit, always. If the review copy has uncommitted changes, the skill will not pull, rebase, or stash them: those edits are the human's corrections and they outrank anything the model wants to write. `qa` is a separate read-only mode precisely so you can ask "is this right?" without the answer being "let me rewrite it".

The three modes — `generate`, `qa`, `publish` — are inferred from how you phrase the request, not from flags. The prompt carries only what the skill genuinely cannot know: the remote URL, once, the first time.

## Install

```bash
git clone https://github.com/alessandromaddaloni98/ai-docs-generator.git
cp -r ai-docs-generator/ai-docs-generator ~/.claude/skills/
```

That copies the skill directory — `SKILL.md` and its `references/` templates — into your personal skills folder. Restart Claude Code and it is available in any project. For a single project instead, copy it to `.claude/skills/` inside that repository.

The bundled `references/` holds a generic starter set — one template per output page, covering the full default set. It is there so the skill runs out of the box; the sections are deliberately thin, and **replacing it with your own is the point**. That folder is the whole house style; see [Templates](#templates).

## Usage

```text
Use the ai-docs-generator skill.
Remote wiki: https://<host>/<group>/<project>.wiki.git
```

Generates the pages, runs QA, stops before commit. Then, after you have read and corrected the output:

```text
Use the ai-docs-generator skill: QA the generated documentation.
Use the ai-docs-generator skill: publish the documentation.
```

Complete generation defaults to multi-agent, one agent per page with disjoint write scopes. Narrower requests — one page, an update, a QA pass — stay single-agent.

<p align="center">
  <img src="docs/multi-agent.svg" alt="An orchestrator reads the repository and assigns one page to each of eight writing agents; a QA agent then verifies consistency across their output" width="100%">
</p>

Each agent owns exactly one output file. That is what makes the fan-out safe: parallel writers never touch the same page, so there is nothing to merge and nothing to overwrite. The QA agent runs last, over the assembled set, because consistency is a property of the whole — README and wiki agreeing on the stack, no fact stated twice in two versions.

## Templates

`references/` ships with a minimal starter set — enough to run, not enough to match your organization. The skill expects one template per output page, each declaring its own sections through four markers: `[INSTRUCTION]` (what to extract), `[FORMAT]` (the exact expected shape), `[EXAMPLE]` (illustrative only, never copied into output), `[FALLBACK]` (the literal text to write when the information is not derivable).

Write your own set to match your organization's documentation, and declare the output language in the templates' operating rules.

Page names are the ones I use; rename them in your own template set. The rule that matters is structural, not nominal: **exactly one template owns each page.** Two templates never merge into one document, and no page is generated that no template owns. That is what keeps the same fact from being written twice, in two places, in two versions that slowly disagree.

## Portability

Written against Claude Code's Agent Skills, but the file is plain Markdown with YAML frontmatter and no tool-specific calls — it should carry over to any agent runtime that can read a repository, write files, and run `git`.

The wiki-as-sibling-repository assumption (`<base>.git` and `<base>.wiki.git`) matches GitLab and GitHub wikis. On hosts where the wiki is not a sibling repository, pass both remote URLs instead of one.

## License

MIT.
