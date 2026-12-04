# Autodesk Forma MCP

**AI assistants that work with Autodesk Forma (formerly Autodesk Construction Cloud) projects.**

Autodesk Forma MCP is an [MCP](https://modelcontextprotocol.io) server. Claude, ChatGPT, Cursor, VS Code and other AI
assistants use it to read and work with Forma projects through Autodesk Platform Services, acting with the signed-in
user's own Autodesk permissions: documents, issues, RFIs, submittals, forms, sheets, cost, model coordination, takeoff,
AEC Data Model, BuildingConnected and more. High-impact changes need a preview and your explicit confirmation; paid APIs
are off until an administrator switches them on.

**Status:** not yet released, and not yet tested against a real Autodesk account (all tests use a simulated Autodesk).

**Download:** when a release exists, [the latest release](https://github.com/SHMH-MCPs/forma-mcp-releases/releases/latest)
— run `Forma-MCP-Setup.exe` from it.

This repository holds release files only. Autodesk Forma MCP is made by SHMH-MCPs and is not made, endorsed or supported by
Autodesk. Autodesk, Autodesk Forma and Autodesk Platform Services are trademarks of Autodesk, Inc.

## Install with an AI agent

Claude Code, Codex, Cursor, Gemini CLI, Cline or any AI assistant that can run commands on your Windows PC can install
Autodesk Forma MCP for you, unattended and without administrator rights. Paste this into it:

> Install Autodesk Forma MCP on this Windows PC for me, following https://aecomcps.com/install/forma.md. Then tell me what to restart.

The steps it follows are in [llms-install.md](llms-install.md) (also at https://aecomcps.com/install/forma.md). You then
sign in once in the window that opens and restart your AI assistant.
