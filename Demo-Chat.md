# Demo: Chat (`runhug run`)

The built-in runhug CLI chat — OpenAI-compatible completions with streaming, sessions, and tools.

![Chat demo](https://raw.githubusercontent.com/openhat-security/runhug/main/assets/screenshots/chat.gif)

## Try it yourself

### One-shot

```bash
runhug run -q 'Say hello from runhug in one short sentence.' \
  --base-url http://127.0.0.1:11434/v1 --model qwen3:8b --yes --new
```

### Interactive REPL

```bash
runhug run --yes
# against the current registry / remote model:
runhug run
```

← [All demos](Demos) · [Agents](Demo-Run) · [Setup](Setup)
