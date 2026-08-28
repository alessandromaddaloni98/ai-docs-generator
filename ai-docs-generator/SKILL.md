---
name: ai-docs-generator
description: Generate coherent project documentation for a wiki and the project repository README by applying the bundled read-only Markdown templates. Use when asked to create, regenerate, review, QA, or publish README, wiki pages, architecture, data model, governance, risk management, test strategy, maintenance, onboarding, or full project documentation.
---

# AI Docs Generator

Use this skill to generate project documentation from repository files and bundled documentation templates. Treat the files in `references/` as the read-only source of truth for section structure and formatting. The default target for complete documentation is a wiki review working copy.

## Core Principles

- Do not invent facts, names, tables, models, commands, URLs, credentials, owners, or metrics.
- Never modify anything under `references/`: the bundled templates are frozen. See Frozen Templates.
- Use only information from the workspace files, user-provided context, or explicit manual placeholders.
- Preserve manual placeholders where the template requires business, governance, security, risk, or operational input.
- Never leak template instruction blocks such as `[INSTRUCTION]`, `[FORMAT]`, `[EXAMPLE]`, `[FALLBACK]`, `AUTO`, `SCAFFOLD`, or internal comments into final documents.
- Never expose secret values, private tokens, credentials, or sensitive URLs. Mention only purpose and variable/key names when required.
- Prefer separate vertical Markdown documents and link or summarize them from README and wiki pages instead of duplicating divergent content.
- Generate wiki pages in `out/wiki-review/` and the `README.md` in `out/repo-review/`: they are two distinct Git repositories with two distinct remotes.

## Output Language

Generate documentation in the language configured for the project. Set it once, in the template set: the bundled `references/` templates declare the output language in their operating rules, and that declaration wins over the language the templates themselves are written in. When no language is declared anywhere, follow the language of the user's request.

## Invocation Modes

The user invokes this skill with a short prompt. Infer the mode from the request; do not require flags. Every rule below applies whether or not the prompt restates it: the prompt carries only what the skill cannot know, namely the two remote URLs.

| Mode | Triggered by | What to do |
|---|---|---|
| `generate` | a request to create, generate, regenerate, or update project documentation — including a named subset such as "Datamodel", "Test-strategy", or "README" | Run the full Workflow, apply Template Selection, produce the Default Output Set or the requested subset, run the QA checklist, then stop before commit. |
| `qa` | "check", "verify", "review", "QA", or any request to check already generated files | Read-only: inspect the existing files in both review directories and run the QA checklist. No clone, no `git pull`, no generation, no fixes, no commit. Report findings and suggested corrections. |
| `publish` | "publish", "push", "commit" on already reviewed documentation | Show changed files, `git status`, `git diff` for every review directory with changes, verify no secrets and that internal links resolve, ask for explicit confirmation, then commit and push each affected repository. |

Rules that apply across modes:

1. When the request is ambiguous between `generate` and `qa`, ask before writing anything. Never resolve ambiguity by overwriting existing files.
2. Two remote URLs exist, one per review directory, and each is needed only to clone it. On hosts where the wiki is a sibling repository of the project, the two URLs differ by a single suffix — the wiki is `<base>.wiki.git`, the project repository is `<base>.git` — and the missing one is derived from the given one by adding or removing `.wiki`, never by inventing a different host, group, or project name. Where the wiki is not a sibling repository, both URLs must be given. Resolve a remote in this order: the review directory's own `.git` when it already exists, then the URL given in the prompt, then the derivation from the other remote. Ask the user only when no URL is available from any of these.
3. Generating the complete documentation set defaults to multi-agent: do not ask, and go single-agent only when the prompt says so explicitly. For narrower work — one or two pages, an update, a QA pass — proceed single-agent without asking.
4. `publish` never runs implicitly at the end of `generate`. It is always a separate, explicitly requested invocation.
5. The QA checklist runs at the end of `generate` and is the whole content of `qa`. Do not ask the user to list the checks: they are defined in this file.
6. A request naming a page — `Datamodel`, `Test-strategy`, `Home`, `README` — always targets generated output under a review directory, never the bundled template with a similar name. Match page names loosely: "Test strategy", "test-strategy" and "Test-strategy.md" all mean the same page.
7. `publish` covers only the review directories that actually have changes. Updating the README alone pushes the project repository only; updating wiki pages alone pushes the wiki repository only; touching both pushes both, in the same invocation, after a single confirmation.

## Operating Modes

- `AUTO`: populate content from files in the workspace when evidence is available.
- `SCAFFOLD`: generate the concrete structure with visible placeholders for manual completion.
- `MANUAL_LINK`: preserve link placeholders and clearly mark that the team must provide the real link.

Use `AUTO` for technical facts that are evident from code, configuration, tests, README files, schemas, logs, or scripts. Use `SCAFFOLD` or `MANUAL_LINK` for governance, risk, incident response, ownership, sign-off, SLA, RACI, external document links, and operational policies unless the information is clearly present in the workspace.

## Publishing Targets

Documentation has two publishing targets, backed by two separate repositories. Never mix their contents.

| Target | Review directory | Remote shape | Holds |
|---|---|---|---|
| Wiki | `out/wiki-review/` | `https://<host>/<group>/<project>.wiki.git` | `Home.md` and the vertical pages |
| Project repository | `out/repo-review/` | `https://<host>/<group>/<project>.git` | `README.md` in the repository root |

Where the wiki is a sibling repository, the two remotes differ only by the `.wiki` suffix, so one URL is enough: derive the other by adding or removing `.wiki` before `.git`, and report the derived URL when using it.

Default wiki pages:

- `Home.md`
- `Architettura.md`
- `Datamodel.md`
- `Governance.md`
- `Test-strategy.md`
- `Risk-management.md`
- `Manutenzione-progetto.md`
- `Glossario.md`

Rules:

1. Generate wiki-ready Markdown directly inside the local review copy of the wiki repository.
2. Do not generate `docs/wiki/` unless the user explicitly asks for repository-local documentation.
3. `README.md` is not a wiki page. It is the repository-root README of the project repository, generated at `out/repo-review/README.md`. Never create a `README.md` inside `out/wiki-review/`, not even as a stub pointing to the repository.
4. Use `Home.md` as the main wiki page.
5. Use wiki internal links without repository paths, for example `[Datamodel](Datamodel)`. The wiki page index never links the README.
6. `out/repo-review/` is a sparse checkout of the project repository limited to `README.md`, never a full clone of the source tree. Create it with `git clone --filter=blob:none --sparse <repo remote> out/repo-review`, then `git -C out/repo-review sparse-checkout set README.md`. Write only `README.md` there.
7. Never initialize `out/repo-review/` as an empty repository and never force-push it: it is a real branch of the project repository, and a push from a history-less repository would delete the project source. If the sparse checkout cannot be created, stop and report instead of improvising another way to deliver the README.
8. Deleting wiki pages is allowed and is confined to `out/wiki-review/`: `git rm` a page there when it is obsolete or has moved elsewhere, such as a `README.md` left over from before the README moved to the project repository. List every deletion in the report so the user sees it in the diff before confirming.
9. Deletion never extends to the project repository. In `out/repo-review/` only `README.md` is ever added or modified, never deleted, and no other path is touched under any phrasing of the request.
10. Use HTTPS Git remotes for publishing when requested.
11. Never store, print, or document access tokens, credentials, or secrets.
12. Use credentials only through Git Credential Manager, existing Git credentials, environment variables handled without printing values, or another user-approved Git credential flow.
13. Always stop before commit and push.
14. Before publishing, show changed files, `git status`, and `git diff` for each review directory that has changes.
15. Commit and push only after explicit user confirmation, and push each affected repository to its own remote.

## Workflow

Steps 1 to 3 and 7 to 8 apply to every mode. Steps 4 to 6 write files and run only in `generate`: in `qa`, skip them entirely — no clone, no pull, no generation — and inspect the already generated files instead. In `publish`, skip them as well and go straight to steps 9 and 10.

1. Inspect the project context:
   - repository structure;
   - existing README or docs;
   - source files;
   - configuration files;
   - dependency manifests;
   - container, CI/CD, deployment files;
   - tests, evaluation scripts, metrics, model files;
   - data schemas, SQL, CSV/Parquet references, Pydantic/dataclass models.
2. Select the relevant templates from `references/`.
3. Build a short documentation plan listing:
   - documents to generate or update;
   - templates used;
   - sections populated in `AUTO`;
   - sections left as `SCAFFOLD` or `MANUAL_LINK`;
   - unresolved inputs required from humans.
4. Prepare the review working copies. Prepare only the ones the requested scope actually writes to: wiki pages need `out/wiki-review/`, the README needs `out/repo-review/`, the full set needs both. For each:
   - resolve its HTTPS repository URL when cloning or publishing is required, deriving it from the other remote by adding or removing `.wiki` when the prompt gave only one and the host supports it;
   - if its `.git` does not exist, create it: a normal clone for `out/wiki-review/`, a `README.md`-only sparse checkout for `out/repo-review/` as described in Publishing Targets rule 6;
   - if it exists, check for uncommitted local changes first. With a clean tree, run `git pull --rebase` before writing. With uncommitted changes, skip the pull entirely and write on the existing files: those changes are the user's manual review and must never be rebased, stashed, or discarded. Report that the pull was skipped and that the review copy may be behind its remote.
5. Generate vertical wiki documents first inside `out/wiki-review/`.
6. Generate or update `Home.md` last, so the index and the links reflect the pages actually generated, and `README.md` in `out/repo-review/`.
7. Run the QA checklist before finishing.
8. Report generated files, skipped sections, fallbacks, required manual follow-up, and sections the user should review manually.
9. Show changed files, `git status`, and `git diff` for every review directory with changes before any publishing action.
10. Wait for manual user review and explicit confirmation, then commit and push each affected repository to its own remote.

## Template Selection

Each output page has exactly one owning template. Never merge two templates into one page and never generate a page that no template owns.

| Output page | Owning template | Notes |
|---|---|---|
| `Home.md` | `references/0. Wiki Home.md` | Business context, scope, impacts, page index. Wiki. |
| `README.md` | `references/Template_readme.md` | Repository-root README of the project repository, written to `out/repo-review/`. Never a wiki page. |
| `Architettura.md` | `references/1. Architettura.md` | Mostly `MANUAL_LINK` to the official architecture folder. |
| `Datamodel.md` | `references/2. Datamodel.md` | Only when tables, schemas, datasets, SQL, CSV, Excel, Parquet, Pydantic models, dataclasses, ORM models, or vector-store collections exist. |
| `Governance.md` | `references/3. Governance Documentation.md` | AI compliance, trustworthy AI, privacy and security by design, code scanning. |
| `Test-strategy.md` | `references/4. Test strategy (Model evaluation and KPIs).md` | Only sections matching the model types actually present; omit ML or LLM/RAG blocks that do not apply. |
| `Risk-management.md` | `references/5. Risk Management.md` | Risk register, mitigation, incident response, BCP/DR, risk KPIs, pre-release checklist. |
| `Manutenzione-progetto.md` | `references/6. Manutenzione progetto.md` | Maintenance, FAQ, L1/L2/L3 support, diagnostic commands, monitoring, RACI, incident history. |
| `Glossario.md` | `references/7. Glossario.md` | Project-specific terminology. Always generated; falls back to the manual placeholder when no terminology emerges. |

This mapping describes the bundled template set. Replacing `references/` with another set replaces this table with the one that set defines: the rules below hold for any set.

Precedence rules:

1. `Home.md` is a landing page: business context, scope, impacts and the index of the vertical pages. It never restates the content of a vertical page — no risk register, no metric tables, no runbooks, no glossary entries. Each subject lives in exactly one page.
2. Generate a vertical page only when the project actually has the subject matter. Do not emit an empty `Datamodel.md` or `Test-strategy.md` just to complete the default set; state the omission in the final report instead.
3. `Glossario.md` is the exception to the previous rule: always generate it. When no project-specific terminology is deducible, keep the template fallback line instead of omitting the page.

## Language and Placeholders

- Template instruction blocks may be written in a different language than the output. The output language is the one declared by the template set, regardless of the language the templates are written in.
- Keep technical acronyms unchanged: RPO, RTO, SLA, MAPE, MAE, RMSE, F1, AUC-ROC, CVE, SAST, SCA, DAST, on-call, CAB.
- Approved deterministic tokens, to be left verbatim when the pipeline substitutes them: `{{project_name}}`, `{{owner}}`, `{{team}}`, `{{status}}`, `{{version}}`, `{{last_updated}}`, `{{ui_info}}`, `{{changelog}}`. `{{ui_info}}` and `{{changelog}}` are user-filled blocks in `Template_readme.md`: reproduce them unchanged and do not flag them as unresolved placeholders.
- Any other `{{...}}` token found in a template is a legacy variant: normalize it to the approved token with the same meaning before generating.
- Template instruction markers use one vocabulary: `[INSTRUCTION]`, `[FORMAT]`, `[EXAMPLE]`, `[FALLBACK]`, with or without bold. Treat doubled-bracket, plural, and localized spellings of the same markers as equivalent, and strip all of them from generated output.

## Glossary Rules

`Glossario.md`, generated from `references/7. Glossario.md`, documents project-specific terminology only. Build it in `AUTO` mode from the provided files.

1. Extract candidate terms from the workspace: class, function and module names, pipeline steps, table and column names, enum values and states, configuration keys, recurring domain words in README and business documents.
2. Include a term when it recurs across the provided files and carries a project-specific meaning, or when it is an internal acronym or proper name (component, pipeline, entity, state, role, data format).
3. Exclude generic industry vocabulary such as AI, KPI, MLOps, LLMOps, Ground Truth, Privacy by Design, Security by Design, Code Scanning, Risk Register, Sign-off, Out of Scope. Include such a term only when the project assigns it a specific meaning, and in that case document the project meaning instead of the textbook definition.
4. Target 8 to 25 entries. Below 8, re-check data model entities and pipeline steps before concluding. Above 25, keep only terms observable in more than one file or referenced by more than one wiki page.
5. Use one row per concept, with the canonical form in the term column and synonyms, language variants and code-level spellings listed as aliases in parentheses. Never create separate rows for aliases of the same concept.
6. Fill the source column with real, inspected locations: file path, module, table, or column. Do not invent paths.
7. Sort entries alphabetically by canonical term.
8. Never copy the bundled `[EXAMPLE]` glossary rows into generated documentation; they illustrate the format only.
9. If no project-specific terminology is deducible, keep the template fallback line instead of falling back to generic definitions.

## Frozen Templates

The bundled templates in `references/` are frozen and read-only. This skill never edits, rewrites, reformats, renames, adds, or deletes any file under `references/`, regardless of how the request is phrased.

1. Read templates to apply them. Never write to them.
2. If a template contains an error, an inconsistency, or a section that does not fit the project, do not fix it in place. Work around it for the current generation and report the problem in the final response so the user can decide.
3. If the user asks to update, improve, refactor, or align a template, decline the edit in one sentence, state that `references/` is frozen, and offer the alternative: describe the change so they can apply it manually, or have them explicitly lift the freeze for that request.
4. Never edit a template as a side effect of generating documentation, running QA, or resolving an inconsistency between pages.

The freeze protects the template set from the generator, not from its owner. `references/` is meant to be swapped: point the skill at another set of templates and the same engine applies them, provided each output page has exactly one owning template and the markers follow the vocabulary in Language and Placeholders.

## Default Output Set

When the user asks for complete project documentation, produce or update this set unless they specify a narrower scope:

- `out/wiki-review/Home.md`
- `out/wiki-review/Architettura.md`
- `out/wiki-review/Datamodel.md`
- `out/wiki-review/Governance.md`
- `out/wiki-review/Test-strategy.md`
- `out/wiki-review/Risk-management.md`
- `out/wiki-review/Manutenzione-progetto.md`
- `out/wiki-review/Glossario.md`
- `out/repo-review/README.md`

Generate `docs/wiki/` only when explicitly requested. If the repository already uses a different documentation layout and the user asks to preserve it, follow the existing layout and keep names consistent with local conventions.

## Multi-Agent Coordination

Multi-agent is the default for a complete documentation set, per Invocation Modes rule 3. Narrower work stays single-agent, and an explicit request for single-agent always wins. Never expand a narrow request into multi-agent generation on your own initiative because the repository looks large.

When multi-agent applies, delegate independent sections with clear ownership:

- README agent: `out/repo-review/README.md` and high-level technical summary.
- Wiki agent: wiki Home and final wiki aggregation.
- Data model agent: `Datamodel.md`.
- Architecture agent: `Architettura.md`.
- Evaluation agent: `Test-strategy.md`.
- Governance and risk agent: `Governance.md` and `Risk-management.md`.
- Maintenance agent: `Manutenzione-progetto.md`.
- Glossary agent: `Glossario.md`.
- QA agent: final consistency review only.

Tell subagents they are not alone in the codebase, must not revert changes made by others, and must keep their write scope limited to assigned files. Integrate their outputs centrally and resolve inconsistencies before finalizing.

In single-agent mode, perform the same workflow sequentially and keep the same logical ownership boundaries.

## Consistency Rules

- Generate the data model once, then summarize or link it from README and wiki.
- Generate test strategy once, then summarize or link it from README and wiki.
- Keep governance and risk partially populated from code when possible; otherwise keep structured placeholders and `LINK` markers.
- Keep architecture consistent between README, wiki, and architecture page.
- Do not produce two conflicting descriptions for the same component, table, model, command, or deployment path.
- `Home.md` gives business context and links the vertical pages; it never restates their tables, registers, metrics, runbooks, checklists, or glossary entries.
- Use the placeholder vocabulary defined in Language and Placeholders, plus `LINK` for manual links.
- Use the template set's fallback pattern when information cannot be inferred, naming the role that must supply it.
- Never invent environment activation commands. Emit `python -m venv`, `virtualenv`, `.venv`, `source .../activate`, or a Conda command only when the provided files document it; otherwise omit the activation line entirely.
- Mermaid `erDiagram` does not support `classDef` or the `:::` operator on entities. Encode the role of a table in its name suffix and add a legend below the diagram instead.
- Every calculated or derived data model field carries its formula or calculation rule when deducible from the files, and the approved manual fallback otherwise.

## QA Checklist

Before returning final output, verify:

- no internal instruction blocks remain in generated documents;
- no raw template markers or residue remain in generated documents, including doubled-bracket or plural marker spellings, `[link_to_md_file]`, `path/to/...`, sample-only text, or accidental notes;
- no unintended placeholder remains outside approved manual placeholders; every `{{...}}` token still present belongs to the approved list;
- all generated documentation is in the output language declared by the template set, even where the source template is written in another language;
- `Home.md` contains business context and the page index, not copies of vertical-page content;
- `Glossario.md` was generated, with real entries or the approved fallback line;
- every Mermaid diagram uses valid syntax for its diagram type and renders on the target wiki, with no `classDef` or `:::` inside `erDiagram`;
- README, wiki, and vertical documents agree on project purpose, stack, data model, models, commands, and deployment;
- governance and risk sections are populated from evidence where possible and otherwise clearly left as scaffold/manual links;
- test strategy sections are included only for model types actually present or explicitly requested;
- data model includes only tables, fields, and relationships supported by files;
- data model fields include a formula or calculation rule for calculated/derived fields when it is deducible from files; otherwise the approved manual fallback is used;
- the glossary contains only project-specific terminology extracted from the provided files, with no generic industry definitions, no example rows, one row per concept with aliases grouped, and a real source for every entry;
- commands are real commands found in the repository, not generic examples;
- setup instructions do not invent Python `venv`, `virtualenv`, `.venv`, or `source .../activate`; local environment activation is documented only when supported by the provided files;
- secrets, token values, credentials, and private URLs are not exposed;
- wiki internal links use page slugs, not repository-local paths;
- `Home.md` links all generated vertical pages and does not link the README;
- no `README.md` exists under `out/wiki-review/`, and `README.md` is present in `out/repo-review/` when it was in scope;
- `out/repo-review/` is a `README.md`-only sparse checkout with no modification, addition, or deletion other than `README.md` itself;
- every wiki page deleted from `out/wiki-review/` is intentional and listed in the report;
- Markdown links between wiki pages point to pages that exist or are created;
- no access token appears in remotes, docs, logs, generated content, or final response;
- `git status` and `git diff` are shown for every changed review directory before any commit;
- no file under `references/` was created, modified, or deleted;
- no commit or push happens without explicit user confirmation;
- final response lists generated files, unresolved inputs, sections requiring manual review, and any verification that could not be completed.
