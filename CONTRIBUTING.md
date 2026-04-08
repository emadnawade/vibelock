# Contributing to VibeLock 🤝

First off, thank you for considering contributing to VibeLock!

VibeLock's mission is to solve "Context Drift" by creating lightweight, standard protocols for human-AI architectural alignment. We welcome all ideas, bug reports, and pull requests to help standardise these efforts.

## How to Contribute

### 1. Adding New Rules to the Standard
Do you have a widely applicable architectural rule or a common constraint you've found works brilliantly against AI hallucinations?
- Check the `templates/VIBE.md` for existing structure.
- Add your suggested rule under the appropriate header.
- Open a Pull Request explaining why this rule helps lock in AI contexts.

### 2. Improving the Hijacker
If you've discovered better system prompts to tame Claude Code, Cursor, or GitHub Copilot:
- Edit the `templates/CLAUDE.md` file.
- Explain the prompt engineering strategy in your PR description.

### 3. Enhancing the Enforcer
The GitHub Action (`vibelock-enforcer.yml`) is designed to be lightweight. If you can optimize the Node.js/Python LLM script, lower its latency, or use open-source model integrations:
- Provide the modified code in `.github/workflows/vibelock-enforcer.yml`.
- Ensure it does not require heavy external dependencies.

## PR Process
1. Fork the repo.
2. Create a feature branch.
3. Commit your changes with descriptive messages.
4. Open a Pull Request.

Make sure your changes respect our own `VIBE.md` (yes, we eat our own dog food!).
