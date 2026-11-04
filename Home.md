> This page is generated from `docs/README.md` in the repository -- `docs/` is the canonical documentation. Direct wiki edits here are overwritten on the next publish; make changes in `docs/` by pull request.

# OpenCAM Framework documentation

The detailed, human-facing documentation. The [project README](https://github.com/ShamikM88/open-cam-framework/blob/main/README.md) is the landing page; this folder is
the reference. [`CLAUDE.md`](https://github.com/ShamikM88/open-cam-framework/blob/main/CLAUDE.md) is a different thing: the operating rules and engineering contracts that
Claude Code follows when it works in this repository.

## Start here

| If you want to... | Read |
| :--- | :--- |
| Understand how the pieces fit together, and the difference between running through Claude Code and running the Python scripts | [Architecture](https://github.com/ShamikM88/open-cam-framework/wiki/architecture) |
| Walk through a deal end to end with worked examples | [Workflows](https://github.com/ShamikM88/open-cam-framework/wiki/workflows) |
| Look up what a slash command asks for and writes | [Command reference](https://github.com/ShamikM88/open-cam-framework/wiki/commands) |
| Understand the collateral calculation workflow, its inputs, workbook outputs and policy use | [Collateral analysis](https://github.com/ShamikM88/open-cam-framework/wiki/collateral) |
| Use the analyst aids (information gaps, evidence audit, reading financials, policy fit, credit challenge and credit-risk review) | [Skills](https://github.com/ShamikM88/open-cam-framework/wiki/skills) |
| Know what a Claude Code skill may and may not be in this repository, and which are planned | [Skill design](https://github.com/ShamikM88/open-cam-framework/wiki/skill-design) |
| Understand the figures: ratios, covenants, the policy engine, spreading | [Financial model and policy engine](https://github.com/ShamikM88/open-cam-framework/wiki/financial-model) |
| Understand `state.json`, source manifests and persisted conventions | [Data model](https://github.com/ShamikM88/open-cam-framework/wiki/data-model) |
| Run or script the tools | [CLI reference](https://github.com/ShamikM88/open-cam-framework/wiki/cli-reference) |
| Customise templates or understand the exported documents | [Outputs and templates](https://github.com/ShamikM88/open-cam-framework/wiki/outputs) |
| Know where credentials go and which settings do anything | [Configuration](https://github.com/ShamikM88/open-cam-framework/wiki/configuration) |
| Run the tests, understand CI, coverage and mutation testing | [Testing and CI](https://github.com/ShamikM88/open-cam-framework/wiki/testing) |
| Know what must never be committed, and what the security layers are | [Security and confidentiality](https://github.com/ShamikM88/open-cam-framework/wiki/security) |
| Judge how far a generated memo can be trusted, and on what evidence | [AI assurance](https://github.com/ShamikM88/open-cam-framework/wiki/ai-assurance) |
| Understand the local live-model evaluation harness | [Evaluation](https://github.com/ShamikM88/open-cam-framework/wiki/evaluation) |
| Change the repository: rules, sources of truth, what must stay green | [Contributing](https://github.com/ShamikM88/open-cam-framework/wiki/contributing) |
| Record or read what an AI agent is doing on the repository: claims, status, outcomes, review findings | [Agent ledger](https://github.com/ShamikM88/open-cam-framework/wiki/agent-ledger) |
| Maintain it: verify, diagnose CI, triage mutation survivors, handle advisories, check readiness | [Operations runbook](https://github.com/ShamikM88/open-cam-framework/wiki/operations) |
| Fix an error message or a surprising result | [Troubleshooting](https://github.com/ShamikM88/open-cam-framework/wiki/troubleshooting) |
| Know why something is the way it is | [Design decisions](https://github.com/ShamikM88/open-cam-framework/wiki/decisions) |
| See the product definition behind MVP v1 - problem, users, scope, requirements, acceptance criteria | [MVP v1 PRD](https://github.com/ShamikM88/open-cam-framework/wiki/mvp-v1-prd) |

## Reading paths

- **An analyst using the framework:** [Architecture](https://github.com/ShamikM88/open-cam-framework/wiki/architecture) (the two ways to run it), [Workflows](https://github.com/ShamikM88/open-cam-framework/wiki/workflows), [Command reference](https://github.com/ShamikM88/open-cam-framework/wiki/commands), then [Troubleshooting](https://github.com/ShamikM88/open-cam-framework/wiki/troubleshooting) when something surprises you. [Financial model](https://github.com/ShamikM88/open-cam-framework/wiki/financial-model) explains every figure.
- **Someone deciding whether to trust the output:** [Architecture](https://github.com/ShamikM88/open-cam-framework/wiki/architecture#where-the-code-ends-and-the-model-begins), then [AI assurance](https://github.com/ShamikM88/open-cam-framework/wiki/ai-assurance), then [Evaluation](https://github.com/ShamikM88/open-cam-framework/wiki/evaluation) and the [project status](#project-status).
- **A contributor:** [Contributing](https://github.com/ShamikM88/open-cam-framework/wiki/contributing), [Testing and CI](https://github.com/ShamikM88/open-cam-framework/wiki/testing), [Security](https://github.com/ShamikM88/open-cam-framework/wiki/security) and [Design decisions](https://github.com/ShamikM88/open-cam-framework/wiki/decisions).
- **Tracing a product decision to its delivery evidence:** [MVP v1 PRD](https://github.com/ShamikM88/open-cam-framework/wiki/mvp-v1-prd) for what was decided and why, then [Design decisions](https://github.com/ShamikM88/open-cam-framework/wiki/decisions) for the principles behind it, then the pull requests each page cites.
- **A maintainer:** [Operations runbook](https://github.com/ShamikM88/open-cam-framework/wiki/operations), with [Testing and CI](https://github.com/ShamikM88/open-cam-framework/wiki/testing) for what each check means and [Evaluation](https://github.com/ShamikM88/open-cam-framework/wiki/evaluation) before running anything that spends money.

## What is in this folder

The pages are listed in reading order: how it works, how to use it, what it produces, how it is checked, how it is changed and run, and why it is the way it is.

| Document | Contents |
| :--- | :--- |
| [architecture.md](https://github.com/ShamikM88/open-cam-framework/wiki/architecture) | The idea, the two execution modes (authentication, billing, what stays local), the pipeline, where code ends and the model begins, and the annotated repository map |
| [workflows.md](https://github.com/ShamikM88/open-cam-framework/wiki/workflows) | Worked synthetic examples: calibration, research, spreading, policy checking, assembly and export, review, resuming a deal |
| [commands.md](https://github.com/ShamikM88/open-cam-framework/wiki/commands) | The slash commands: inputs, outputs, state written, failure modes, cost and security |
| [collateral.md](https://github.com/ShamikM88/open-cam-framework/wiki/collateral) | End-to-end collateral analysis: input ownership, deterministic calculation, recorded results, workbook columns, policy ground truth and RV sensitivity |
| [skills.md](https://github.com/ShamikM88/open-cam-framework/wiki/skills) | The analyst skills that ship with the framework: what each does and runs, what they never do, and how to use them safely |
| [skill-design.md](https://github.com/ShamikM88/open-cam-framework/wiki/skill-design) | Skills: the taxonomy, how they are invoked, why none is input to the Maker or the Checker, the single command-and-skill inventory, the planned first tranche and what is deferred |
| [financial-model.md](https://github.com/ShamikM88/open-cam-framework/wiki/financial-model) | Financial terms and ratios with worked numbers, N/A and UNRESOLVABLE, covenants, the downside case, what the policy engine decides |
| [formula-register.md](https://github.com/ShamikM88/open-cam-framework/wiki/formula-register) | The reviewable page of every computed metric: formula, unit, edge rules, implementation reference, basis and status, per stable F-NNN id |
| [rules-register.md](https://github.com/ShamikM88/open-cam-framework/wiki/rules-register) | The policy-engine and checks rules, source and implementation references, and their test-coverage status by stable R-POL IDs |
| [glossary.md](https://github.com/ShamikM88/open-cam-framework/wiki/glossary) | Short definitions of abbreviations and terms used in the UK credit workflows |
| [data-model.md](https://github.com/ShamikM88/open-cam-framework/wiki/data-model) | `state.json`, its keys and versioning, the two raw-figure stores, sources, persisted conventions |
| [cli-reference.md](https://github.com/ShamikM88/open-cam-framework/wiki/cli-reference) | Every script's usage, flags, output and exit status; the headless pipeline |
| [outputs.md](https://github.com/ShamikM88/open-cam-framework/wiki/outputs) | What a run produces: the `.docx` rendering rules, the workbook layout, the research brief, templates |
| [configuration.md](https://github.com/ShamikM88/open-cam-framework/wiki/configuration) | Every config file and environment variable, which `settings.json` keys are read, credentials |
| [testing.md](https://github.com/ShamikM88/open-cam-framework/wiki/testing) | How the suite is organised and what a green run means, static analysis, coverage, CI, mutation testing, the test-count badge, the contract tests |
| [security.md](https://github.com/ShamikM88/open-cam-framework/wiki/security) | The security layers and which are settings rather than files, what crosses a boundary, untrusted content, confidential paths, the PII scan |
| [ai-assurance.md](https://github.com/ShamikM88/open-cam-framework/wiki/ai-assurance) | What code guarantees, what the tests show, what the prompts only expect, what live evaluation has not shown, what stays with a person |
| [evaluation.md](https://github.com/ShamikM88/open-cam-framework/wiki/evaluation) | The evaluation harness: what it can and cannot show, reading a result, baselines, cost and safety, how its runner works |
| [contributing.md](https://github.com/ShamikM88/open-cam-framework/wiki/contributing) | Sources of truth, keeping documentation aligned, synthetic data, confidentiality, testing expectations, state compatibility, snapshots, security review, prompt-change boundaries, pull-request sequencing |
| [agent-ledger.md](https://github.com/ShamikM88/open-cam-framework/wiki/agent-ledger) | How AI agents record their work on issue #245: the CLAIM, STATUS and OUTCOME entries, evidence marks, finding ids, independent review, and what an entry never contains |
| [operations.md](https://github.com/ShamikM88/open-cam-framework/wiki/operations) | The maintainer runbook: full-suite verification, the badge, diagnosing CI, coverage and mutation reports, dependencies and advisories, documentation upkeep, live-evaluation boundaries, a readiness checklist |
| [troubleshooting.md](https://github.com/ShamikM88/open-cam-framework/wiki/troubleshooting) | Error messages, rejection reasons and surprising results, with fixes |
| [decisions.md](https://github.com/ShamikM88/open-cam-framework/wiki/decisions) | The durable design decisions, each with context, choice, rationale and consequences |
| [mvp-v1-prd.md](https://github.com/ShamikM88/open-cam-framework/wiki/mvp-v1-prd) | The product requirements behind MVP v1, reconstructed from its pull requests and decisions: problem, objectives, scope, requirements and acceptance criteria, validation status, risks and limitations, with the pull-request chronology in its own evidence appendix |
| [move-ledger.md](https://github.com/ShamikM88/open-cam-framework/wiki/move-ledger) | Migration record: where every block of the old README and `CLAUDE.md` went |

Parts of these pages (marked at the point where they start) were moved from the README and `CLAUDE.md` rather than
rewritten; the examples on them are real runs of the synthetic deal in `docs/examples/synthetic_co/`, re-run by
the tests.

## Where each kind of fact is authoritative

Documentation describes the system; it does not define it. When a page and its source disagree, the source wins
and the page is a bug.

| Information | Authoritative source | Where it is explained |
| :--- | :--- | :--- |
| Command-line flags and their behaviour | The script itself (`python scripts/<name>.py --help`) | [CLI reference](https://github.com/ShamikM88/open-cam-framework/wiki/cli-reference) |
| Slash-command behaviour | `.claude/commands/*.md` (the inventory in `config/skills_registry.md`) | `README.md`, `CLAUDE.md` |
| Which commands and skills exist, how each is invoked, and what a skill may be | `config/skills_registry.md`, and `.claude/skills/<name>/SKILL.md` for each skill | [Skill design](https://github.com/ShamikM88/open-cam-framework/wiki/skill-design) |
| Agent behaviour | `agents/underwriter_agent.md`, `agents/risk_reviewer_agent.md` | [Architecture](https://github.com/ShamikM88/open-cam-framework/wiki/architecture) |
| The interactive Checker (its tools and how it is started) | `.claude/agents/risk-reviewer.md` and `.claude/commands/review.md` | [AI assurance](https://github.com/ShamikM88/open-cam-framework/wiki/ai-assurance#where-the-enforcement-runs-matters) |
| Financial semantics | The implementation (`scripts/spreading_builder.py`, `scripts/policy_engine.py`, `scripts/policy_checks.py`) and its tests | [Financial model](https://github.com/ShamikM88/open-cam-framework/wiki/financial-model) |
| State schema and versioning | `scripts/state_manager.py` and its tests | [Data model](https://github.com/ShamikM88/open-cam-framework/wiki/data-model) |
| CI jobs and their rules | `.github/workflows/*.yml` and `tests/test_ci_workflow.py` | [Testing and CI](https://github.com/ShamikM88/open-cam-framework/wiki/testing) |
| Tool settings, coverage floors, mutation scope | `pyproject.toml` | [Testing and CI](https://github.com/ShamikM88/open-cam-framework/wiki/testing) |
| Security controls | The workflow files, `.gitignore` and the repository settings | [Security](https://github.com/ShamikM88/open-cam-framework/wiki/security), `CLAUDE.md` |
| Which settings are read | The code that reads `config/settings.json` | [Configuration](https://github.com/ShamikM88/open-cam-framework/wiki/configuration) |
| The GitHub Wiki's content | `docs/` -- the wiki is generated from it and overwritten on every publish; never edit the wiki | [Operations](https://github.com/ShamikM88/open-cam-framework/wiki/operations#publishing-the-wiki) |
| Rules Claude Code must follow when changing the repository | `CLAUDE.md` | `CLAUDE.md` |

Some facts are repeated on purpose (a flag in a quick start, a rule in `CLAUDE.md` and the page that explains
it). A few of those repetitions are checked by tests, so a rename or removal fails CI with the file and line:
every `--flag` a document tells a reader to pass, every relative link and heading anchor, every `Guideline N` /
`Audit Checklist item N` reference, the headings that code and commands cite by name, the figures and messages the
worked examples quote, the inventory of commands and skills, the settings documented as read or inert, the CI jobs the pages
name, the repository paths they cite and the schema version the data-model page shows
([the contract tests](https://github.com/ShamikM88/open-cam-framework/wiki/testing#the-contract-tests)).

## Project status

*As of 2026-10-09.* No live model evaluation has produced a result: the harness is built, and the two one-call
smoke-test attempts so far were rejected by the API for insufficient credit before any output, so there is no baseline
(issue #151). The first successful run and first baseline are deliberate, manual steps, and prompt hardening is
gated on them (issue #150). This section is the only
dated status in the documentation; the [evaluation guide](https://github.com/ShamikM88/open-cam-framework/wiki/evaluation) describes how the harness works and does
not depend on it.

## Keeping the documentation current

- Change the source first, then the page that explains it, in the same pull request.
- Put a rule Claude Code must obey in `CLAUDE.md`; put an explanation, example or reference here.
- Use synthetic names and figures in examples (for instance "Synthetic Co", `0.20%`); never real borrower data.
- Do not add dated or volatile statements to evergreen pages; put them under [Project status](#project-status)
  or in the tracking issue.
- A new page is linked from this index, or the link test fails.
