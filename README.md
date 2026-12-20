# research-copilot-skills

An [Agent Skills](https://agentskills.io)-compatible skill stack for AI
coding agents (Claude Code, Codex, and others that read `SKILL.md`),
covering the recurring writing-and-judgment workflows of a researcher's life:

1. **paper-master** — develop, diagnose, revise, and review scientific
   manuscripts. Modes: `author` (draft your own paper), `reviewer`
   (journal referee report or advisor feedback on a student's draft, with
   JCP/JFM/CPC profiles), `revision` (assess a revised manuscript, or edit
   directly as co-author with a change log). Ships with the user's
   representative JCP papers as a style baseline under
   `paper-master/references/`.
2. **proposal-master** — turn calls, early ideas, and drafts into coherent,
   reviewable funding proposals (architect / diagnose / rewrite / red-team).
3. **report-master** — write and revise Chinese academic reports from a
   topic, papers, notes or results. Develop the central question through
   theory, comparisons and interpretation of evidence.
4. **research-architect** — assess whether an idea is worth doing; turn a
   method combination into a defensible question, killer examples, and a
   minimum publishable study.
5. **slide-storyteller** — turn proposals, papers, and plans into page-level
   presentation narratives and timed scripts.

Each skill starts with the requested deliverable. Local edits stay local.
For substantive work, the entry point selects the relevant workflow and
checks. Review findings, scores and extra deliverables depend on the request.

Preserve scientific meaning, distinguish targets from results and never
fabricate citations or evidence. When assessing novelty, combine domain
knowledge with an active literature search and report remaining uncertainty.

## Layout

```
skills/
├── paper-master/
│   ├── SKILL.md
│   ├── examples/             # few-shot judgment cases
│   └── references/           # modes, journal profiles and exemplar papers
├── proposal-master/          # SKILL.md + examples/ + references/metric-designer.md
├── report-master/            # SKILL.md + examples/ + references/development.md
├── research-architect/       # SKILL.md + examples/
├── slide-storyteller/        # SKILL.md + examples/ + references/compression.md
└── shared/                   # cross-skill guidance referenced as ../shared/*.md
```

## Install

### Claude Code (plugin)

```sh
claude plugin marketplace add vavrines/research-copilot-skills
claude plugin install research-copilot@research-copilot-marketplace
```

### Claude Code / Codex / generic agents (symlink install)

```sh
git clone https://github.com/vavrines/research-copilot-skills.git
cd research-copilot-skills
./install.sh                 # installs for claude, codex, and ~/.agents/skills
./install.sh claude          # or pick specific targets: claude | codex | agents
```

The script symlinks each skill (plus `shared/`, which the skills reference
via relative paths) into `~/.claude/skills/`, `~/.codex/skills/`, and
`~/.agents/skills/`.

### Manual

Copy all of `skills/` (including `shared/`) into your agent's skills
directory (`~/.claude/skills/`, `~/.codex/skills/`, or a project's
`.claude/skills/`). The `shared/` directory must sit next to the skills.

## Updating

- **Symlink install** — run `git pull` to update existing skills. When a
  release adds a skill, rerun `./install.sh` with your original targets
  to create the new link.
- **Claude Code plugin**:
  ```sh
  claude plugin marketplace update research-copilot-marketplace
  claude plugin update research-copilot@research-copilot-marketplace
  ```
- **Manual copy**: copy the updated `skills/` over the old one.

In all cases, start a new agent session for changes to take effect —
already-running sessions keep the skill content they loaded at start.

## Usage

Once installed, the skills trigger automatically on requests like:

- "帮我规划/起草这篇论文的方法部分" / "draft the introduction for this paper"
- "review this draft from my student and write feedback"
- "revise this manuscript as a co-author and summarize the changes"
- "Use paper-master in reviewer mode, JCP profile; assess contribution first"
- "写一篇关于稀薄气体流动中连续介质假设适用范围的中文学术报告。"
- "use research-architect to check whether this combination is necessary"
- "turn this proposal into a 3-minute leadership briefing"

### Assessing readiness

The [shared rubric](skills/shared/research-rubric.md) distinguishes whether
an idea is worth testing, a proposal is feasible and worth funding, or a
manuscript's claims are supported by completed work. Assessments are
qualitative by default. The [scoring procedure](skills/shared/research-scoring.md)
applies only on explicit request or when a review form requires scores.
By default, totals exclude criteria that do not apply (N/A)
or cannot be judged from the supplied evidence (Unknown). A decisive flaw
takes precedence over the total.

### Choosing the scope

Choose the skill by the work requested, even when the same source material
could support several deliverables. The examples below illustrate how to
choose a mode or check. Historical cases are optional.

| Request | Skill | Relevant guidance |
| --- | --- | --- |
| 这份指南我想报青年科学家，研究内容怎么设计？ | `proposal-master` | Architect |
| 现在这个本子偏能力建设，科学问题不够深。 | `proposal-master` | Diagnose · [Scientific depth](skills/proposal-master/examples/01-scientific-depth-vs-capability.md) |
| 指标太泛，哪些数字能放到考核页？ | `proposal-master` | [Metric design](skills/proposal-master/references/metric-designer.md) · [Baselines](skills/proposal-master/examples/03-metric-baseline-closure.md) |
| 只有一个题目，帮我写一篇中文学术报告。 | `report-master` | [Develop a topic](skills/report-master/examples/01-topic-to-argument.md) |
| 这份研究进展写得像实验记录，帮我把结果背后的原因和局限讲透。 | `report-master` | [Interpret results](skills/report-master/examples/02-records-to-discussion.md) |
| 这篇稿子值不值得投 JCP？ | `paper-master` | Reviewer · [Journal profiles](skills/paper-master/references/journal-profiles.md) |
| 证明是否真的支撑 superiority claim？ | `paper-master` | [Proof scope](skills/paper-master/examples/02-proof-to-claim-audit.md) |
| 二审只剩两个问题，帮我写最终审稿意见。 | `paper-master` | Revision · [Final-round review](skills/paper-master/examples/03-final-round-review.md) |
| Lean + SINDy 是不是好方向？需要哪些例子才能证明必要性？ | `research-architect` | [Necessity and discriminating tests](skills/research-architect/examples/01-lean-sindy-necessity.md) |
| 把这份项目材料改成 3 分钟局长汇报，背景别太多。 | `slide-storyteller` | [Timed briefing](skills/slide-storyteller/examples/01-three-minute-leadership.md) |

## Automated checks

The [Validate skills workflow](.github/workflows/validate.yml) runs on
pushes and pull requests. It parses each skill's YAML frontmatter, checks
the name against its directory, follows local Markdown links and skill
resource paths, and checks the evaluation fixtures. It also compares the
skill directories with the paths in [plugin.json](.claude-plugin/plugin.json)
and verifies the marketplace entry.

The installer runs under a temporary `HOME`. The checks verify that Claude
Code, Codex and generic agents can read the installed skills and shared
resources. CI needs no model credentials and makes no model calls.

Run the same checks locally with Python 3.10+ from the repository root.

```sh
python3 -m pip install -r evals/requirements.txt
python3 evals/run.py
```

## Evaluations

For model evaluations, use a signed-in Codex CLI. A full run uses one
ephemeral session per behavior case plus one for routing and one for
grading (up to three at once). These sessions consume model quota.
Run one suite to narrow a failure. The optional JSON report contains
each prompt, answer, expected route or checks, verdict and rationale.
Git ignores `evals/latest.json`.

```sh
python3 evals/run.py --live --output evals/latest.json
python3 evals/run.py --live --suite routing
python3 evals/run.py --live --suite paper-master
```

- [Routing](evals/routing.yaml) tests how well names and descriptions
  distinguish the requested deliverable, including requests that should
  select `none`. Python compares the selections with held-out labels.
  Native plugin discovery is outside the scope of this test.
- Behavior cases live in `evals/<skill-name>.yaml`. Each prompt gets a
  fresh read-only session with a temporary copy of this checkout's
  `skills/`. A separate session grades the answers against the withheld
  checks. Inspect the answers when a judgment is debatable. Both answers
  and judgments can vary between runs.

Exit codes are 0 for success, 1 for failed cases and 2 for invalid inputs
or execution errors. Keep cases distinct from the teaching examples under
`skills/`. Give each case a unique `id`, a realistic `prompt` and either an
`expected` route or a list of observable `checks`.

## Extending

Keep core principles and selection criteria in `SKILL.md`. Put substantial
mode-specific guidance in the owning skill's `references/`. Use `skills/shared/`
for checks that multiple skills use, such as claim strength, evidence status,
closure, risk and readiness. Link each resource where the decision to read it
arises. Add judgment cases under the relevant skill's `examples/` following
the [few-shot policy](skills/shared/few-shot-policy.md).

## License

MIT — see [LICENSE](LICENSE).
