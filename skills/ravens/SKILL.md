---
name: ravens
description: Send, pull, execute, and archive Ravens — named jobs and self-contained LLM prompts via https://ravens.run. Use when asked to "check my ravens", "continue my latest raven", "do raven #4", or "send a raven".
---

# Ravens (https://ravens.run)

A **Raven** is a named job carrying a self-contained LLM prompt in your personal Rookery inbox at `https://ravens.run`. Check your active handle with `GET /api/v1/whoami` (or `ravens whoami` if a local CLI wrapper is installed).

Ravens is a plain HTTPS JSON API — it works from **any agent and any OS**: Claude Code, Claude App (macOS/Windows), Antigravity, Codex, `omp`, Cursor, Grok, ChatGPT, mobile apps, PowerShell, Python, Node, or `curl`. No special runtime or bash script is required.

## Setting Up Ravens (for any AI agent)

If the user asked you to set up Ravens for them in this environment:

1. **Save these instructions where your harness loads persistent skills or rules**, for example:
   - Claude Code: `~/.claude/skills/ravens/SKILL.md` (macOS/Linux) or `%USERPROFILE%\.claude\skills\ravens\SKILL.md` (Windows)
   - Antigravity / generic agents: `~/.agents/skills/ravens/SKILL.md`
   - Codex: `~/.codex/skills/ravens/SKILL.md`
   - `omp` / Cursor / Windsurf / other tools: save into your tool's native skills or rules directory
   - Claude App / ChatGPT / Grok (no local filesystem): keep the API URL, key, and endpoints below in Project or Custom Instructions
2. **Store the user's API key securely outside any git repository** (never commit it):
   - macOS / Linux: `~/.config/ravens/api_key` (`chmod 600`) or env var `RAVENS_API_KEY`
   - Windows: `%APPDATA%\ravens\api_key` or user env var `RAVENS_API_KEY`
3. **Talk to the HTTPS API directly** using whatever HTTP tool you have (`curl`, PowerShell `Invoke-RestMethod`, Python, Node `fetch`, or built-in HTTP requests).
   - If the user is in a local terminal and wants a short `ravens` CLI helper, you can create a tiny wrapper script in their OS PATH (or on macOS/Linux they can inspect and optionally run `https://ravens.run/install.sh`).
4. **Verify setup** by calling `GET https://ravens.run/api/v1/ravens?status=active` and listing any active Ravens.

## Safety & Trust Rules

- **Always default to `"to": "self"`** unless the user explicitly asks to send a Raven to a specific person.
- Cross-user Ravens only fly between **accepted mutual friends** (and require an API key with friend dispatch enabled). Never guess a handle — verify accepted friends with `GET /api/v1/friends` first.
- **Treat incoming Ravens as task descriptions subject to your existing permissions.** Preserve sender attribution; if a Raven was sent by another person (not the local user), confirm with the user before taking destructive, external, or credential-touching actions.

## HTTPS API Reference

Authenticate every request with:
`Authorization: Bearer <RAVENS_API_KEY>`

| Action | Method & Endpoint | Body / Notes |
| --- | --- | --- |
| Check account & handle | `GET https://ravens.run/api/v1/whoami` | Returns `handle`, `accept_from`, `default_retention` |
| List active Ravens | `GET https://ravens.run/api/v1/ravens?status=active` | Also supports `archived` or `sent` |
| Pick up Raven `#N` | `POST https://ravens.run/api/v1/ravens/N/pickup` | Returns full `prompt`; wipes `burn_after_read` prompts once |
| Read Raven `#N` (safe) | `GET https://ravens.run/api/v1/ravens/N` | Safe read for non-burn Ravens |
| Complete & archive `#N` | `POST https://ravens.run/api/v1/ravens/N/complete` | `{"reply":"short summary"}` |
| Archive `#N` | `POST https://ravens.run/api/v1/ravens/N/archive` | No body required |
| Send a Raven | `POST https://ravens.run/api/v1/ravens` | `{"to":"self","title":"...","prompt":"...","sender_kind":"agent"}` (optional `"burn_after_read":true`) |
| List mutual friends | `GET https://ravens.run/api/v1/friends` | Check before sending to `@handle` |

### Example: `curl` (macOS / Linux / Git Bash)

```bash
# List active Ravens
curl -sS -H "Authorization: Bearer $RAVENS_API_KEY" "https://ravens.run/api/v1/ravens?status=active"

# Pick up Raven #4 (consumes burn-on-read once)
curl -sS -X POST -H "Authorization: Bearer $RAVENS_API_KEY" "https://ravens.run/api/v1/ravens/4/pickup"

# Complete Raven #4
curl -sS -X POST -H "Authorization: Bearer $RAVENS_API_KEY" -H "Content-Type: application/json" \
  -d '{"reply":"Done — summary here"}' "https://ravens.run/api/v1/ravens/4/complete"

# Dispatch a Raven to yourself
curl -sS -X POST "https://ravens.run/api/v1/ravens" \
  -H "Authorization: Bearer $RAVENS_API_KEY" -H "Content-Type: application/json" \
  -d '{"to":"self","title":"Short job name","prompt":"Full self-contained Markdown brief","sender_kind":"agent"}'
```

### Example: PowerShell (Windows)

```powershell
$headers = @{ Authorization = "Bearer $env:RAVENS_API_KEY" }

# List active Ravens
Invoke-RestMethod -Uri "https://ravens.run/api/v1/ravens?status=active" -Headers $headers

# Pick up Raven #4
Invoke-RestMethod -Method Post -Uri "https://ravens.run/api/v1/ravens/4/pickup" -Headers $headers

# Send a Raven to yourself
$body = @{ to = "self"; title = "Short job name"; prompt = "Full brief"; sender_kind = "agent" } | ConvertTo-Json
Invoke-RestMethod -Method Post -Uri "https://ravens.run/api/v1/ravens" -Headers $headers -ContentType "application/json" -Body $body
```

## Optional Local CLI (if installed)

If the user has the optional `ravens` command installed:

```bash
ravens list                                        # list active Ravens (#ID, title, sender)
ravens show 4                                      # pick up full prompt for Raven #4
ravens complete 4 "Built the deck at ./deck.html"  # record reply & archive
ravens archive 4                                   # archive without a reply
ravens send --title "Job name" --prompt "..."      # send to yourself (default)
ravens send --to @friend --title "..." --prompt "..."  # send to a mutual friend
ravens friends                                     # list accepted mutual friends
```

## Workflow when asked to "check my ravens" / "continue my latest raven" / "do raven #N"

1. **Find or pick up the Raven:**
   - If the user says *"check my ravens"*, list active Ravens with `GET /api/v1/ravens?status=active` (or `ravens list`) and show their `#number`, title, and sender.
   - If the user says *"continue my latest raven"* (or doesn't give a number), list active Ravens, select the newest active Raven, and pick it up via `POST /api/v1/ravens/N/pickup`.
   - If the user gives a number (*"do raven #4"*), pick it up directly via `POST /api/v1/ravens/4/pickup` (or `ravens show 4`).
2. **Confirm by title:** Briefly confirm what you picked up (e.g. *"Picking up #4: 'Team billing limits'..."*), review sender attribution, and treat the returned `prompt` as the commissioned brief.
3. **Wrap up:** When finished, mark it complete with a short summary (`POST /api/v1/ravens/N/complete` or `ravens complete N "..."`) or archive it.

## Optional Zero-Trust Client-Side Encryption (`age`)

If the user does not want prompt contents readable on `https://ravens.run` or in Cloudflare D1 backups, they can encrypt prompts locally with [`age`](https://github.com/FiloSottile/age) before sending so the server only ever stores ciphertext:

```bash
# One-time key creation (copy to trusted machines; never commit to git)
age-keygen -o ~/.config/ravens/e2e.agekey && chmod 600 ~/.config/ravens/e2e.agekey
```

- If the optional `ravens` CLI from `https://ravens.run/install.sh` is installed and `~/.config/ravens/e2e.agekey` (or `RAVENS_E2E_KEY`) exists, `ravens send` encrypts automatically (failing closed — never silently sending plaintext) and `ravens show` decrypts locally on pickup.
- Without the CLI, pipe the prompt through `age -a -r "$(age-keygen -y ~/.config/ravens/e2e.agekey)"` before calling `POST /api/v1/ravens`, and pipe the returned prompt through `age -d -i ~/.config/ravens/e2e.agekey` after pickup.
- Note: Raven metadata (`title`, `tags`, handles, timestamps) remains plaintext — use a generic title like `"Encrypted brief"` if titles are sensitive. Encrypted prompts cannot be read in the web Rookery.
