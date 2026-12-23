# Set up JudgeKit with a coding agent

Start Claude Code, Codex, OpenCode, Gemini CLI or another coding agent and paste this:

```text
Clone and set up JudgeKit (online judge platform) for local development.

1. git clone https://github.com/hletrd/JudgeKit.git && cd JudgeKit
2. Run `bash scripts/setup.sh` (or `bash scripts/setup.sh --defaults` for non-interactive)
3. Run `npm run dev` to start on http://localhost:3000
4. Log in with admin / admin123

Do NOT build Docker judge images. They are only needed for submission judging, not for running the web app.
```
