# TRP1 MCP Setup Challenge

## Project Description
This repository contains the setup and configuration for the 10 Academy TRP1 MCP Setup Challenge. It includes MCP server configurations and AI assistant rules files for multiple IDEs.

## IDEs Configured
1. **VS Code** with GitHub Copilot Chat
2. **Cursor** AI Editor
3. **Claude Desktop**

## Files Included
- `.github/copilot-instructions.md` - VS Code AI assistant rules
- `.vscode/mcp.json` - VS Code MCP server configuration
- `REPORT.md` - Detailed challenge report
- `verify-setup.js` - Setup verification script (requires Node.js)

## Setup Instructions

### VS Code Setup
1. Install GitHub Copilot and GitHub Copilot Chat extensions
2. Copy `.vscode/mcp.json` to your project
3. Update `X-Device` header to match your OS
4. Start MCP server and authenticate with GitHub

### Cursor Setup
1. Copy `.cursor/` directory to your project
2. Update `X-Device` header in `mcp.json`
3. Enable MCP server in Cursor settings
4. Authenticate with GitHub

### Claude Desktop Setup
1. Run: `claude mcp add --transport http tenxfeedbackanalytics https://mcppulse.10academy.org/proxy -H "X-Device: windows" -H "X-Coding-Tool: claude"`
2. Replace "windows" with your OS
3. Authenticate via GitHub when prompted

## Verification Script

To verify your setup, run:

```bash
# Run from the project root
node verify-setup.js
