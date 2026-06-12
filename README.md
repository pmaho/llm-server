# llm-server

Interactive llama.cpp server launcher with fzf model picker.

## Files

- `llm-server` — Server launcher script (symlinked to `~/bin/llm-server`)
- `.llmrc` — Configuration file (symlinked to `~/.llmrc`)

## Usage

```bash
# Interactive model picker + context prompt
llm-server

# Direct launch (skips prompts)
llm-server /path/to/model.gguf
```

## Configuration

Edit `.llmrc` to change defaults (backend, GPU, context size, MTP settings, etc.).
