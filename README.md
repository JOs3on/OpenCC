# OpenCC: Claude Code + OpenRouter

This is a build of Claude Code that allows you to use **OpenRouter** (or any OpenAI-compatible provider) as the backend.

### Key Features
- **All telemetry stripped**: No phoning home to Anthropic or anyone else.
- **Security guardrails removed**: No hardcoded refusals or cyber-risk instruction blocks.
- **Experimental features unlocked**: All major flags are enabled.
- **OpenAI/OpenRouter support**: Use any model from OpenRouter with Claude Code's agentic tools.

---

## 🛠 Setup & Installation

### 1. Prerequisites
- [Bun](https://bun.sh) (Required for building)

```bash
# Install Bun
curl -fsSL https://bun.sh/install | bash
```

### 2. Clone and Install
```bash
git clone https://github.com/JOs3on/OpenCC.git
cd OpenCC
bun install
```

### 3. Build
```bash
bun run build
```
This will produce a binary named `cli` in the root directory.

---

## 🚀 Running with OpenRouter

To start the interactive chat interface with OpenRouter, set your environment variables and run the `cli`.

### Set Credentials
```bash
export CLAUDE_CODE_USE_OPENAI=1
export OPENAI_API_KEY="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"
export OPENAI_BASE_URL="https://openrouter.ai/api/v1"
export OPENAI_MODEL="qwen/qwen3.6-plus:free"
```

### Start Chat
```bash
./cli
```

### One-shot command
```bash
./cli --print "Your question here"
```

---

## 🔧 Project Structure
- `src/`: Source code including the OpenAI shim.
- `src/services/api/openaiShim.ts`: The bridge that translates Anthropic messages to OpenAI format.
- `scripts/build.ts`: Custom build script to enable all feature flags.

---

## License
Original Claude Code source is the property of Anthropic. This version is for research and educational purposes.
