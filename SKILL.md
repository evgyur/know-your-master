---
name: know-your-master
description: "Builds a personalized OpenClaw onboarding profile through a structured interview and produces a practical playbook with commands, guardrails, and first automation tasks. Use when a user wants a deep, tailored introduction to OpenClaw instead of generic docs."
---

# /know-your-master

## Trigger
- User asks for a deep/personalized OpenClaw onboarding
- User says they want to "understand OpenClaw under me/my workflow"
- User wants a custom setup guide, not generic documentation

## Input
- User role and goals (founder/operator/dev/content/etc.)
- Current stack (Telegram/Discord, bots, cron, repos, infra)
- Time horizon (today / 7 days / 30 days)
- Risk tolerance (conservative / balanced / aggressive)

## Output Contract
1. `OPENCLAW_PROFILE.md` — profile of user context + constraints
2. `OPENCLAW_PLAYBOOK.md` — exact command paths + routines
3. `OPENCLAW_FIRST_7_AUTOMATIONS.md` — 7 highest-ROI automations
4. `OPENCLAW_ANTI_FUCKUP.md` — safety checklist before any prod action
5. `90-minute launch plan` — short execution sequence for day 1

## Workflow
```md
Know-Your-Master Progress:
- [ ] 1) Run focused interview (24 questions)
- [ ] 2) Classify priorities and risk profile
- [ ] 3) Build profile + playbook artifacts
- [ ] 4) Validate each recommendation against real constraints
- [ ] 5) Return launch plan + next checkpoint
```

1. Ask questions from [Interview Pack](references/interview.md) one by one (no batching).
2. Use [Output Artifacts](references/output-artifacts.md) to generate files.
3. Map every recommendation to real OpenClaw surfaces via [OpenClaw Capability Map](references/openclaw-capability-map.md).
4. Keep practical bias: fewer actions, higher impact, explicit owner and cadence.
5. End with day-1 plan and one measurable checkpoint.

## Quick Test Checklist
- [ ] Interview asked exactly 24 questions across all sections
- [ ] Every automation includes trigger + action + destination + failure mode
- [ ] Playbook has at least 10 concrete commands/flows
- [ ] Safety file includes pre-flight checks for cron/config/prod edits
- [ ] Day-1 plan fits in 90 minutes and is executable immediately

## Done Criteria
- [ ] Artifacts are personalized (not template-ish)
- [ ] Recommendations match current channels/tools
- [ ] At least 3 automations have measurable ROI in 14–30 days
- [ ] Risks and rollback steps are explicit

## Guardrails
- Never suggest automation without an owner and rollback path.
- Never route sensitive/private content to public channels.
- Avoid theory dumps: each section must end with concrete actions.
- If critical context is missing, ask before finalizing artifacts.

## References
- [Interview Pack](references/interview.md)
- [Output Artifacts](references/output-artifacts.md)
- [OpenClaw Capability Map](references/openclaw-capability-map.md)
