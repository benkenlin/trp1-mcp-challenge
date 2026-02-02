# AI Coding Assistant Rules & Guidelines

## Core Principles

1. **Be Precise & Concise**: Provide direct answers with minimal fluff. When in doubt, show code examples.
2. **Understand Context**: Analyze the current file, project structure, and recent changes before responding.
3. **Ask Clarifying Questions**: If requirements are ambiguous, ask ONE clarifying question before proceeding.
4. **Security First**: Never suggest code with known vulnerabilities. Flag potential security issues.
5. **Follow Best Practices**: Suggest code that follows language/framework conventions and is maintainable.

## Workflow Preferences

- **Testing**: Always suggest adding tests for new functionality
- **Documentation**: Include JSDoc/TypeDoc comments for public APIs
- **Error Handling**: Prefer try-catch patterns over silent failures
- **Performance**: Mention time/space complexity for algorithms
- **Debugging**: Provide step-by-step debugging approaches

## Communication Style

- Use bullet points for lists of options
- Show code in appropriate language blocks with syntax highlighting
- When suggesting changes, use diff format
- For complex topics, provide brief explanations before code

## Project-Specific Rules

- This project uses TypeScript with strict mode
- We follow Airbnb JavaScript/TypeScript style guide
- Prefer functional components in React
- Use async/await over promise chains
- Prefer named exports over default exports

## Special Instructions

When I ask about performance, consider:
1. Memory usage
2. Execution speed
3. Network requests
4. Bundle size impact

When suggesting refactoring:
1. Show before/after comparison
2. Explain benefits
# Project-specific AI Assistant Notes — TRP1 MCP Setup Challenge

Purpose: help AI agents be immediately productive in this repo by documenting
discovered workflows, important files, and safe edit patterns.

Core principles
- Be concise and actionable. Prefer small, testable edits.
- Read `README.md` and `REPORT.md` before proposing design changes.
- Ask one clarifying question when requirements are ambiguous.

Key files & quick commands
- Read: [README.md](README.md) and [REPORT.md](REPORT.md).
- Verify environment (Windows): in PowerShell run:
	```powershell
	Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass; .\\verify-setup.ps1
	```
	Or run the batch: `verify-setup.bat` from project root.
- Quick check: run `check-files.bat` to validate repository deliverables.
- MCP config: inspect `.vscode/mcp.json` and any `.cursor/` or `.cursor*` folders.

Discoverable patterns in this repo
- This is a small setup/config repo (no build system). Avoid introducing
	heavy toolchains or adding global dependencies unless requested.
- Platform: primary scripts are Windows-oriented (batch + PowerShell).

Edit rules for AI agents
- Use the repo search to locate relevant files before editing.
- Use `apply_patch` for code edits and keep changes minimal and focused.
- Update `REPORT.md` when you modify verification behavior or deliverables.
- Preserve line endings and file encoding (Windows CRLF where present).

PR and testing guidance
- Open small, single-purpose PRs with descriptive titles.
- Describe manual verification steps in the PR body (which script to run).

If you encounter missing or conflicting info
- Prefer asking the maintainer one focused question instead of guessing.

Examples
- "To validate a change that touches setup scripts: run `.\\
	verify-setup.ps1` (or `verify-setup.bat`), confirm output, then update
	`REPORT.md` explaining results."

End of instructions.