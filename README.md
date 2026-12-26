# Skills

Reusable skills for coding agents.

## [call-models](skills/call-models/SKILL.md)

Ask another model a question, get an independent review, or compare two opinions. The calling agent supplies the context, runs the other model's CLI, and checks the findings.

> Ask Claude and Gemini to review my staged changes independently. Check each finding against the diff and tell me which issues should block the merge.

### Install

Copy [the call-models folder](skills/call-models) into your project's `.agents/skills/` for Codex or `.claude/skills/` for Claude Code. Start a new session in the project.

You only need the CLIs you want to call. Sign in to Claude Code (`claude`), OpenAI Codex (`codex`), or Google Antigravity (`agy`) before using it as a reviewer. Each call uses the target CLI's own account and may incur charges. Only share material you can send to that provider.

## [ravens](skills/ravens/SKILL.md)

Use [ravens.run](https://ravens.run) to hand a task from one agent to another. Send yourself a brief from your phone, then ask your coding agent to pick it up at your desk.

> Send me a Raven with the bug report, steps to reproduce it, and the fix we agreed on.

> Pick up my latest Raven and start working on it.

### Install

Copy [the ravens folder](skills/ravens) into your project's `.agents/skills/` for Codex or `.claude/skills/` for Claude Code. Set `RAVENS_API_KEY` outside the repository using a key from [ravens.run](https://ravens.run). Start a new session and ask “Check my Ravens”.
