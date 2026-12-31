# Remove Claude Desktop, Claude Code and their local browser data

Carry out this cleanup on the current device for my user account. Detect the operating system and adapt the steps to it. Use the installed software's supported uninstallers and native controls. If a step is blocked, continue the independent steps and report the gap.

## Scope and permission

I authorize permanent removal of Claude Desktop, Cowork components, Claude Code CLI, official Claude extensions and their dedicated local data. This includes local chats, session history, drafts, settings, credentials, caches, installers, backups of the CLI, and Claude-only plugins such as Claude-Mem. I accept being signed out of Claude websites and losing their offline data. Honor any required confirmation prompts.

Keep my browsers running and existing tabs open. Do not browse, reload or close my tabs. Use a separate settings window. Never launch Claude or visit a Claude login page to check the result.

Preserve my projects, worktrees, documents, shared skills, SDKs, shared API keys, unrelated extensions, shell history and other applications. Leave project files such as `CLAUDE.md`, `.claude/` and `.mcp.json` alone. Do not touch other users, remote systems, system backups, cloud accounts, subscriptions or server-side data. Report shared or managed installations before making changes that affect anyone else.

### Check and preserve VS Code logs before cleanup

VS Code may retain logs after an extension is uninstalled. Check the user's editor log roots before starting VS Code or deleting anything. Look under `~/Library/Application Support/Code/logs/` on macOS, `%APPDATA%\Code\logs\` on Windows, and `$XDG_CONFIG_HOME/Code/logs/` or `~/.config/Code/logs/` on Linux. Resolve custom, portable and Insiders data directories separately.

- Check dated sessions for `window*/exthost/Anthropic.claude-code/Claude VSCode.log` and rotated copies. Verify the official extension ID case-insensitively. The [audit guide](./claude-privacy-audit-agent.md#check-vs-code-extension-logs-after-uninstall) explains how to interpret these records.
- Include these logs in the deletion preview. If the user wants evidence, **preserve it before removal**. Create a user-private folder outside editor storage, synced folders, repositories and cleanup targets. Copy only verified Claude logs with their relative paths. Record source timestamps, sizes and SHA-256 hashes. Compare every copy byte for byte, independently verify the checksums and restrict access to the owner. Never upload evidence, manifests or raw logs.
- Skip active, changed or unverified files. Stop removal of any source whose requested copy is missing or fails verification. If deletion is approved, remove only the confirmed source logs and their now-empty dedicated folders. Never delete the editor's entire log tree, shared databases, projects or preserved evidence. Check the copies again after cleanup.

## 1. Inventory and uninstall

- Check running processes, startup entries, installed apps, official browser and editor extensions, package managers, shell aliases, PATH and version managers. Find duplicate binaries, old versions, wrappers and bundled copies. Identify the owner of each item before deleting it. A filename match alone is insufficient.
- Gracefully stop only verified Claude processes, helpers and updaters. Flag active work before interrupting it. Remove official Claude Code editor plugins, including VS Code and JetBrains, and Claude browser extensions and native messaging hosts. Use each product's own removal controls.
- Uninstall Desktop and every confirmed CLI installation using the original installer or package manager. Check native installs, Homebrew, WinGet, Windows installed apps and MSIX, npm global prefixes, and Linux packages as applicable. Inspect WSL distributions, containers or virtual machines only when separately authorized. Report any detected but unchecked environments.

## 2. Remove local remnants

Use these as discovery hints. Resolve the real user home, application identifiers and custom paths first. Never recursively delete a shared directory or follow symlinks, junctions or mounted volumes into other data.

- **CLI** — Check `~/.local/bin/claude` or `claude.exe`, `~/.local/share/claude`, `~/.local/state/claude`, `~/.cache/claude`, the home-level `~/.claude`, `~/.claude.json`, its backups, `~/.claude-mem` and `CLAUDE_CONFIG_DIR`. Check custom locations for unrelated contents before removal.
- **macOS** — Check both Applications folders, user Library support files, containers, caches, HTTP storage, preferences, logs, services, login items, launch agents and Keychain. Look for `Claude`, `Claude-3p`, `com.anthropic.claudefordesktop`, `Claude Code-credentials` and `Claude Safe Storage`.
- **Windows** — Check the user profile, Roaming and Local AppData, registered package storage, startup entries, scheduled tasks, services, shortcuts and Credential Manager. Respect managed provisioning.
- **Linux and other platforms** — Check the platform's application manager, XDG or equivalent config, data, state and cache locations, sandboxed app storage, autostart entries, user services and credential stores.
- Remove confirmed Claude-only logs, embedded browser profiles, cookies, VM images, temporary files, installers, shortcut handlers, shell aliases and saved credentials. Preserve shared runtimes and external project folders. Delete only confirmed Claude items from Trash or Recycle Bin. Never empty it wholesale.

## 3. Clear browser data without restarting

- Check every accessible browser profile, including Brave, Chrome, Edge, Firefox, Safari and other installed browsers. Use built-in per-site controls to clear Claude and Anthropic cookies and site storage for `claude.ai`, `claude.com`, `anthropic.com` and their actual subdomains. Include IndexedDB, local storage, service workers and site caches where supported. Preserve other sites, saved passwords, bookmarks and browsing history.
- Explicitly check for the Sift cookie `__ssid` scoped to those domains. Preserve same-named cookies on unrelated sites. Check for cached requests to `s-cdn.anthropic.com`, including scripts and image beacons. Match the actual request hostname. Remove shared Sift or Hexagon entries only when attributable to Claude.
- Never edit a live browser database, clear a whole profile or flush all browsing data. If targeted removal is unavailable while a browser is open, report the specific residual and ask before closing anything. Never print cookie values, tokens, private URLs, chat titles or contents.

## 4. Check DNS and verify

Inspect local hosts files, DNS overrides, resolver rules, proxies and relevant browser settings for Claude-specific redirects. The reported public alias from `s-cdn.anthropic.com` to `b-0.hexagon-cdn.com` is controlled remotely. A DNS response alone is no evidence of a local change. Preserve VPNs, security filters and intentional blocks. Show me any confirmed local redirect and get approval before changing network settings.

Repeat the inventory independently. Check command resolution in a fresh shell without running Claude. Verify package registrations, running processes, startup items, app directories, extension lists, credential labels, Trash and browser data. Distinguish verified absence from inaccessible or untested items.

Give me a concise report of what you found, removed, verified, preserved and could not check, grouped by browser profile where useful. Confirm whether any browser was restarted or any network setting changed. Explain any remaining action. Local deletion cannot erase server-held data or prevent future visits from recreating cookies.
