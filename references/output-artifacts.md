# Output Artifacts Template

## 1) OPENCLAW_PROFILE.md

Sections:
- Role Snapshot (кто пользователь в работе)
- Priority Stack (что важно сейчас)
- Constraints (безопасность, приватность, каналы)
- Noise Policy (когда молчать, когда писать)
- Risk Profile (conservative/balanced/aggressive)
- 14/30-day success metrics

## 2) OPENCLAW_PLAYBOOK.md

Sections:
- Daily Ops (утро/день/вечер)
- Incident Flow (детект → алерт → действие → verify)
- Cron Hygiene (preflight, dedupe, delivery mode)
- Messaging Rules (куда можно/нельзя)
- Deployment Checklist (runtime path, build, restart, verify)

## 3) OPENCLAW_FIRST_7_AUTOMATIONS.md

For each automation include strictly:
- Name
- Trigger (time/event)
- Action (exact)
- Destination (chat/channel/session)
- Failure signal
- Rollback/disable path
- Expected ROI (time/risk/revenue)

## 4) OPENCLAW_ANTI_FUCKUP.md

Mandatory checklists:
- Before config changes
- Before cron changes
- Before public posting
- Before production edits
- Before gateway restart

## 5) 90-minute launch plan

Format:
- 0–15m: Setup/validation
- 15–45m: 2 high-ROI automations
- 45–75m: one reliability guard
- 75–90m: test + rollback drill + checkpoint

Final line:
- "Checkpoint in 24h: <what metric should move>"
