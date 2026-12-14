<div align="center">

<img src="docs/images/banner.png" alt="MuseDesk Warm Folio Banner" width="760" />

# MuseDesk

**A Warm Folio desktop multi-account studio crafted for Muse AI**

Run isolated Muse accounts side by side · Real-time avatar &amp; name sync · Dynamic portrait theming · Dual-Muse Interactive Theater · Shared Skills &amp; MCP Hub

<p>
  <a href="https://github.com/shadow1703637220-byte/muse-desk-mac/releases/latest"><img src="https://img.shields.io/github/v/release/shadow1703637220-byte/muse-desk-mac?style=flat-square&color=2E5242&label=Release" alt="Latest Release" /></a>
  <img src="https://img.shields.io/badge/Platform-macOS%20(Apple%20Silicon)-A34E2E?style=flat-square" alt="macOS (Apple Silicon)" />
  <img src="https://img.shields.io/badge/Built%20with-Electron%20%2B%20React-3B5998?style=flat-square" alt="Electron + React" />
  <img src="https://img.shields.io/github/license/shadow1703637220-byte/muse-desk-mac?style=flat-square&color=6E7065" alt="MIT License" />
</p>

[中文](./README.md) | **English**

</div>

---

> **About this repository**: This is the **macOS port** of MuseDesk, based on [Uki1206/muse-desk](https://github.com/Uki1206/muse-desk) (MIT License). It adds macOS adaptation — native traffic-light window controls, the standard macOS menu, dmg/zip packaging for Apple Silicon — and fixes a blank screen when switching to a second account. MuseDesk is an unofficial third-party client and is not affiliated with Meta or the official Muse product.

## Download & Install

### macOS (Apple Silicon)

Grab the latest macOS build from [this repository's GitHub Releases](https://github.com/shadow1703637220-byte/muse-desk-mac/releases/latest):

- **DMG**: `MuseDesk-x.x.x-arm64.dmg` (drag `MuseDesk.app` into Applications)
- **ZIP**: `MuseDesk-x.x.x-arm64.zip` (portable archive, also used for in-app updates)

CI builds are currently unsigned, so macOS Gatekeeper may block the first launch. Right-click `MuseDesk.app` and choose **Open**, or clear the quarantine attribute once:

```bash
xattr -dr com.apple.quarantine /Applications/MuseDesk.app
```

### Windows

Windows builds are published by the upstream project — grab them from [Uki1206/muse-desk Releases](https://github.com/Uki1206/muse-desk/releases/latest):

- **Installer**: `MuseDesk-Setup-x.x.x.exe` (standard NSIS installer with custom install directory & desktop shortcut support; in-app updates install silently afterward)
- **Portable**: `MuseDesk-Portable-x.x.x.exe` (zero-install standalone executable)

## Screenshots

### Dual-Muse Interactive Theater & Dynamic Portrait Accent

> Launch interactive debates, critiques, or story relays inside Split Screen using Muse's native side chats (with an optional anti-memory-pollution opener disclaimer), supporting 1-click relay and multi-round auto-relay while adapting app accent hues to the focused Muse's portrait.

<div align="center">
  <img src="docs/images/dual-theater.png" alt="Dual-Muse Interactive Theater" width="880" />
</div>

<br />

<table>
  <tr>
    <td width="50%" align="center">
      <strong>Split Screen &amp; Automatic Profile Sync</strong><br />
      <sub>Isolated account partitions with automatic Muse avatar and display-name syncing</sub>
      <br /><br />
      <img src="docs/images/split-avatars.png" alt="Split Screen & Profile Sync" />
    </td>
    <td width="50%" align="center">
      <strong>Shared Skills &amp; MCP Hub</strong><br />
      <sub>Audit custom Skills and remote/stdio MCPs and batch-sync to other accounts in one click</sub>
      <br /><br />
      <img src="docs/images/skills-mcp-hub.png" alt="Shared Skills & MCP Hub" />
    </td>
  </tr>
</table>

<div align="center">
  <p><strong>Desktop Mini Companion (<code>Ctrl+M</code>)</strong><br />
  <sub>Collapses into a <code>420×680</code> always-on-top compact window with quick avatar switching and exact window restoration</sub></p>
  <img src="docs/images/mini-companion.png" alt="Desktop Mini Companion Mode" width="340" />
</div>

## Key Features

- **Strict Account Isolation**: Each account runs in its own `persist:muse-acct-<id>` session partition with isolated cookies, storage, and cache. OAuth login popups automatically inherit the parent account's session.
- **Instant Account Switching**: Built on Electron `WebContentsView`—switching accounts toggles view visibility without reloading pages or losing conversation state.
- **Side-by-Side Split Screen**: Open any two accounts simultaneously with a draggable 25%–75% splitter.
- **Warm Folio UI**: Warm paper canvas, elevated ivory cards, forest-green ink accents, bookmark ribbons, translucent dialog backdrops, and Light / Dark / System themes. On macOS it uses the native traffic-light window controls and standard menu; on Windows it follows the Windows 11 Mica look.
- **Silent Background Preloading**: Automatically warms up secondary accounts once the primary account settles, eliminating blank first-switch waits.
- **Real-Time Muse Profile Sync**: Starts accounts with `Muse 1` / `Muse 2` defaults and automatically syncs your real Muse avatar and display name once signed in (supports manual upload or re-sync).
- **Dynamic Portrait Accent**: Extracts each Muse's dominant portrait hue with WCAG contrast clamping and smoothly adapts app accent colors as you switch accounts.
- **Dual-Muse Interactive Theater**: Launch interactive debates, critiques, or story relays inside Split Screen using Muse's native side chats (with an optional anti-memory-pollution opener disclaimer), supporting 1-click relay and 2/3/5-round auto-relay.
- **Desktop Mini Companion (`Ctrl+M`)**: Collapse into a `420×680` always-on-top compact window with quick avatar pill switching; restores exact window bounds when exited.
- **Cross-Muse Scheduled Tasks Digest**: Aggregates scheduled tasks from every Muse account's profile drawer into one unified **Tasks** modal.
- **Shared Skills & MCP Hub**: Audit installed custom Skills (`SKILL.md`) and remote/stdio MCP tools from your primary account and batch-sync them to any other account in one click.
- **Productivity & Privacy Suite**:
  - `Ctrl+1~9` jump to account, `Ctrl+Tab` cycle accounts
  - `Ctrl+T` / `Ctrl+W` sub-tabs per account, `Ctrl+K` Command Palette, `Ctrl+F` find in page
  - `Ctrl+\` toggle split screen, `Ctrl+M` Mini Companion, `Alt+Shift+M` global show/hide
  - Per-account memory monitor, auth-expiry alerts, cooldown timers with desktop notifications, proxy latency & exit IP tester
  - Auto-hibernation / 1-click hibernate inactive accounts, PIN privacy lock, `.zip` full environment backup/restore, and silent in-app auto-updates

## Local Development & Packaging

```bash
# Install dependencies
npm install

# Typecheck & build
npm run typecheck
npm run build

# Launch desktop app
npm start

# Package macOS dmg & zip for Apple Silicon (outputs to release/)
npm run dist:mac

# Package Windows Setup & Portable installers (outputs to release/)
npm run dist
```

## Automated Releases

Push any `v*` tag to trigger `.github/workflows/release.yml`, which typechecks and builds on both platforms — Windows Setup + Portable `.exe` installers and macOS arm64 `.dmg` / `.zip` — extracts matching release notes from `CHANGELOG.md`, and publishes everything to this repository's GitHub Releases. The workflow can also be run manually from the Actions tab (`workflow_dispatch`) to produce build artifacts without publishing a release.

```bash
git add .
git commit -m "chore: release vX.Y.Z"
git tag vX.Y.Z
git push origin mac-port
git push origin vX.Y.Z
```

> ⚠️ Push only the single new tag — **never use `--tags`**: this local clone still holds the upstream tags (v1.0.0–v1.5.3), and `--tags` would push all of them.

## Business & Support

**Business inquiries**: For custom development, feature collaboration, or promotion, feel free to email [shadow1703637220@gmail.com](mailto:shadow1703637220@gmail.com).

**Support**: If this macOS port helps you, consider buying the maintainer a coffee ☕ (WeChat Pay / Alipay):

<div align="center">
  <img src="docs/images/sponsor-wechat.svg" alt="WeChat Pay" width="220" />
  <img src="docs/images/sponsor-alipay.svg" alt="Alipay" width="220" />
</div>

## License & Attribution

Based on [Uki1206/muse-desk](https://github.com/Uki1206/muse-desk) (MIT License). The original author's copyright notice is retained in [LICENSE](./LICENSE), with modifications copyrighted by this repository's maintainer.

This project is an unofficial third-party client and is not affiliated with Meta or the official Muse product.
