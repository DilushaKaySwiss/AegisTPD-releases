# AegisTPD for Windows (3.0.0-rc.3)

A short guide to install and use the pre-release on Windows 10/11. Commands are PowerShell 5.1 and can be pasted as-is. Run each block in the place named above it.

## 1. What it is

AegisTPD is a local helper for Claude Code (the CLI and, where hooks are honoured, Claude Desktop). After you install it once at user level, it:

- writes a `HANDOFF.md` in each of your project folders so a new session can pick up where the last one stopped
- warns you when a session’s context reaches 145,000 tokens, and refreshes `HANDOFF.md` at that point
- adds deny rules so Claude Code is less likely to read or edit secrets and generated folders
- can run `aegis doctor` to report whether those layers are healthy

It does not send your code to a cloud service of its own. It does not replace Claude Code.

## 2. Requirements

- Windows 10 or 11 (64-bit). This release was verified on Windows 10/11 x64.
- Node.js 22, 24 or 26, with npm. Node 20 and any other version are refused at startup. 22 LTS is the recommended line.
- Claude Code, so the hooks can run.
- Git, if you want a folder to be treated as a Git project (a `package.json` or `CLAUDE.md` also counts as a project).

Check Node first (any folder):

```powershell
node --version
npm --version
```

The first number of `node --version` must be 22, 24 or 26.

## 3. Install

### 3.1 Download and verify

Run this in the folder where you want the files (for example `Set-Location $HOME\Downloads`):

```powershell
$Repo = 'DilushaKaySwiss/AegisTPD-releases'
$Base = "https://github.com/$Repo/releases/download/v3.0.0-rc.3"
Invoke-WebRequest "$Base/aegistpd-3.0.0-rc.3.tgz" -OutFile aegistpd-3.0.0-rc.3.tgz
Invoke-WebRequest "$Base/SHA256SUMS.txt" -OutFile SHA256SUMS.txt
(Get-FileHash .\aegistpd-3.0.0-rc.3.tgz -Algorithm SHA256).Hash.ToLower()
Select-String -Path .\SHA256SUMS.txt -Pattern 'aegistpd-3.0.0-rc.3.tgz'
```

The hash printed by `Get-FileHash` must match the hash on the `SHA256SUMS.txt` line. If they differ, do not install the file.

### 3.2 Install the CLI

Run in the same folder as the downloaded `.tgz`:

```powershell
npm install -g .\aegistpd-3.0.0-rc.3.tgz
aegis --version
```

`aegis --version` must print `3.0.0-rc.3`. No `--allow-scripts` flag is needed.

If PowerShell says `aegis` is not recognized, add your npm global folder to PATH (usually `$env:APPDATA\npm`) and open a new window.

### 3.3 Turn on user-level layers (once)

Continuity is off until you enable it. `--repo "$HOME"` is required: it writes hooks and deny rules into `$HOME\.claude\settings.json`, not into a project.

Run in any folder:

```powershell
aegis config set continuity.enabled true
aegis --repo "$HOME" init --global --only continuity
aegis --repo "$HOME" init --global --only guard
```

Start a new Claude Code session so the hooks load. If you use Claude Desktop, restart it.

Guard is on by default, so its `init` is enough. If you skip `config set continuity.enabled true`, the continuity `init` plans an empty list and installs nothing.

## 4. Daily use

Work in a project folder (a Git repository, or a folder that contains `package.json`, `CLAUDE.md`, or similar). AegisTPD will not write `HANDOFF.md` in your home folder, a system folder, or a folder with no project markers.

What happens on its own, after the user-level install:

1. At the end of the first turn (Stop), or on SessionEnd or PreCompact, AegisTPD creates `HANDOFF.md` in that project if it is missing, and keeps the generated `AUTO` block current.
2. When a session starts or resumes, or when you send a prompt, at or above 145,000 tokens (an absolute count, not a percentage of the model window), AegisTPD writes `HANDOFF.md` immediately and returns a visible warning to finish the step and start a new session. It never blocks the session and never changes your Claude settings. The mid-session (UserPromptSubmit) hook is part of the user-level continuity install. If a project also has ACR's UserPromptSubmit hook, you still get only one warning (and one copy of any cue text) for that prompt.

This mid-session warning from the user-level continuity install applies from v3.0.0. If you are on 3.0.0-rc.3, you get it only with per-project ACR (`aegis init --only acr` inside the project) or a manual UserPromptSubmit hook.

Check a project (run inside the project folder):

```powershell
aegis continuity status
aegis doctor
```

`continuity status` should show `"project": true`, `"opted_out": false`, `"handoff_tokens": 145000`, and `"installed": true`. `doctor` prints JSON; read each check and layer. A warning about `AUTO_COMPACT_OVERRIDDEN` is expected if you set Claude’s compact window yourself (see below).

Opt one project out or back in (run in any folder; `HANDOFF.md` is your file and is not deleted):

```powershell
aegis continuity opt-out --repo "C:\path\to\project"
aegis continuity opt-in --repo "C:\path\to\project"
```

Optional per-project layers, run inside the project: `aegis init --only acr` (routing and the prompt hook) and `aegis init --only trail` (a local code map; needs a C/C++ build toolchain).

## 5. Recommended Claude settings

Keep auto-compact on, with a 150,000-token window. AegisTPD’s handoff warning fires at 145,000 tokens, so you get a chance to start a new session shortly before Claude compact would run.

If Claude Desktop asks you to confirm a compact window (for example a 400K default), choose to keep 150K. The exact wording of that Desktop prompt has not been verified in this release.

AegisTPD never turns auto-compact on or off for you. If auto-compact is off, the handoff warning says so.

## 6. Upgrade and uninstall

Upgrade: download and verify the new `.tgz` the same way as §3.1, then (in that folder):

```powershell
npm install -g .\aegistpd-3.0.0-rc.3.tgz
aegis --version
```

Use the new version’s file name when a later release is published. If `aegis doctor` later reports missing hooks, re-run the three commands in §3.3.

Uninstall (these commands were checked against the code; they were not run on a live machine). `HANDOFF.md` files in projects are kept:

```powershell
# Run in any folder: remove user-level hooks and deny rules
aegis --repo "$HOME" uninstall --only continuity
aegis --repo "$HOME" uninstall --only guard

# Run inside a project: remove per-project layers
aegis uninstall

# Run in any folder: remove the CLI
npm uninstall -g aegistpd
```

## 7. Things to note

- This is a pre-release. Command output and config formats may still change. Linux acceptance is not done; macOS is untested.
- On an unsupported Node.js, security hooks (Trail’s PreToolUse `pre-edit` and `pre-bash`, and any hook event not on the context allowlist) fail closed with exit 2 and block the tool call. Context-only hooks print a message and exit 0. There is no override flag.
- ACR and Trail’s code map stay per-project (`aegis init` inside the project). Continuity and guard are user-level after §3.3.
- The 145,000-token warning is returned as a hook `systemMessage`. Whether Claude Desktop shows that text to you is unverified. `HANDOFF.md` is still written.
- State and logs (default install): `$HOME\.aegistpd\` (`config.toml`, `hook-errors.jsonl`, metrics). Hooks and deny rules: `$HOME\.claude\settings.json`. Session handoff: `HANDOFF.md` in the project folder.

## 8. Troubleshooting

1. **`aegis: AegisTPD 3.0.0-rc.3 needs Node.js 22, 24 or 26.`** Install Node.js 22 LTS from https://nodejs.org/ (or put a 22/24/26 `node.exe` first on PATH) and run `aegis` with that Node. Until you do, security hooks block tool calls rather than running disabled.

2. **`aegis` is not recognized.** `npm prefix -g` shows the global folder; on Windows the executables usually sit in `$env:APPDATA\npm`. Add that folder to PATH and open a new PowerShell window.

3. **No `HANDOFF.md`.** Run `aegis continuity status` in the folder. `"project": false` means it is not a project folder (open Claude Code in the project root, or add a project marker such as `git init`). `"opted_out": true` means you need `aegis continuity opt-in --repo "<path>"`. `"installed": false` means §3.3 was skipped or continuity was not enabled. If it is a project and installed, finish a turn (Stop) or wait until context reaches 145,000 tokens.

4. **Wrong `aegis` on PATH (`PATH_SHADOWED` in `aegis doctor`).** Another program named `aegis` (for example a Python package) may be first on PATH. Call the AegisTPD one explicitly, or put the npm global folder earlier on PATH.
