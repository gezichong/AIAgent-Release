# AIChatAgent Release

Public release assets for AIChatAgent for Windows.

The source repository is private. This repository only contains portable
packages and signed update manifests.

## Download

Open the [latest release](https://github.com/gezichong/AIAgent-Release/releases/latest)
and download `AIChatAgent-<version>-win-x64.zip`.

Every release includes:

- `AIChatAgent-<version>-win-x64.zip`
- `latest.json` (signed update manifest)
- `latest.json.minisig` (minisign signature)

## Auto-update

Portable builds use the latest release in this repository. No GitHub account
or token is required.

```powershell
.\AIChatAgent.exe update --status
.\AIChatAgent.exe update --check
.\AIChatAgent.exe update --download
.\AIChatAgent.exe update --apply
.\AIChatAgent.exe update --rollback
```

Close WorkBuddy before `--apply`; reopen it after the update so the MCP bridge
reconnects. `--apply` backs up the current portable directory and the
WorkBuddy skill, performs a health check, and rolls back automatically on
failure.

The source code is not published here.
