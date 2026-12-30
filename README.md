<p align="center"><img src="assets/icon.png" width="112" alt="Claude Island app icon"></p>

<h1 align="center">Claude Island for macOS</h1>

<p align="center">Claude Island is a free Mac app for Claude Code. It shows your running sessions and lets you<br>allow or deny permission requests from an island at the MacBook camera, at the notch or in the menu bar.</p>

<p align="center"><a href="https://github.com/esgvio/ClaudeIsland/releases/latest/download/ClaudeIsland.dmg"><img src="assets/download.svg" width="272" height="56" alt="Download Claude Island for Mac"></a></p>

<p align="center">Free. macOS 26 or later, Apple silicon and Intel.</p>

<p align="center"><img src="assets/request.png" width="408" alt="A Claude Code permission request to run a Bash command, shown in the island with Deny and Allow buttons"></p>

## What it does

- **Permission requests:** see the command or file change Claude Code wants to make, then click Allow, Always or Deny without switching windows.
- **Questions:** answer Claude's questions with buttons or your own text.
- **Sessions:** see which sessions are working, for how long, and which have finished. Click one to open it.
- **Limits:** see your Claude subscription limits (5 hours, week, separate model limits) and when they reset, plus the sessions that used the most tokens today.
- **Background tasks:** find dev servers, Docker containers, iOS simulators and commands that Claude left running, and stop them.
- **System:** check processor, memory, swap and disk, and clean up old builds, caches and simulators.
- **Keep awake:** stop your Mac from sleeping while Claude is working, for a set time or with the lid closed.

## Install

1. [Download ClaudeIsland.dmg](https://github.com/esgvio/ClaudeIsland/releases/latest/download/ClaudeIsland.dmg), open it and drag Claude Island to Applications.
2. Open the app. On first launch it offers to connect to Claude Code: it adds hooks to `~/.claude/settings.json` and keeps a backup of that file.
3. Start a new Claude Code session. Its requests will appear in the island.

## Questions and answers

### How do I approve Claude Code permission requests without switching to the terminal?

Install Claude Island and connect it to Claude Code. When Claude Code asks for permission, the island opens with Allow and Deny buttons, and your answer goes straight back to the session.

### Does it need a MacBook with a notch?

No. It depends on your macOS version and screen:

| Your Mac | macOS 27.3 or later | macOS 26 |
|---|---|---|
| Camera island | System Live Activity around the camera | Island around the camera or in the menu bar |
| Notch | System Live Activity in the menu bar | In the menu bar or at the notch, your choice |
| No notch, or an external display | System Live Activity in the menu bar | In the menu bar |

### Does it work with the Claude desktop app?

Yes. It works with Claude Code in the terminal and in the Claude desktop app.

### Can I see my Claude Code usage limits?

Yes. The panel shows the same percentages as `/usage`, with reset times.

### What data does it use?

Claude Code requests are handled on your Mac, through a local address (`127.0.0.1`). The app reads local Claude Code session files to show sessions and token use. For the limits, it uses the Claude Code sign-in from your keychain and sends it only to Anthropic. It checks GitHub for updates. There are no analytics and no separate account.

### What happens if the island is not running?

Claude Code works as usual and asks for permission in its own window.

### How do I get updates?

The app checks for new versions at launch and once a day. To check now, open the island, click the gear and click “Check”. Updates are signed, and the app is notarized by Apple.

### Which languages does it support?

English and Russian. Switch in Settings (the gear in the island).

### How do I remove it?

In Settings, click “Disconnect” next to Claude Code to remove the hooks, then quit the app and move it to the Trash.

### Is it open source?

No. The app is free, and this repository holds the finished builds and the update feed.

### Is this the same app as Vibe Notch?

No. Vibe Notch (`farouqaldori/vibe-notch`) is a separate project that used to be called Claude Island. This app is `esgvio/ClaudeIsland`.

---

Claude Island is an unofficial app and is not affiliated with Anthropic. Found a problem? [Open an issue](https://github.com/esgvio/ClaudeIsland/issues).
