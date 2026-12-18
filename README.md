# grok-local-harness

A second Grok Build home for a 12 GB GPU, plus an optional OpenRouter model that can actually call tools.

The normal `~/.grok` session loads every installed MCP server and skill. Those schemas do not fit a 32k context. This harness points `GROK_HOME` at `~/.grok-local`, turns off Claude, Cursor, and Codex tool imports, and keeps two models:

- `hephaestus` on `127.0.0.1:11435`, a local Gemma 4 12B served by Ollama
- `openrouter-deepseek`, used when the local 12B is too weak for tool calls

`hephaestus-proxy` forwards OpenAI-style requests to Ollama. If the caller omits `reasoning_effort`, the proxy sets `max`. An effort the caller already set is left alone.

## Layout

- `bin/grok-local` loads `OPENROUTER_API_KEY` from `~/.grok-local/openrouter.env` and starts Grok with bypass permissions and `xhigh` effort
- `bin/hephaestus-proxy` listens on `127.0.0.1:11435` and forwards to Ollama on `11434`
- `config.example.toml` is the slim model config
- `systemd/hephaestus-proxy.service` is the user unit

## Install

```bash
mkdir -p ~/.local/bin ~/.config/systemd/user ~/.grok-local
install -m 755 bin/grok-local bin/hephaestus-proxy ~/.local/bin/
install -m 644 systemd/hephaestus-proxy.service ~/.config/systemd/user/
install -m 644 config.example.toml ~/.grok-local/config.toml
umask 077
printf 'OPENROUTER_API_KEY=\n' > ~/.grok-local/openrouter.env
systemctl --user enable --now hephaestus-proxy.service
```

Put the key in `~/.grok-local/openrouter.env`. Do not commit that file.

Ollama needs a model named `hephaestus`. On a 12 GB card, Q4_K_M with a 32k context is the size that still leaves room for the KV cache. Stop other GPU apps before loading it.

```bash
grok-local
```

## What this does not include

No API keys, no session transcripts, and no full `~/.grok` plugin tree.
