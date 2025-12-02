<!-- Auto-generated guidance for AI coding agents working in this repo -->
# Copilot instructions — hello-world

Purpose
- Provide concise, actionable guidance for AI coding agents working on the `hello-world` repo.

Big picture
- This repository is a minimal test project (see `README.md`). There are no build scripts, CI configs, or source folders detected in the current tree — only the project README at the repository root.
- Treat this repo as a single-file/placeholder project. Any substantive feature work should be coordinated with the human owner because there are no existing components or tests to extend.

What I looked for (useful file references)
- `README.md` — project description and the only discoverable artifact.
- No `package.json`, `pyproject.toml`, `build.gradle`, `.github/workflows/*`, or `Makefile` were found. If you plan to add tooling, follow the owner’s preferences.

Developer workflows (discoverable)
- There are no build or test commands present. Before adding or running tooling, ask the repo owner which language/runtime and CI they expect.
- Default branch: `main` (keep PRs target `main` unless instructed otherwise).
- Default shell noted in environment: Windows PowerShell — when suggesting terminal commands, format them for PowerShell (use `;` if chaining commands).

Project-specific conventions and patterns
- Minimal / placeholder repo: avoid creating large scaffolding without owner approval.
- Prefer simple edits that update `README.md` or add a single focused file (e.g., small script or config) rather than restructuring the repo.

Integration points and external dependencies
- None discovered. If you add dependencies (packages, CI workflows, or service integrations), include a short README note and minimal config so subsequent agents can detect the tooling automatically.

How to act as an AI agent here (practical rules)
- If you cannot confirm a build/test command from files, ask the user before adding tooling.
- Keep changes minimal and self-contained. Provide a short rationale in the PR body for any new files.
- When adding run/test instructions, include exact PowerShell commands and where to run them (repo root).

Examples
- To update the README, edit `README.md` in the repo root and submit a small PR with a clear summary: "Docs: clarify purpose in README.md".
- To propose CI, include a one-file example (e.g., `.github/workflows/ci.yml`) and mention it in the PR description for owner review.

Questions to ask the human owner (if you need to act)
- Which language/runtime should new code target? (e.g., Node/Python/.NET)
- Do you want CI or tests added, and which runner should we use (GitHub Actions, Azure Pipelines)?

If anything in this guidance seems incomplete, ask the user for the missing project details before making larger changes.

— End
