# Skills

Reusable skills for coding agents.

## [call-models](skills/call-models/SKILL.md)

Ask another model a question, get an independent review, or compare two opinions. The calling agent supplies the context, runs the other model's CLI, and checks the findings.

> Ask Claude and Gemini to review my staged changes independently. Check each finding against the diff and tell me which issues should block the merge.

### Install

Copy [the call-models folder](skills/call-models) into your project's `.agents/skills/` for Codex or `.claude/skills/` for Claude Code. Start a new session in the project.

You only need the CLIs you want to call. Sign in to Claude Code (`claude`), OpenAI Codex (`codex`), or Google Antigravity (`agy`) before using it as a reviewer. Each call uses the target CLI's own account and may incur charges. Only share material you can send to that provider.
