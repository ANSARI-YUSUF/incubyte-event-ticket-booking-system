# AI Session History

This folder contains the curated AI session history behind the **EventHub — Event Ticket Booking System** project, exported from Antigravity's local conversation logs and filtered down to the **200 most important steps** (all user prompts, assistant responses, code creation/edits, subagent checks, checkpoint, and key test/build/git commands), with credentials redacted (see below).

## Session

| | |
| --- | --- |
| Tool | Google Antigravity |
| Model | Gemini (Antigravity) |
| Session ID | `17a9eebb-ccce-47c1-b580-4a103620fcc0` |
| Subagent ID | `5a9dad07-0fcc-4645-a9c3-1ef5052f2710` (`browser` UI inspector) |
| Date | 13 December 2026 |
| Project | EventHub — Event Ticket Booking System |

## Files

| File | Format | Records | Contents |
| --- | --- | --- | --- |
| `aiagent-session-01-transcript.jsonl` | JSONL | 200 | Curated compact transcript (top 200 important steps in chronological order) |
| `aiagent-subagent-01-transcript.jsonl` | JSONL | 6 | Transcript from the `browser` subagent used to inspect the live frontend UI |
| `manifest.json` | JSON | — | Machine-readable metadata and record counts for this export |

## Format

Each line is a JSON object exported from Antigravity's `.system_generated/logs/` store:

- **Common fields:** `step_index`, `source`, `type`, `status`, `created_at`, `content`, `model`, `input_tokens`, `cache_read_tokens`, `output_tokens`, `tool_calls`, `truncated_fields`, `exit_code`, `thinking`, `error`, and `media`.
- **Record types (`type`):** `USER_INPUT`, `PLANNER_RESPONSE`, `GENERIC`, `SYSTEM_MESSAGE`, and `CHECKPOINT`.

To browse just the user prompts from the session in PowerShell:

```powershell
Get-Content "AI usage/aiagent-session-01-transcript.jsonl" |
  ForEach-Object { $_ | ConvertFrom-Json } |
  Where-Object { $_.type -eq "USER_INPUT" } |
  ForEach-Object { $_.content }
```

## Redactions

Credentials and secrets were replaced with `[REDACTED]`:
- JWT signing secret fallback
- Seeded admin password
- Seeded demo customer and organizer passwords

No other content was altered.
