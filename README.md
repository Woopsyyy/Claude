# Claude AI Developer Workspace

![Claude AI Developer Workspace Banner](claude_banner.png)

A pre-configured, production-ready environment layout for the Claude AI CLI / Claude Code assistant. This repository provides a complete template to customize your Claude interface, load dynamic developer plugins, enable Model Context Protocol (MCP) servers, and customize the terminal status line interface.

## 📊 Environment Quick Stats

![Theme](https://img.shields.io/badge/Theme-Dark-blueviolet?style=for-the-badge&logo=visual-studio-code)
![Model](https://img.shields.io/badge/Active--Model-Claude%203%20Opus-orange?style=for-the-badge&logo=anthropic)
![Plugins](https://img.shields.io/badge/Active--Plugins-7-brightgreen?style=for-the-badge)
![MCP Servers](https://img.shields.io/badge/MCP--Servers-2-blue?style=for-the-badge)

---

## 🛠️ Included Configurations

This repository replicates a complete developer environment using the following files:

| File | Purpose | Description |
| :--- | :--- | :--- |
| [`CLAUDE.md`](CLAUDE.md) | **System Instructions** | Custom instruction rules (e.g. Apache/XAMPP `.htaccess` guidelines). |
| [`settings.json`](settings.json) | **Main Config** | Main configurations, enabled plugins, custom marketplaces, and status line scripts. |
| [`mcp_servers.json`](mcp_servers.json) | **MCP Servers** | Non-sensitive Model Context Protocol server registrations (runs via `npx`). |
| [`statusline-command.sh`](statusline-command.sh) | **Status Line Script** | Dynamic terminal shell script displaying custom `user@host:cwd` status bar. |
| [`settings.local.json.example`](settings.local.json.example) | **Local Permissions** | Example configuration for auto-approving common local dev terminal commands. |
| [`.gitignore`](.gitignore) | **Safety Filter** | Prevents sensitive credentials, caches, or OAuth tokens from leaking to git. |

---

## 🔌 Installed Plugins & Marketplaces

The configuration automatically installs and manages the following helper plugins:

### 📦 Official Anthropic Plugins
*   **Superpowers (`superpowers@claude-plugins-official`)**: Enhanced terminal and system utilities.
*   **Frontend Design (`frontend-design@claude-plugins-official`)**: Visual analysis, UI, and design skills.
*   **Playwright (`playwright@claude-plugins-official`)**: Browser testing and page scraping capabilities.
*   **Supabase (`supabase@claude-plugins-official`)**: DB orchestration and backend management.
*   **Vercel (`vercel@claude-plugins-official`)**: Integration, routing, and deployment tooling.
*   **Skill Creator (`skill-creator@claude-plugins-official`)**: Enables authoring custom task-specific skills.

### 🎨 Custom Marketplaces
*   **UI/UX Pro Max (`ui-ux-pro-max@ui-ux-pro-max-skill`)**:
    *   **Repository**: [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill)
    *   Adds premium design aesthetics guidelines and tools to construct next-level web mockups.

---

## 🌐 Model Context Protocol (MCP) Servers

This layout registers the following lightweight MCP servers. No credentials are hardcoded; users authenticate locally as prompted:

1.  **Context7 (`@upstash/context7-mcp`)**: Long-term context storage and query indexing.
2.  **Playwright (`@playwright/mcp`)**: Connects headless browser automation directly to Claude.

---

## 🚀 Quick Start / Replication Guide

To replicate this Claude environment setup in your local environment, follow these steps:

### 1. Backup Existing Configurations
If you already have a Claude CLI setup, back up your active configuration:
```bash
mv ~/.claude ~/.claude.backup
```

### 2. Clone the Repository
Clone this configuration directory directly to your home directory:
```bash
git clone https://github.com/Woopsyyy/Claude.git ~/.claude
```

### 3. Setup Local Permissions
Copy the example local configuration:
```bash
cp ~/.claude/settings.local.json.example ~/.claude/settings.local.json
```

### 4. Open Claude Code
Run your claude agent launcher or CLI command. Claude will automatically read `settings.json`, discover the marketplaces, download the enabled plugins, and start up your custom environment!

---

## 📈 Owner Stats

<p align="left">
  <a href="https://github.com/Woopsyyy">
    <img src="https://github-readme-stats.vercel.app/api?username=Woopsyyy&show_icons=true&theme=tokyonight" alt="Woopsyyy's GitHub Stats" height="180"/>
  </a>
  <a href="https://github.com/Woopsyyy">
    <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=Woopsyyy&layout=compact&theme=tokyonight" alt="Most Used Languages" height="180"/>
  </a>
</p>
