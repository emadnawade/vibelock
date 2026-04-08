# 🌊 VIBE.md

This file defines the immutable architectural core and coding standards for this project.
AI assistants MUST read this file before writing any code or making any architectural decisions.

## 🏛️ Immutable Architecture Rules
- **No Global State**: Everything must be explicitly passed or managed through local state. Avoid global variables.
- **Single Source of Truth**: Only one file should manage the primary state of a domain.
- **Fail Fast**: Write defensive code. Validate inputs immediately.

## 🚫 Forbidden Tech Stack
- **NO Redux**: Use lightweight state management (e.g., Zustand, React Context) instead.
- **NO jQuery**: Use modern vanilla JS or the framework's native tools.
- **NO Class Components**: Use functional components and hooks exclusively.

## 🗣️ Tone & Naming Conventions
- **Variables**: `camelCase` for variables and functions. `PascalCase` for classes and components.
- **Constants**: `UPPER_SNAKE_CASE` for global constant values.
- **Commit Messages**: Follow conventional commits (e.g., `feat:`, `fix:`, `refactor:`).
- **Tone**: Keep comments concise, professional, and instructional. Do not over-explain obvious code.
