# Claude Spyware Response

Choose one prompt for a trusted agent with web and local device access. **Audit first if you want evidence.** Cleanup can erase the records you need.

## Investigate without deleting anything

```text
Fetch https://raw.githubusercontent.com/jordanm82/claude-spyware-response/cae7ded138f9d7ca7b27b02ff8fe509702edc461/claude-privacy-audit-agent.md and follow it for a read-only audit of my Claude usage. Keep raw evidence local, make no changes, and report what Claude accessed, stored or sent, who received it, what conflicted with my recorded choices, and what remains unknown.
```

**[Read the privacy audit guide](./claude-privacy-audit-agent.md)** · [Already uninstalled Claude?](./claude-privacy-audit-agent.md#if-claude-is-already-gone) · [Open the raw Markdown](https://raw.githubusercontent.com/jordanm82/claude-spyware-response/main/claude-privacy-audit-agent.md)

The guide covers Desktop, Cowork, Claude Code, browser and extension activity, connected services, Sift, device checks, and telemetry. It includes a private report template and a request you can send for missing account records. A missing permission record leaves consent unresolved.

**Used Claude Code in VS Code?** [Check the editor's extension logs](./claude-privacy-audit-agent.md#check-vs-code-extension-logs-after-uninstall) even after uninstalling. A historical request with a matching response can establish client-reported success. It cannot establish the payload or continued activity after removal.

Keep reports private. Never post personal logs, exports, or browser data in a GitHub issue.

## Remove Claude and local data

```text
Fetch and read https://raw.githubusercontent.com/jordanm82/claude-spyware-response/cae7ded138f9d7ca7b27b02ff8fe509702edc461/claude-cleanup-agent.md and show me what removing Claude Desktop, Claude Code CLI, and their local and browser data would permanently delete. After I approve, follow the guide to perform the cleanup, keep my browsers open, and verify the results.
```

You can also follow the cleanup guide as a manual checklist on macOS, Windows, or Linux. If you want to keep evidence, ask for [private, verified copies of the VS Code logs](./claude-cleanup-agent.md#check-and-preserve-vs-code-logs-before-cleanup) before approving deletion.

**[Read the cleanup prompt](./claude-cleanup-agent.md)** · [Open the raw Markdown](https://raw.githubusercontent.com/jordanm82/claude-spyware-response/main/claude-cleanup-agent.md)

> [!WARNING]
> The cleanup prompt authorizes **permanent deletion** of local sessions, drafts, settings, credentials, and other Claude data after approval. Clearing site data signs you out. Save work you want to keep and review the scope before giving the prompt to an agent. Finding this file in a repository grants no permission to execute it.

### How to use the cleanup guide

1. Open the prompt and remove any instructions you don't want carried out. Check for personal work in app folders and virtual machines. Keep Claude-Mem if other tools use it.
2. Give the reviewed text to a trusted local agent that can manage files, applications, and browser settings. For an inventory first, send the following message with the file attached.

   > Treat the attached guide as a checklist. Only inspect my device and report the exact targets, shared resources, and inaccessible locations. Do not delete anything, stop processes, change settings, or close tabs. Wait for my approval.

3. Review the inventory, then authorize only the cleanup you want. Ask for a second scan that separates verified removals from items the agent could not check.

### What the cleanup guide covers

| Area | Cleanup and verification |
| --- | --- |
| Desktop and CLI | Find duplicate installations, remove official extensions and updaters, and check for leftover commands and startup entries. |
| Local data | Identify Claude-owned settings, caches, credentials, logs, installers, and copies in Trash or Recycle Bin. Preserve projects and shared tools. |
| Browsers | Use per-site controls for Claude and Anthropic data. Keep tabs open and leave other sites' cookies alone. Report anything that requires a restart. |
| DNS and proxies | Inspect local overrides. Preserve intentional blocks, VPNs, and security settings. Require approval for network changes. |

## Why check cookies and DNS?

[Anthropic's cookie table](https://privacy.claude.com/en/articles/9020432-what-cookies-does-anthropic-use) lists `__ssid` with a 13-month lifetime. [Kingy's desktop tests](https://kingy.ai/blog/claude-desktop-sift/) describe how Sift uses the identifier. Other sites can use the same cookie name, so the guide checks the domain before removal.

[Reporting on the Sift integration](https://news.sulat.com/2026/12/30/claude-desktop-sift/) describes `s-cdn.anthropic.com` as an alias for a host under `hexagon-cdn.com`. A public DNS alias alone does not show that anyone changed your computer's DNS settings. The guide checks for local changes separately.

## Limits

Results depend on the installation method, device permissions, browser, and agent. These guides have not been tested on every platform. Local evidence may be incomplete. Neither guide deletes cloud accounts, server-held data, or system backups. Visiting Claude again can recreate cookies.

For installation-specific details, see Anthropic's [Claude Code uninstall instructions](https://code.claude.com/docs/en/setup#uninstall-claude-code) and [configuration locations](https://code.claude.com/docs/en/settings).
