# Codex Collaboration Coach

Codex Collaboration Coach is a Codex skill for turning rough user intent into a safe, executable, and verifiable collaboration flow.

It is designed for moments when a user knows broadly what they want Codex to help with, but the task is still vague, source-dependent, risky, or hard to evaluate.

This repository is arranged for public sharing:

```text
SKILL.md
agents/openai.yaml
references/
examples/
```

The repository root is the actual Codex skill directory. The skill invocation name is `codex-collaboration-coach`.

## 中文介绍

很多新手不是“不愿意提供上下文”，而是不知道 AI 到底需要什么上下文。

他们可能只会说：

- “帮我做一下这个。”
- “帮我优化一下。”
- “我有个想法，不知道怎么开始。”
- “按这个模板生成一版。”
- “你先判断需要什么资料。”

**Codex Collaboration Coach** 做的不是让用户填一张长 SPEC 表，而是作为一个协作教练，先把粗糙意图塑造成可执行流程：判断任务是否清楚、资料是否足够、风险是否可控、输出形态是否明确、什么才算完成，以及该直接做、先计划、先盘点资料、先澄清，还是只做评审。

它会优先让 Codex 自己查可访问资料，而不是把负担推给用户；只问 1-3 个真正会影响方向的问题；并且明确区分已确认事实、基于材料的推断、默认假设和未知项。

换句话说，这个 skill 不是更复杂的 prompt 模板，而是帮助用户以更低成本激发 Codex 能力的协作入口。

## What It Does

- Infers the likely task shape from rough user intent.
- Checks what context and source materials Codex can inspect first.
- Builds a minimal work item only when useful.
- Offers low-friction A/B/C choices instead of long questionnaires.
- Separates confirmed facts, material-based inference, assumptions, and unknowns.
- Detects high-risk work and recommends plan-first or review-only modes.
- Defines done-when criteria and validation before substantial execution.
- Suggests reusable-context capture only when the rule is likely to matter again.

## When To Use

Use this skill when a user request is:

- rough or underspecified;
- exploratory;
- dependent on missing context or source materials;
- risky or high-impact;
- hard to evaluate;
- missing success criteria;
- likely to benefit from task shaping before execution.

It is intentionally not limited to code. It can shape work involving documents, research, design, planning, analysis, prototypes, reviews, automation, and decision support.

## Quick Start

After installing the skill, try:

```text
Use $codex-collaboration-coach to help me shape this task before executing it: I want Codex to help improve our onboarding flow, but I am not sure what materials I should provide or what done should mean.
```

For Chinese users:

```text
请使用 codex-collaboration-coach，先帮我把这个任务塑形成可执行流程：我想让 Codex 帮我优化一个需求文档，但我不确定应该提供哪些资料、哪些地方有风险、做到什么算完成。
```

## Installation

Install from the repository root:

```text
https://github.com/Byebai13/codex-collaboration-coach
```

The root contains `SKILL.md`, `agents/`, `references/`, and `examples/`, so installers that expect a skill at repository root can use this repository directly.

## Repository Contents

- `SKILL.md`: short trigger, mode-selection, workflow, and output contract for Codex.
- `agents/openai.yaml`: UI metadata for the skill.
- `references/interaction-principles.md`: interaction principles for low-friction collaboration.
- `references/task-shaping-playbook.md`: how to infer task shape, choose execution mode, and define done-when criteria.
- `references/evidence-inventory.md`: how to inventory available, missing, conflicting, and stale evidence.
- `references/risk-rubric.md`: how to classify low, medium, and high-risk tasks.
- `references/response-patterns.md`: reusable response patterns for clarification, evidence inventory, risky tasks, work items, and final summaries.
- `examples/rough-request.md`: a sample rough request and how the skill should shape it.

## License

MIT. See [LICENSE](LICENSE).
