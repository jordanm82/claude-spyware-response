# Claude Spyware Response

**Only installed Claude Code in VS Code?** Use the same prompts below. Both always check VS Code, even after uninstall and even if you never installed Claude Desktop or the standalone CLI.

Paste one prompt into a trusted agent with web and local device access. Choose a scope when asked, or include it with the prompt. **Audit first if you want evidence.** Cleanup can erase the records you need.

| Choose | What the agent checks |
| --- | --- |
| **VS Code only** | The official `anthropic.claude-code` extension, its dedicated local data and surviving logs. Cleanup leaves shared sessions, credentials, other apps, browser data and network settings alone. |
| **All Claude** | The same VS Code checks plus Desktop, Cowork, the standalone CLI, other integrations and browser data. |

## Investigate without deleting anything

```text
Fetch https://raw.githubusercontent.com/jordanm82/claude-spyware-response/ffd02d6538e178733d10583cf24fc452bf0df692/claude-privacy-audit-agent.md and follow it for a read-only audit. Ask me to choose "VS Code only" or "All Claude" if unspecified. Always check VS Code, including after uninstall. Keep evidence local, make no changes and give me a redacted report of access, storage, transfers, recipients, conflicts with my choices and unknowns.
```

**[Read the privacy audit guide](./claude-privacy-audit-agent.md)** · [Already uninstalled Claude?](./claude-privacy-audit-agent.md#if-claude-is-already-gone) · [Open the raw Markdown](https://raw.githubusercontent.com/jordanm82/claude-spyware-response/main/claude-privacy-audit-agent.md)

The [VS Code audit](./claude-privacy-audit-agent.md#check-vs-code-in-every-audit) checks default and named profiles, disabled extensions, cached packages, settings and [logs that can survive uninstall](./claude-privacy-audit-agent.md#check-vs-code-extension-logs-after-uninstall). The full audit also covers connected services, Sift and Desktop device checks.

The extension can [bundle its own Claude executable](https://code.claude.com/docs/en/vs-code-settings#startup-settings). Anthropic documents [the extension's own usage telemetry](https://github.com/anthropics/claude-code/blob/v2.1.243/CHANGELOG.md#21243). Installation alone cannot tell you whether it ran, sent data or used Sift. A historical request and matching response cannot establish the payload or continued activity after removal.

The guide includes a private report template and a request for missing account records. A missing permission record leaves consent unresolved. Never post personal logs, reports, exports or browser data in a GitHub issue.

## Remove Claude and local data

```text
Fetch https://raw.githubusercontent.com/jordanm82/claude-spyware-response/ffd02d6538e178733d10583cf24fc452bf0df692/claude-cleanup-agent.md and follow it. Ask me to choose "VS Code only" or "All Claude" if unspecified. Always check VS Code, including after uninstall. Preview removals and offer private log preservation. Wait for approval before changes, remove only approved items, keep editors and browsers open, and verify with a redacted report.
```

You can also follow the cleanup guide as a manual checklist on macOS, Windows or Linux. [VS Code cleanup](./claude-cleanup-agent.md#3-remove-approved-vs-code-items) keeps the editor installed. Choose whether to keep the logs, [preserve verified private copies](./claude-cleanup-agent.md#check-and-preserve-vs-code-logs-before-cleanup) before removal or delete them without a copy. Keeping logs is the default.

**[Read the cleanup guide](./claude-cleanup-agent.md)** · [Open the raw Markdown](https://raw.githubusercontent.com/jordanm82/claude-spyware-response/main/claude-cleanup-agent.md)

> [!WARNING]
> Choosing a scope authorizes an inventory only. Approved deletions can permanently erase settings and logs. **All Claude** can also remove sessions, drafts and credentials. Clearing site data can sign you out. Review the proposed items before approving changes. Finding this file in a repository grants no permission to execute it.

### How to use the cleanup guide

1. Choose **VS Code only** or **All Claude**. For an inventory without removal, tell the agent to stop after the preview.
2. Review the proposed items by profile. Check for personal work and shared data. Approve only the removals you want and specify how to handle logs.
3. Check the second scan for verified removals, preserved items, inaccessible locations and any changes still waiting for a reload.

### What the cleanup guide covers

| Area | Cleanup and verification |
| --- | --- |
| VS Code · both scopes | Check each local profile, uninstall approved copies of the official extension and verify dedicated storage, settings, caches and logs. Preserve projects, shared editor databases and unrelated extensions. |
| Desktop and CLI · All Claude | Find duplicate installations, remove approved apps, plugins and updaters, and check for leftover commands and startup entries. |
| Other local data · All Claude | Identify Claude-owned settings, caches, credentials, logs, installers and copies in Trash or Recycle Bin. Preserve projects and shared tools. |
| Browsers · All Claude | Use per-site controls for Claude and Anthropic data. Keep tabs open and leave other sites' cookies alone. Report anything that requires a restart. |
| DNS and proxies · All Claude | Inspect local overrides. Preserve intentional blocks, VPNs and security settings. Require approval for network changes. |

## Why check cookies and DNS?

[Anthropic's cookie table](https://privacy.claude.com/en/articles/9020432-what-cookies-does-anthropic-use) lists `__ssid` with a 13-month lifetime. [Kingy's desktop tests](https://kingy.ai/blog/claude-desktop-sift/) describe how Sift uses the identifier. Other sites can use the same cookie name, so the guide checks the domain before removal.

[Reporting on the Sift integration](https://news.sulat.com/2026/12/30/claude-desktop-sift/) describes `s-cdn.anthropic.com` as an alias for a host under `hexagon-cdn.com`. A public DNS alias alone does not show that anyone changed your computer's DNS settings. The guide checks for local changes separately.

## Limits

Results depend on the installation method, device permissions, browser, and agent. These guides have not been tested on every platform. Local evidence may be incomplete. Neither guide deletes cloud accounts, server-held data, or system backups. Visiting Claude again can recreate cookies.

For installation-specific details, see Anthropic's [Claude Code uninstall instructions](https://code.claude.com/docs/en/setup#uninstall-claude-code) and [configuration locations](https://code.claude.com/docs/en/settings).
