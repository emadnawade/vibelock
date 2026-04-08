# VibeLock 🌊🔓
> Lock your AI to your Architecture.

Vibe coding is fast, but debugging AI regressions is painfully slow. Modern AI coding assistants move at the speed of thought, but they often suffer from "Context Drift"—forgetting or ignoring the fundamental architectural rules, naming conventions, and tech stack choices that give your project its soul.

**VibeLock fixes this.**

VibeLock is a zero-to-one developer tool that uses a standardized `VIBE.md` file to store your immutable architectural rules, and a GitHub Action to enforce them automatically on every AI-generated commit.

## 🚀 Usage

VibeLock requires zero complex installations. Just drop two files into the root of your project:

1. **Copy `templates/VIBE.md` to your root directory:**
   Edit this file to define your immutable architecture rules, forbidden libraries, and naming conventions. This becomes the "Soul" of your repository.

2. **Copy `templates/CLAUDE.md` to your root directory:**
   This is a highly optimized system prompt that hooks into Claude Code, Cursor, and Copilot. It ensures they read your `VIBE.md` *before* executing any commands or writing any code.

3. **Install the Enforcer (Optional but Recommended):**
   Copy `.github/workflows/vibelock-enforcer.yml` to your project's `.github/workflows/` directory. The automated action will review incoming Pull Requests and fail them if your core vibes are violated. Provide an `OPENAI_API_KEY` secret to power the LLM checks.

## 🧠 How It Works

1. **The Standard (`VIBE.md`)**: A purely human-readable, yet rigidly followed set of constraints.
2. **The Hijacker (`CLAUDE.md`)**: Forces AI tools to align their context window with your rules.
3. **The Enforcer (GitHub Action)**: A lightweight LLM integration that double-checks PR diffs against `VIBE.md`.

## 🤝 Contributing

We welcome contributions! See our [CONTRIBUTING.md](CONTRIBUTING.md) to learn how to add new standard rules, improve the Action enforcer, or optimize the LLM prompts.

## 📜 License
MIT License.
