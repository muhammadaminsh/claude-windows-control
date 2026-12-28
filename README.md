# Claude Windows Control

Let Claude see and control your Windows PC with screenshots, clicks, scrolling, and typing, using your Claude account and its plan limits.

## Use Windows-MCP

[Windows-MCP](https://github.com/CursorTouch/Windows-MCP) is a separate local MCP server for Claude Desktop. Install it using the project's [official instructions](https://github.com/CursorTouch/Windows-MCP#-installation). The setup below was verified with Claude Desktop for Windows and Windows-MCP 0.9.1.

### Configure Claude Desktop

1. Find the Claude Desktop `claude_desktop_config.json` file. For the Microsoft Store app, it is under `%LOCALAPPDATA%\Packages\AnthropicPBC.Claude_*\LocalCache\Roaming\Claude\`.
2. Merge this server entry into the file's existing `mcpServers` object. Keep any other servers you still use. Replace the command path with the path where Windows-MCP was installed.

```json
{
  "windows-mcp": {
    "command": "C:\\Users\\YOUR_NAME\\.local\\bin\\windows-mcp.exe",
    "args": ["serve", "--tools", "Screenshot,Click,Type,Scroll"]
  }
}
```

The example enables screenshot, click, typing, and scrolling. Windows-MCP also exposes `ControlStatus` so Claude can return control after an action. Review the Windows-MCP [security notes](https://github.com/CursorTouch/Windows-MCP/blob/main/SECURITY.md): these tools can interact with anything visible on your PC.

3. Fully exit Claude Desktop using **File → Exit**, then launch it again. Closing the window can leave the app in the system tray, so a window close may not reload the config.
4. In a fresh Claude chat, ask it to use the Windows-MCP `Screenshot` tool. Confirm Claude reports a `Windows mcp: Screenshot` tool call and returns an image. For input, test a harmless click on a known target before trying a real task.
5. When the task is done, ask Claude to call Windows-MCP `ControlStatus` with `release=true` so control is handed back.

This repository's `claude_desktop_config.json` is a sample. Do not replace an existing config wholesale; merge the `windows-mcp` entry and preserve the rest of your settings.

### Verified setup

On one Windows PC, Claude Desktop successfully called Windows-MCP `Screenshot` three times in separate chats and successfully clicked the Claude reply box once. The screenshot and click checks completed without a Defender alert. `Type` and `Scroll` are configured but were not part of this verification. After applying the optional orange patch to the installed Windows-MCP 0.9.1 package and restarting Claude, another screenshot call succeeded and showed the orange screen-edge indicator. The cursor glow still appeared blue in that capture, so the cursor tint is not confirmed. This result does not guarantee that every Windows-MCP version or security product will behave the same way.

Current Claude settings on this PC: Permission mode is Auto, the `windows-mcp` connector is on, tool access is set to **Tools already loaded**, and both the read-only and write/delete tool groups are set to **Always allow**. The local Windows-MCP config has `consent_countdown_seconds = 0`; the patch waits for the normal 10-second idle period before taking control without the Allow/Deny dialog.

Test results for this change: a direct MCP Click succeeded without an Allow dialog, and `ControlStatus` returned `state: ready` after release. A Click requested through Claude returned `CONTROL_PREEMPTED` with zero input steps because the overlay did not acknowledge the state change. So the direct no-dialog handoff passed, but the Claude app click path still needs the overlay failure fixed.

**Orange indicator note:** Windows-MCP's default indicator is blue while AI control is active and amber while control is pending. The orange overlay patch below changes the active indicator to orange. The installed Windows-MCP 0.9.1 package was patched and checked after a Claude restart.

![Illustrative mockup of the orange control indicator](images/orange-control-mockup.svg)

## Optional orange control indicator (Windows-MCP 0.9.1 only)

Windows-MCP 0.9.1 uses a blue indicator and a larger notice by default. This repo includes a patch that makes the indicator orange, reduces the cursor graphic to 48 pixels, shows only `AI is controlling — press Esc or Backspace to cancel`, and lets Esc or Backspace return control to you.

The patch changes the local Windows-MCP overlay, takeover-key behavior, and silent idle handoff. With silent handoff enabled, Windows-MCP waits for its normal 10-second idle timeout before taking control, so physical input keeps control with you. It targets the upstream Windows-MCP `v0.9.1` release (commit `56c1a83e436abb7dd5c017d8b013c20dc8a6f3d3`). The patch was checked with `git apply --check` against that upstream tag. **Do not apply this patch directly to Windows-MCP 4.x.** Port it to the exact newer version and test it before using it.

From a local Windows-MCP source checkout at that version, apply it with:

```powershell
git checkout v0.9.1
git apply C:\path\to\claude-windows-control\patches\windows-mcp-v0.9.1-orange-overlay.patch
```

Then follow Windows-MCP's installation instructions to install/run that patched checkout. Check the repo's patch against the exact version before applying it to a different release.

### Skip the Windows-MCP consent dialog

With the patch applied, set the consent countdown to zero in `%USERPROFILE%\.windows-mcp\config.toml`:

```toml
[control]
consent_countdown_seconds = 0
```

Restart Claude Desktop for the setting to take effect. Windows-MCP waits for its normal 10-second idle period before taking control, without showing the Allow/Deny dialog. Physical input, Escape, or Backspace returns control. Claude may still block actions through its own Auto-mode safety checks. See the test results above for the direct-server and Claude-app checks.

## Separate SkyDive helper and Windows Security

This is an independent community project and is not made by or officially connected to Anthropic, Claude, or Windows-MCP.

The Windows-MCP setup described above does not use SkyDive. This repository also contains a separate optional SkyDive PowerShell helper, `pc-control.ps1`, that captures the screen and sends mouse and keyboard input. It is independent of Windows-MCP. On one PC, Microsoft Defender reported `HackTool:PowerShell/EmpireGetScreenshot.C` for that helper; the detection name may vary by file version and security definitions.

If Defender flags a file:

1. Stop using the flagged file and note the exact detection name and file path from Windows Security's Protection history.
2. Keep Defender enabled. Do not turn off real-time protection, add an exclusion, or use an alternate script to override the detection.
3. If you believe the detection is incorrect, submit only that file through [Microsoft Security Intelligence](https://www.microsoft.com/wdsi/filesubmission). Choose the Microsoft Defender product that detected it and **Incorrectly detected as malware/malicious**. Include the detection name, where the file came from, and what it does.
4. Wait for Microsoft's determination. If Microsoft confirms it is clean, follow Microsoft's normal Defender guidance for restoring that specific file and update security definitions. If it is not cleared, leave it quarantined.

The Defender detection described here concerns the separate `pc-control.ps1` helper, not Windows-MCP. Microsoft says its portal accepts false-positive submissions for analyst review and asks submitters to provide specific files and background details. See the [submission portal](https://www.microsoft.com/wdsi/filesubmission) and [Microsoft's false-positive guidance](https://support.microsoft.com/en-us/defender/troubleshoot-problems-with-detecting-and-removing-malware).
