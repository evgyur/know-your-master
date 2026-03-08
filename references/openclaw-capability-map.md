# OpenClaw Capability Map (Practical)

Use this map to avoid abstract recommendations.

## Core execution surfaces
- `cron` — recurring and one-shot automations
- `message` — proactive sending and channel actions
- `sessions_spawn` — heavy tasks in isolated runs
- `sessions_send` — cross-session delivery
- `gateway` — config/restart/update flows
- `browser` / `web_fetch` — data collection and UI actions

## Safety-critical mappings
- Reminder workflows -> `cron` (isolated + announce/none as needed)
- "Only alert on failure" -> `delivery.mode=none` + explicit incident send logic
- Public posting -> explicit approval + allowlisted targets
- Config changes -> schema lookup first, then patch/apply with restart note

## High-ROI starter automations
1. Quiet health check (alerts only)
2. Deadline risk alerts (<24h)
3. Daily KPI snapshot to one owner chat
4. Error dedupe guard (6h)
5. Weekly cleanup/report compaction
6. One-shot reminders with context
7. Release/watchdog notifier

## Anti-patterns
- "Everything is OK" spam
- No rollback instruction in automation
- Missing target/channel guard
- Main-session cron when isolated run is enough
- Long reports when user requested concise alerts
