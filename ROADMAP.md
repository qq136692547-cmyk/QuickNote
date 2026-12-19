# 🗺️ QuickNote Public Product Roadmap

Welcome to the public roadmap for **QuickNote**.  
We build in public and prioritize features based on developer community feedback and GitHub Stars ⭐️.

---

## 🟢 v0.1.0 — Foundation & Production Launch (Shipped)
- [x] **Rust + Tauri Core**: Lightweight memory footprint, sub-50ms global summon.
- [x] **Global Hotkey Daemon**: System-wide `Ctrl+Shift+Q` listener with zero-stealing focus dismissal.
- [x] **Local SQLite Engine**: Fast WAL-mode database with FTS5 instant full-text search.
- [x] **Floating Acrylic Pin Card**: Keep temporary credentials, regex, or query templates pinned on top.
- [x] **Dual-Track AI Integration**: Official 5-key load-balanced Cloudflare edge gateway + perpetual BYOK mode.
- [x] **Offline Ed25519 Licensing**: Pure mathematical signature verification for Lifetime Pro.
- [x] **Official Landing Page**: High-performance showcase at `https://anan.lat/`.

---

## 🔵 v0.2.5 — Encrypted Vault AAD v2 & Built-in Local MCP Server (Current Release)
- [x] **AES-256-GCM AAD v2 Binding**: Authenticated metadata binding, Argon2id KDF, Windows DPAPI seamless unlock, and zero FTS5 secret residue.
- [x] **Built-in Local MCP Server**: Stdio server (`QuickNote.exe --mcp` / `quicknote-mcp.exe`) with 12 tools, atomic `batch_update_notes`, incremental `add_tags`/`remove_tags`, `untagged_only` filter, and SQL+Rust sensitive-category isolation.
- [x] **5-Client Quick Config**: Ready-to-copy JSON config for Claude Desktop, Cursor, Windsurf, Antigravity, and Generic stdio MCP clients.
- [x] **True Stealth Portable Mode (`portable.flag`)**: Keeps all data, images, logs, and WebView2 cache inside sibling `.\data\`.
- [x] **Desktop Sticky Notes & Dual Themes**: Floating always-on-top sticky windows (`Alt+S`), Geek Dark / Paper Light themes, 1-click BYOK `/v1/models` discovery.

---

## 🟡 v0.3.0 — Power User & Snippet Expansion (2027)
- [ ] **Clipboard History Listener**: Option to capture recent clipboard items with sensitive data auto-masking.
- [ ] **Syntax Highlighting & Code Sandboxing**: Built-in code editor with one-click copy and format.
- [ ] **Global Quick Math & Unit Conversion**: Type inline formulas like `1440 / 60` or `0x7F in dec` and evaluate on the fly.
- [ ] **Custom Shortcut Rebinding**: Support custom global shortcuts beyond `Ctrl+Shift+Q`.

---

## 🟣 v0.4.0 — Workspaces & Community Ecosystem (2027)
- [ ] **Prompt Template Marketplace**: Community-curated System Prompts (Refactoring, SQL Optimizer, Unit Test Generator).
- [ ] **End-to-End Encrypted WebDAV / S3 Sync**: Optional peer-to-peer or private cloud backup for multi-device syncing.
- [ ] **Raycast / Alfred Style Quick Actions**: Slash command workflow triggerable directly from the scratchpad (`/clean`, `/curl2python`, `/json2ts`).

---

## 💡 Have a Feature Request?

Have an idea that would streamline your developer workflow?  
Submit an idea on [GitHub Issues](https://github.com/qq136692547-cmyk/QuickNote/issues)!
