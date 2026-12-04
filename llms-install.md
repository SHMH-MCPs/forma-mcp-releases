# Install Autodesk Forma MCP (instructions for AI agents)

Autodesk Forma MCP is a free MCP server that lets AI assistants work with Autodesk Forma (cloud) on a Windows PC. Website: https://aecomcps.com/forma.
Made by AECO MCPs (SHMH-MCPs), not affiliated with the software's maker.

You are an AI agent with a terminal on the person's Windows 10 or 11 PC (Claude Code, Codex, Cursor, Gemini CLI, Cline …).
Install it for them like this. No administrator rights are needed; do not run it elevated or as another Windows account.

## 1. Install (PowerShell)

```powershell
$ProgressPreference = "SilentlyContinue"
$setup = "$env:TEMP\Forma-MCP-Setup.exe"
Invoke-WebRequest "https://github.com/SHMH-MCPs/forma-mcp-releases/releases/latest/download/Forma-MCP-Setup.exe" -OutFile $setup
$p = Start-Process $setup -ArgumentList "--install --no-popup --no-login" -NoNewWindow -PassThru -RedirectStandardOutput "$env:TEMP\Forma-MCP-Setup.out.txt"
$null = $p.Handle; $p.WaitForExit(); "Exit code: $($p.ExitCode)"   # 0 = installed
# What setup did (UTF-8, or the PC's ANSI code page; shared read: a helper may still hold the file)
$s = [IO.File]::Open("$env:TEMP\Forma-MCP-Setup.out.txt", "Open", "Read", "ReadWrite"); $b = [byte[]]::new($s.Length); $null = $s.Read($b, 0, $b.Length); $s.Close()
$t = try { [Text.UTF8Encoding]::new($false, $true).GetString($b) } catch { [Text.Encoding]::GetEncoding((Get-Culture).TextInfo.ANSICodePage).GetString($b) }
$t -split "`r?`n" | Select-Object -Last 30

# Only if setup said this PC is not signed in: the person signs in once (Microsoft, Google or GitHub)
Start-Process $setup -ArgumentList "--login --gui"
# Then Autodesk, in the browser:
Start-Process $setup -ArgumentList "--connect"
```

- The download is the official setup from GitHub (https://github.com/SHMH-MCPs/forma-mcp-releases/releases/latest/download/Forma-MCP-Setup.exe); it verifies what it downloads against the release's SHA256SUMS.txt.
- Run the lines as they are: setup leaves helper programs running, so `Start-Process -Wait` would never return.
- Exit code 0: installed (the output lists each step; "One more step" means the sign-in). Anything else: show the person the output and stop.
- Setup connects the AI assistants it finds on this PC (Claude Desktop, Claude Code and Cline) to Autodesk Forma MCP.
- Other clients need forma-mcp.exe in their MCP settings: forma-mcp --setup show prints the entry.
- After the sign-in, the person connects Autodesk once: run the setup file with --connect (opens the browser). A hub administrator adds the app's Client ID under Custom integrations once.

## 2. Sign in

If setup says the PC is already signed in, skip this. Otherwise the sign-in command opens a window: the person signs in
once with Microsoft, Google or GitHub. Until then the tools answer that the PC is not signed in. Do not type credentials
for them.

## 3. Restart

- The Claude app: quit it from its icon by the clock and open it again (closing the window is not enough).
- Claude Code, Cursor, VS Code and the others: start a new session or reload the window.
- Then ask the assistant, for example: "What can you do with Autodesk Forma MCP?"

## ChatGPT and claude.ai in the browser

They cannot install anything on a PC. After the install and sign-in, the person can switch Cloud AI access on (`forma-mcp --cloud on`)
and add the connector `https://aecomcps.com/mcp/forma` once: claude.ai › Settings › Connectors › Add custom connector; ChatGPT ›
Settings › Apps & Connectors › Advanced settings › Developer mode › Create. The program must stay open on the PC.

## Uninstall

Windows Settings › Apps › Autodesk Forma MCP › Uninstall.
