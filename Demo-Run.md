# Demo: Agents (Claude Code & OpenCode)

Point Claude Code or OpenCode at a runhug OpenAI-compatible URL — same backend you deploy or run locally.

![Agents demo](https://raw.githubusercontent.com/openhat-security/runhug/main/assets/screenshots/run.gif)

## Try it yourself

### 1. Claude Code

```bash
runhug start claude --no-launch --yes --base-url http://127.0.0.1:11434/v1 --model qwen3:8b
# drop --no-launch once `claude` is on PATH to launch Claude Code through the bridge
```

### 2. OpenCode

```bash
runhug start opencode --dry-run --yes --base-url http://127.0.0.1:11434/v1 --model qwen3:8b
# omit --dry-run to write ~/.config/opencode/opencode.json and launch `opencode`
```

Use your RunPod / GCP / registry model instead of `--base-url` when a deployment is current.

← [All demos](Demos) · [Chat REPL](Demo-Chat) · [Setup](Setup)
