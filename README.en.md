# Awesome DSH Plugins 2027

A continuously maintained, task-oriented directory of DeepSeek Harness (DSH) plugins, skills, clients and companion projects.

**[中文](README.md)** · [Installation](#installation) · [Evaluation notes](#quality-notes) · [Suggest a project](CONTRIBUTING.md)

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![GitHub stars](https://img.shields.io/github/stars/Herdeny/awesome-dsh-plugins-2027?style=social)](https://github.com/Herdeny/awesome-dsh-plugins-2027)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
![Last updated: 2026-12-26](https://img.shields.io/badge/last--updated-2026--12--26-brightgreen.svg)
![Projects: 375](https://img.shields.io/badge/projects-375-orange.svg)

<!-- catalog-summary:start -->
**375 projects**: 344 in the main catalog and 31 ecosystem resources. Entry types and install methods vary; inclusion does not imply a successful runtime test.
<!-- catalog-summary:end -->

<a id="find-by-need"></a>

## Find by task

| What do you want to do? | Start here |
| --- | --- |
| Code, organize tasks or develop plugins | [Development tools](#development-tools) · [Testing & QA](#testing-qa) · [Templates](#examples-templates) |
| Research papers, process materials or study | [Research & integrations](#mcp-integrations) · [Development tools](#development-tools) |
| Retain project knowledge or manage long contexts | [Memory & context](#memory-context) |
| Create designs, images or multimodal workflows | [Design & creative](#design-creative) · [Vision](#vision) |
| Improve the interface, themes or conversations | [Web UI](#web-ui) · [Themes](#themes-appearance) · [Sessions & messages](#sessions-messages) |
| Use DSH on desktop, mobile or other channels | [Desktop & clients](#desktop-clients) · [Platforms & channels](#platforms-channels) |
| Connect models, track costs or inspect permissions | [Models & quota](#models-quota) · [Security & audit](#security-audit) |

<a id="recent-additions"></a>

## Recent additions

The latest six additions. Dates link to catalog inclusion commits; this order is not a quality ranking.

<!-- recent-additions:start -->
| Added | Project | Purpose |
| --- | --- | --- |
| [2026-12-25](https://github.com/Herdeny/awesome-dsh-plugins-2027/commit/e9743bc381c4f1ba895235e59b905e77038ab222) | [zmq6931/dsh-chat-font-zoom-ad](https://github.com/zmq6931/dsh-chat-font-zoom-ad) | Adjust conversation and draft font sizes with composer controls |
| [2026-12-24](https://github.com/Herdeny/awesome-dsh-plugins-2027/commit/00db38cf85e464d70e4fd819c0f75e077e1841e6) | [AleksRoyal/dsh-gigachat](https://github.com/AleksRoyal/dsh-gigachat) | Connect Cloud.ru and GigaChat model services |
| [2026-12-23](https://github.com/Herdeny/awesome-dsh-plugins-2027/commit/6c4bbf00daaf1080bab78d6ff7f931a52b8567e2) | [BullModel/dsh-plugin-bullmodel](https://github.com/BullModel/dsh-plugin-bullmodel) | Use BullModel gateway and compare public pricing |
| [2026-12-23](https://github.com/Herdeny/awesome-dsh-plugins-2027/commit/fa790d092e41c18d53d844d8423aeb3e62423148) | [OakcoderX/solopup-memory](https://github.com/OakcoderX/solopup-memory) | Keep project agreements and source quotes across sessions |
| [2026-12-21](https://github.com/Herdeny/awesome-dsh-plugins-2027/commit/06f1f4b9628518449fe9e26f3c41eaa69711163c) | [TheStreamCode/deepseek-harness-theme-abyssal-whale](https://github.com/TheStreamCode/deepseek-harness-theme-abyssal-whale) | Switch pixel-art whale palettes with DSH Appearance |
| [2026-12-20](https://github.com/Herdeny/awesome-dsh-plugins-2027/commit/8f5103413de89f33c0a6e0f2fb9b2223821515fd) | [KyoMio/dsh-zen-remote](https://github.com/KyoMio/dsh-zen-remote) | Access DSH sessions remotely through Web/PWA or desktop pairing |
<!-- recent-additions:end -->

<a id="contents"></a>

## Categories

- [🔌 Development tools](#development-tools)
- [🎨 Design & creative](#design-creative)
- [👁️ Vision](#vision)
- [🖥️ Web UI](#web-ui)
- [🎨 Themes & appearance](#themes-appearance)
- [💰 Models & quota](#models-quota)
- [🧪 Testing & QA](#testing-qa)
- [📦 Examples & templates](#examples-templates)
- [💬 Sessions & messages](#sessions-messages)
- [🎮 Just for fun](#just-for-fun)
- [🧩 MCP & integrations](#mcp-integrations)
- [🧠 Memory & context](#memory-context)
- [🔒 Security & audit](#security-audit)
- [💻 Desktop & clients](#desktop-clients)
- [🌐 Platforms & channels](#platforms-channels)
- [🌱 Ecosystem](#ecosystem)
- [Official resources](#official-resources)
- [Installation & compatibility](#installation)
- [Evaluation notes](#quality-notes)
- [Contributing](#contributing)

<a id="installation"></a>

## Installation & compatibility

Read the type at the end of each entry. A `Plugin` follows its upstream instructions for the target DSH profile; `Skill`, `MCP`, `Preset`, `Client`, `Template`, `Tool` and `Directory` use different workflows. `Mixed` combines several forms; `Integration` connects another system. `Theme` denotes appearance packages; `Framework` and `Resource` follow their own instructions. Types reflect the available feature descriptions and help navigation; they are not successful-install claims.

The examples below have had their installation documentation and entry points checked, without installing or running the software here. Check upstream for current DSH compatibility, model requirements and external services.

| Project | Installation source | Scope & requirements | Docs checked |
| --- | --- | --- | --- |
| Notification sounds | Enter `dsh-plugin-notify-sounds@1.9.2` in the plugin manager; [docs](https://github.com/BillCx330/dsh-plugin-notify-sounds) | Web interface and desktop host; browser audio and system notifications depend on permission settings | 2026-11-01 |
| Harbor | Enter `@zseven-w/dsh-harbor@0.1.0-rc.4` in the plugin manager; [docs](https://github.com/ZSeven-W/dsh-harbor) | Installed-plugin inventory; optional upgrade preflight downloads a target host and imports plugin entry points | 2026-11-18 |
| StudyHub | Complete [v4.1.0 release package](https://github.com/EricWang1358/dsh-web-studyhub/releases/tag/v4.1.0); add the tgz as documented | DSH 0.2; question generation needs a configured model, transcription needs its service, and provider charges may apply | 2026-11-01 |
| Zotero | Enter `dsh-zotero` in the plugin manager; [docs](https://github.com/Vncntvx/dsh-zotero) | Running Zotero 7+ with its local API enabled; writes require Zotero 10 | 2026-11-01 |

Entries within each category are sorted **by repository name, case-insensitively**. Stars are snapshots. A missing QC score does not indicate poor quality, and an existing score does not validate the current version; see [evaluation notes](#quality-notes).

<!-- catalog:start -->

<a id="development-tools"></a>

## 🔌 Development tools

- [1420079678-ctrl/agent-body](https://github.com/1420079678-ctrl/agent-body) - Modular agent extensions for on-demand tools, task-state coordination, memory consolidation and failure review (⭐3) · `Plugin`
- [1692775560/dsh-Mimir-Academic-research](https://github.com/1692775560/dsh-Mimir-Academic-research) - Mimir all-in-one academic research workbench: LaTeX live-compile, arXiv paper management, experiment tracking, metric charts and GPU-server SSH task orchestration (⭐223) · `Plugin`
- [a735624258/dsh-skill-picker](https://github.com/a735624258/dsh-skill-picker) - WorkBuddy-style skill picker for DeepSeek Harness: pick a skill in the composer and insert the official /skill-name gesture with your message (⭐26) · `Plugin`
- [akira399/dsh-godot-skill](https://github.com/akira399/dsh-godot-skill) - Godot Engine 4.x full-stack game-development skill plugin that registers the godot-4-development skill at runtime (⭐23) · `Mixed`
- [chenqianyu486-sys/dsh-zju-lecture-note](https://github.com/chenqianyu486-sys/dsh-zju-lecture-note) - Turn ZJU Classroom captions into Markdown study notes and optionally render PDFs with Typst. Requires Python 3.9+ and a model for note generation, with ZJU sign-in for restricted courses (⭐5) · `Plugin`
- [christopherarter/superpowers-reasonix](https://github.com/christopherarter/superpowers-reasonix) - Superpowers skill port to the Reasonix coding harness (DeepSeek-native terminal agent, DSH-ecosystem ready) (⭐94) · `Skill`
- [chuspeeism/dashi-taskboard](https://github.com/chuspeeism/dashi-taskboard) - Modern, flexibly embeddable task panel supporting Codex and DeepSeek Harness (⭐3419) · `Tool`
- [DCspirit-23/DSH-inspired-Code-Simplification-Skill](https://github.com/DCspirit-23/DSH-inspired-Code-Simplification-Skill) - Codex skill adapted from DSH's official dsh-find-simplifications: find and apply code-simplification opportunities (⭐28) · `Skill`
- [deepseek-ai/deepseek-harness](https://github.com/deepseek-ai/deepseek-harness) - Official DeepSeek Harness repo, the "everything is a plugin" framework (⭐266362) · `Framework`
- [dhicoc/dsh-reverse-skill](https://github.com/dhicoc/dsh-reverse-skill) - The complete reverse-skill (85 SKILL.md) as a DeepSeek Harness (dsh) Cordis plugin: reverse engineering, authorized pentesting and security research skill pack (⭐118) · `Mixed`
- [dream-num/dsh-univer-office](https://github.com/dream-num/dsh-univer-office) - Official Univer office plugin: spreadsheets, docs, slides, canvases and relational tables in one runtime, with connected data, validation and isolated worktrees for multi-agent collaboration (⭐644) · `Plugin`
- [dsh-wsl-workspace-maintainers/dsh-wsl-workspace](https://github.com/dsh-wsl-workspace-maintainers/dsh-wsl-workspace) - WSL workspaces on Windows: add Linux workspaces from the DSH interface and run session shell and file tools inside the selected distribution (⭐103) · `Plugin`
- [edison7009/EchoBird](https://github.com/edison7009/EchoBird) - One-click install + model switch across 15+ coding agents: Claude Code, Codex, Grok, DSH, Kimi, Qwen, Aider and more (⭐3467) 🛡️QC:21 🔴 · `Tool`
- [EricWang1358/dsh-web-studyhub](https://github.com/EricWang1358/dsh-web-studyhub) - StudyHub learning plugin: source-linked questions from course materials and notes, spaced review, weak-point analysis and recording transcription (⭐157) · `Plugin`
- [ExElectron/dsh-tool-hongtou](https://github.com/ExElectron/dsh-tool-hongtou) - Red-header Chinese official document generator: a two-stage decoupled pipeline (LLM-structured outline + deterministic Word 2003 XML layout rendering) (⭐27) · `Plugin`
- [FeatherHunter/dsh-mattpocock-skills-deck](https://github.com/FeatherHunter/dsh-mattpocock-skills-deck) - MattSkillsDeck: turns mattpocock/skills into a visible, dispatchable task board inside DSH (⭐50) · `Mixed`
- [Fei2411/DS-Bot](https://github.com/Fei2411/DS-Bot) - DSH bot-team workspace with a coordinating main bot, inter-bot messages, group chats and persistent memory; available as a plugin and desktop app (⭐4593) · `Mixed`
- [foryourhealth111-pixel/Vibe-Skills](https://github.com/foryourhealth111-pixel/Vibe-Skills) - General-purpose Skill router that auto-routes local Skills and orchestrates harness workflows, DSH included (⭐3783) 🛡️QC:0 🔴 · `Mixed`
- [HiWhaleW/dsh-toolbox](https://github.com/HiWhaleW/dsh-toolbox) - Local-first DSH toolbox: product research, context switching, plugin preflight and compatibility monitoring in a safety-focused visual control panel (⭐29) · `Plugin`
- [hluica/dsh-parent-instructions](https://github.com/hluica/dsh-parent-instructions) - Use a parent-root marker to add ancestor AGENTS.md guidance to nested Git workspaces, with source paths and size limits. Requires a local dependency build and targets DSH 0.2.2-rc.3 onward (⭐0) · `Plugin`
- [JingHao-Leon/dsh-alpha-desk](https://github.com/JingHao-Leon/dsh-alpha-desk) - Alpha Desk: a compliance-first AI investment desk skill pack turning an agent session into multi-strategy fund backtesting & research (⭐39) · `Skill`
- [KelaoHu/dsh-lowtide](https://github.com/KelaoHu/dsh-lowtide) - Time-shifting task delegation for DSH: plan tasks at leisure, let them run unattended off-peak and come back to a report; human-adjudicated, desktop + web (⭐157) · `Plugin`
- [LayneChai/superpowers-dsh](https://github.com/LayneChai/superpowers-dsh) - Superpowers skills for DeepSeek Harness: TDD, debugging, planning and collaboration skills adapted from obra/superpowers (⭐88) · `Skill`
- [LHCWN/dsh-triage-desk](https://github.com/LHCWN/dsh-triage-desk) - GitHub triage inbox for review and re-review requests, merge-ready PRs, failing CI and issues, with task prompts and terminal launches for local or SSH coding agents. Requires DSH >=0.2.2-rc.2 <0.3 and signed-in gh; agents and SSH need separate setup and may incur model fees (⭐2) · `Plugin`
- [liceses/dsh-gitbash-preset](https://github.com/liceses/dsh-gitbash-preset) - One-click Git Bash (minimal mode) agent preset: maps DSH minimal mode's bash calls into a Git Bash environment (⭐135) · `Preset`
- [linhut/gongwen-skill](https://github.com/linhut/gongwen-skill) - Full-pipeline Chinese official-document tool: GB/T 9704 format check/repair, content polish, templates, Markdown-to-doc conversion, fact verification; native DSH skill support (⭐41) · `Skill`
- [loongsuite/dsh-plugin](https://github.com/loongsuite/dsh-plugin) - OpenTelemetry tracing for agent turns, model and tool calls, latency and token usage, with OTLP export (⭐24) · `Plugin`
- [maci0/dsh-alias](https://github.com/maci0/dsh-alias) - Manage custom slash commands with /alias, expanding to commands or prompts with argument substitution and a four-level nesting limit. Sidebar and plugin card share settings; requires DSH 0.2.2-rc.4 onward and accepts no attachments (⭐0) · `Plugin`
- [MiaoQichuan/new-litigation-visualization](https://github.com/MiaoQichuan/new-litigation-visualization) - Litigation visualization toolkit for lawyers: redraw messy case charts into court-ready figures, or read case files to draw a precise timeline; Claude Skill / DSH compatible (⭐49) · `Skill`
- [MichengAI/dsh-skills-manager](https://github.com/MichengAI/dsh-skills-manager) - Load and safely manage local Agent Skills within DSH (⭐34) · `Plugin`
- [omdsh-dev/dsh-custom-tool](https://github.com/omdsh-dev/dsh-custom-tool) - Create and manage sandboxed JavaScript tools in DSH with a Monaco editor and a model-driven lifecycle (⭐23) · `Plugin`
- [omdsh-dev/dsh-toolkit](https://github.com/omdsh-dev/dsh-toolkit) - Zero-dependency DSH toolkit collection: ten deterministic tools (time/encoding/json/calculator/csv/regex/markdown/diff/stat/schema) with one-click install (⭐28) · `Plugin`
- [omdsh-dev/dsh_workflow](https://github.com/omdsh-dev/dsh_workflow) - Persistent multi-agent workflows with task dispatch, observability, execution governance and recovery (⭐108) · `Plugin`
- [PerryLink/dsh-industry-research](https://github.com/PerryLink/dsh-industry-research) - Industry & company research domain pack: methodology skills, industry-chain maps, public-source policy/news tracking, company cards and auditable reports (research only) (⭐64) · `Skill`
- [PerryLink/dsh-plugin-guide](https://github.com/PerryLink/dsh-plugin-guide) - Community-maintained plugin development knowledge base with an on-demand skill, version migration references, scaffolding and static-check CLI (⭐64) · `Mixed`
- [qkycir-123/dsh-run2skill](https://github.com/qkycir-123/dsh-run2skill) - Automatically turns successful DeepSeek Harness sessions into reusable, reviewable Agent Skills (⭐99) · `Plugin`
- [RealSeaberry/AutoMCM-Pro](https://github.com/RealSeaberry/AutoMCM-Pro) - Full-stack math-modeling competition skill: AI autopilot with human copilot, GitOps pipeline and enforced code self-verification; works with Claude Code / Codex / opencode / DSH (⭐224) · `Skill`
- [Rianico/dsh-better-edit](https://github.com/Rianico/dsh-better-edit) - Hash-anchored read/edit/undo_last_edit tools for DSH: no drifted edits, fewer tokens, lower cost (⭐22) · `Plugin`
- [rootkiller6788/dsh-launcher](https://github.com/rootkiller6788/dsh-launcher) - Unlocks the DSH pluggable-kernel model: orchestrates Runtime, Provider, Plugin, Skill and MCP capabilities in one place (⭐22) · `Mixed`
- [sandbaseai/sandbase-skills](https://github.com/sandbaseai/sandbase-skills) - 88 installable open-source Agent Skills for research, social intelligence, marketing and business workflows — Codex, Claude Code, Cursor, Gemini CLI and DSH compatible (⭐129) · `Skill`
- [SheberDavid/v4-flash-godmode-opencode-go](https://github.com/SheberDavid/v4-flash-godmode-opencode-go) - DSH agent preset that flips opencode-go's DeepSeek V4 Flash from ghost mode to god mode (⭐499) 🛡️QC:25 🔴 · `Preset`
- [shengsheng90/DSH-taskboard](https://github.com/shengsheng90/DSH-taskboard) - Native local taskboard plugin for DSH: SQLite-backed projects, agent claim/review and a native Web UI — no iframe, no second chat runtime (⭐327) · `Plugin`
- [skymecode/deepseek-harness-for-vscode](https://github.com/skymecode/deepseek-harness-for-vscode) - Native VS Code coding-agent extension for DeepSeek Harness: session management, streaming Markdown, slash commands and a plugin center — no WebUI served, no setup (⭐145) · `Integration`
- [Smalldy/godot-bridge](https://github.com/Smalldy/godot-bridge) - Godot 4.x game driver: launches and drives a running Godot game through its in-game TCP interaction server, replacing godot-mcp with native agent tools (⭐26) · `Plugin`
- [songyang0603/ds-spec-loop](https://github.com/songyang0603/ds-spec-loop) - Portable Agent Skill for repository-native Spec programming, informed by public DeepSeek Harness engineering patterns (⭐38) · `Skill`
- [SPYfighting/dsh-science-plugin](https://github.com/SPYfighting/dsh-science-plugin) - Choose experts and skills per project to organize papers, research tasks, citations and figures. Supports DSH Web 0.2.2-rc.3/rc.5 and 0.2.3-alpha.2; SSH connections require a trusted host-key fingerprint confirmed in advance (⭐0) · `Plugin`
- [T-Auto/dsh-ops](https://github.com/T-Auto/dsh-ops) - DSH toolkit for file search and editing, on-demand tool loading and a typed PTC SDK, with Windows Bash integration (⭐4830) · `Plugin`
- [tong-io/tongflow](https://github.com/tong-io/tongflow) - Multimodal workflow studio & engine (canvas + Python plugin engine) with the dsh-tongflow studio plugin (⭐1005) 🛡️QC:30 🟠 · `Mixed`
- [xiaobright/dsh-anchored-standard](https://github.com/xiaobright/dsh-anchored-standard) - Two-phase DSH preset: minimal-aligned bootstrap then full-standard alignment (⭐3731) 🛡️QC:31 🟠 · `Preset`
- [Yourdaylight/stock_datasource](https://github.com/Yourdaylight/stock_datasource) - Local Tushare financial data source with HTTP, MCP and DSH skill interfaces and multichannel alerts (⭐184) · `Mixed`
- [zuwenyin/dsh-plugin-upgrader](https://github.com/zuwenyin/dsh-plugin-upgrader) - Manage plugin versions, batch upgrades and version switches with progress, cancellation and registry settings. Flags build scripts awaiting user approval. Upstream verified DSH 0.2.1-rc.5 (⭐3) · `Plugin`
- [Zvyan/PromptForge](https://github.com/Zvyan/PromptForge) - Multi-platform prompt-engineering framework: 56 structured templates across 9 domains, 118 presets and native DSH / Cursor / Claude / OpenAI adapters, with a FastAPI Web UI and Typer CLI (⭐26) · `Skill`

<a id="design-creative"></a>

## 🎨 Design & creative

- [439436269-ctrl/dsh-preview-stl](https://github.com/439436269-ctrl/dsh-preview-stl) - Sidebar preview for binary and ASCII STL meshes, with interactive 3D viewing, size, volume and watertightness analysis. Requires WebGL (⭐0) · `Plugin`
- [devin-axis/deepseek-design](https://github.com/devin-axis/deepseek-design) - Editable design system: AI generation, visual editing, template marketplace and PPT (⭐1638) 🛡️QC:17 🔴 · `Plugin`
- [EthanYoQ/AI-Novel-Writer](https://github.com/EthanYoQ/AI-Novel-Writer) - AI novel-writing software: turns inspiration, characters, worldbuilding, outlines, drafting, review and revision into a controllable workflow; Windows/macOS desktop apps, Ollama integration and a DSH plugin preview (⭐806) · `Mixed`
- [hldz-top/dsh-story-weaver](https://github.com/hldz-top/dsh-story-weaver) - Stage-specific models for long fiction, resumable drafts, and continuity reviews, with a local interactive HTML archive. npm install; needs DSH 0.2.2-rc.3 to below 0.3.0 and Node 22.19+ on 22.x or 24+ (⭐13) · `Plugin`
- [kingselyjoe/video-shotcraft-dsh](https://github.com/kingselyjoe/video-shotcraft-dsh) - Cinematic product-video Agent Skill for DSH: 152 shot recipe cards, Remotion templates, code components and audio assets (⭐23) · `Skill`
- [kwhi6693-web/photo-abstract-editorial](https://github.com/kwhi6693-web/photo-abstract-editorial) - Photo-to-editorial Skill with Original (Codex) and V3 Adaptive editions: scene-aware layouts, creative controls and strict-fidelity compositing (⭐97) · `Skill`
- [LaplaceYoung/dsh-directorx](https://github.com/LaplaceYoung/dsh-directorx) - DirectorX as a DeepSeek Harness plugin: AI video/image/audio skills, a knowledge corpus and configurable vision/image/video/audio model tools (⭐29) · `Plugin`
- [LiPu-jpg/Openwrite](https://github.com/LiPu-jpg/Openwrite) - dsh-Openwrite: OpenWrite's novel-writing plugin for DeepSeek Harness — unified creation Agent, 90 fiction tools, a native workbench and a standard review DAG (⭐691) · `Plugin`
- [oceanz0312/dsh-lovideo](https://github.com/oceanz0312/dsh-lovideo) - Uses a configured model to generate storyboards and subtitles, then renders and exports MP4 locally via a browser and FFmpeg (⭐6) · `Plugin`
- [shanliuling/dsh-image-gen](https://github.com/shanliuling/dsh-image-gen) - Generate images directly in DeepSeek Harness chats (⭐320) · `Plugin`
- [sonhoang23/dsh-mindmap](https://github.com/sonhoang23/dsh-mindmap) - Native Markdown mind map previews in DSH Web with zoom, layouts, folding and MD/SVG/PNG export; optional Better Sidebar integration supports version-checked file saves. Experimental source install; requires Node ≥24.9 and pnpm (⭐8) · `Plugin`
- [zenstory-ai/oh-story-dsh](https://github.com/zenstory-ai/oh-story-dsh) - Novel writing and short-drama production for DSH, powered by Oh Story and Drama Skills (⭐649) · `Mixed`
- [zhaiyateng/dsh-design-skills](https://github.com/zhaiyateng/dsh-design-skills) - Design-aesthetics skill pack for DSH: dark-saas, Apple-minimal, neo-neumorphism, brutalism, glassmorphism and Japanese-minimal — keeps vibe-coded sites off the AI look (⭐22) · `Skill`
- [zseven-w/dsh-openpencil](https://github.com/zseven-w/dsh-openpencil) - OpenPencil preview, inspect and edit plugin (⭐200) 🛡️QC:64 🟡 · `Plugin`

<a id="vision"></a>

## 👁️ Vision

- [anionex/dsh-vision-toolkit](https://github.com/anionex/dsh-vision-toolkit) - Intent-based image QA, long-screenshot OCR and UI restoration for text-only models (⭐917) 🛡️QC:65 🟡 · `Plugin`
- [hisence999/DSH-vision](https://github.com/hisence999/DSH-vision) - Text-only models can send images directly: auto-converted to text descriptions; multimodal models pass through untouched; read_image tool works (⭐34) 🛡️QC:38 🟠 · `Plugin`
- [HuanLinOTO/dsh-plugin-mineru](https://github.com/HuanLinOTO/dsh-plugin-mineru) - Exposes MinerU document-parsing tools to the model: PDF/images/DOCX/PPTX/XLSX to structured Markdown/JSON (⭐43) · `Plugin`
- [jing-hy/picturereader](https://github.com/jing-hy/picturereader) - Pixel-to-text image reading for text-only models: image_scan/image_ocr/image_sample tools + image-reading skill, fully local (⭐34) 🛡️QC:44 🟠 · `Mixed`
- [liustack/modlens](https://github.com/liustack/modlens) - The first vision plugin for DSH, a vision bridge for text-only agents (⭐4641) 🛡️QC:43 🟠 · `Plugin`
- [oil-oil/dsh-vision](https://github.com/oil-oil/dsh-vision) - Near-native image understanding for DeepSeek Harness (⭐83) 🛡️QC:69 🟡 · `Plugin`
- [SAOS-3624/dsh-video-storyboard](https://github.com/SAOS-3624/dsh-video-storyboard) - Shot-based storyboards with timestamps, segment zoom, transcript lookup and subtitle extraction; requires ffmpeg and ffprobe (⭐351) · `Plugin`
- [tianmingwan/dsh-vision-any](https://github.com/tianmingwan/dsh-vision-any) - Paste images into text-only DSH agents; any OpenAI-compatible, Anthropic or Gemini vision API (⭐22) 🛡️QC:61 🟡 · `Plugin`
- [william-jin-cmu/dsh-vision](https://github.com/william-jin-cmu/dsh-vision) - view_image tool bridging any OpenAI-compatible VLM (free Zhipu tier by default; 4 vendors, 10 models tested) (⭐32) 🛡️QC:47 🟠 · `Plugin`
- [WinterOne-hub/dsh-voice-notes](https://github.com/WinterOne-hub/dsh-voice-notes) - Transcribe recordings and dictation locally with SenseVoice in DSH Desktop, replay recording history, and insert text into drafts. Supports macOS and offers a Windows x64 preview. Optional cleanup and translation call the selected model (⭐0) · `Plugin`
- [xiincs/claude-code-vision-skill](https://github.com/xiincs/claude-code-vision-skill) - Doubao/Qwen/GPT-4o vision for screenshot, UI and chart analysis (⭐165) 🛡️QC:17 🔴 · `Plugin`
- [ysr666/dsh-vision-router](https://github.com/ysr666/dsh-vision-router) - Built-in free vision chain for text-only DSH agents (⭐998) 🛡️QC:52 🟡 · `Plugin`
- [Yts1919/dsh-vision-complete](https://github.com/Yts1919/dsh-vision-complete) - Multimodal plugin: image, OCR, object detection, video understanding, speech-to-text and screenshots (⭐42) 🛡️QC:25 🔴 · `Plugin`

<a id="web-ui"></a>

## 🖥️ Web UI

- [01Virex/dsh-status-rotator](https://github.com/01Virex/dsh-status-rotator) - Rotates the DSH Web status line through 1063 meme phrases: typewriter, rainbow gradient, danmaku, 12 theme packs, all editable from the settings page (⭐77) 🛡️QC:78 🟢 · `Plugin`
- [Aisland-SJL/dsh-worktable](https://github.com/Aisland-SJL/dsh-worktable) - Agent-project workbench for DeepSeek Harness: sidebar app drawer, dockable split workspace and a live control room watching every project (⭐512) · `Plugin`
- [beacon-ai-labs/dsh-explore](https://github.com/beacon-ai-labs/dsh-explore) - Find interactive projects in chat, try them in the DSH sidebar and draft a variation with credit to the original creator (⭐1) · `Plugin`
- [buhuikongpan/dsh-pluginmanager](https://github.com/buhuikongpan/dsh-pluginmanager) - Layered plugin manager for DSH (⭐9) 🛡️QC:61 🟡 · `Plugin`
- [ccch1mneyyy/dsh-TUI](https://github.com/ccch1mneyyy/dsh-TUI) - Claude Code-style TUI companion plugin featured by DSH official: whale bar, live status, streaming thoughts, double-Esc rollback; one-click npm install (⭐6267) 🛡️QC:33 🟠 · `Plugin`
- [ccch1mneyyy/working-activity](https://github.com/ccch1mneyyy/working-activity) - Lively working-line (statusline) extension for pi CLI and DSH (⭐653) 🛡️QC:28 🔴 · `Plugin`
- [Chaiyahang/dsh-scratchpad](https://github.com/Chaiyahang/dsh-scratchpad) - Host-local notes with tags, attachments and Markdown tasks, send-to-chat and Agent read/write tools; includes soft-delete recovery, history and snapshots. Requires DSH 0.2.1-rc.2 onward (⭐3) · `Plugin`
- [dsh-plugin-collection/dsh-group-status](https://github.com/dsh-plugin-collection/dsh-group-status) - Show counts and hover details for pending approval, running and completed sessions in collapsed groups by replacing the workspace sidebar component in the Web profile (⭐1) · `Plugin`
- [dsh-tui/dsh-tui](https://github.com/dsh-tui/dsh-tui) - Claude Code-style terminal UI for DeepSeek Harness agents, installed as an out-of-tree dsh plugin bundle (built on pi-tui) (⭐31) · `Plugin`
- [FantasyStarry/dsh-todo-time-log](https://github.com/FantasyStarry/dsh-todo-time-log) - Track when tasks are created and completed with table, kanban, Gantt and calendar views, plus an agent tool for managing tasks (⭐2) · `Plugin`
- [Fishquito7/dsh-skill-mcp-panel](https://github.com/Fishquito7/dsh-skill-mcp-panel) - DSH Web UI plugin: manage skills and MCP servers from the web interface (⭐117) · `Mixed`
- [fotlim/dsh-plugin-offline-reasoning-translator](https://github.com/fotlim/dsh-plugin-offline-reasoning-translator) - Translate English reasoning into Chinese in the DSH Web UI. Requires a one-time local ONNX model download and supports a glossary (⭐0) · `Plugin`
- [francis-xavier-code/dsh-balance-plugin](https://github.com/francis-xavier-code/dsh-balance-plugin) - Balance monitoring and usage statistics (⭐56) 🛡️QC:61 🟡 · `Plugin`
- [GraySilver/dsh-evolve-modes](https://github.com/GraySilver/dsh-evolve-modes) - Composable, reviewable, continuously improving agent workflows: composable task controls with isolated, human-reviewed self-evolution (⭐189) · `Plugin`
- [hsiangnianian/dsh-auto-continue](https://github.com/hsiangnianian/dsh-auto-continue) - Auto-sends "continue" to resume interrupted requests (⭐69) 🛡️QC:72 🟢 · `Plugin`
- [huaguoxingkong/dsh-prompt-rewriter](https://github.com/huaguoxingkong/dsh-prompt-rewriter) - Rewrite composer drafts with configured models, optional conversation context and undo; edit the result before sending (⭐210) · `Plugin`
- [huiliyi37/dsh-tianshu-tui](https://github.com/huiliyi37/dsh-tianshu-tui) - Official interactive terminal UI plugin for DeepSeek Harness: custom minimal ANSI renderer, streaming Markdown and live status (⭐251) · `Plugin`
- [jame100101/dsh-terminal-ui](https://github.com/jame100101/dsh-terminal-ui) - Local-first terminal UI for DeepSeek Harness, built with TypeScript and React 19 (⭐25) · `Plugin`
- [Jiyr0119/dsh-workspace-explorer](https://github.com/Jiyr0119/dsh-workspace-explorer) - Workspace file explorer: a right-side directory tree panel where files can be clicked or dragged into the composer as references, with a native DSH look (⭐28) · `Plugin`
- [jryang1997/dsh-ascii-whales](https://github.com/jryang1997/dsh-ascii-whales) - Ocean-view conversation background with custom text and ASCII whales, glass effects and interactive animation (⭐1) · `Plugin`
- [jryang1997/dsh-hold-to-dictate](https://github.com/jryang1997/dsh-hold-to-dictate) - Hold-to-talk dictation in the composer that reuses the official voice-input speech service and writes the transcript into the draft without sending (⭐2) · `Plugin`
- [Laplace-bit/dsh-smooth-stream](https://github.com/Laplace-bit/dsh-smooth-stream) - Web UI plugin for fluid streaming rendering and silky scrolling (⭐69) · `Plugin`
- [lehhair/dsh-diff-viewer](https://github.com/lehhair/dsh-diff-viewer) - PiUI-style diff viewer for the DSH Web GUI: replaces the stock DiffBlock for write/edit tool calls via ui-tool diff-card chain slots (host patch included) (⭐27) · `Plugin`
- [lhh010/dsh-paste-input](https://github.com/lhh010/dsh-paste-input) - WebUI file input boost: Ctrl+V paste, drag-drop and file picker; files copied into the session workspace on send (⭐9) 🛡️QC:39 🟠 · `Plugin`
- [liangmianya/dsh-synapse](https://github.com/liangmianya/dsh-synapse) - Visual non-linear conversation workspace for DSH: canvas-based session explorer and branching workspace (⭐626) · `Plugin`
- [LX2000WASD/dsh-web-plugin-manager](https://github.com/LX2000WASD/dsh-web-plugin-manager) - One-click plugin management in the DSH Web UI: view, live start/stop, install/uninstall, update detection and dependency/conflict/compatibility health checks; bundle and non-bundle plugins (⭐67) · `Plugin`
- [magian1127/deepseek-harness-zh_pro](https://github.com/magian1127/deepseek-harness-zh_pro) - Comprehensive Chinese enhancement plugin for DSH: UI Chinese completion, thinking display, session archive/delete/multi-select, service monitoring and localized model requests (⭐26) · `Plugin`
- [MichengAI/dsh-codex-ui](https://github.com/MichengAI/dsh-codex-ui) - Codex-style sidebar, workspace session tree, global search and turn navigation for DSH Web (⭐58) · `Plugin`
- [Moh114514/dsh-image-context-menu](https://github.com/Moh114514/dsh-image-context-menu) - Add context menu actions to open, copy, insert or download original Codex-generated images. Requires a compatible dsh-codex-subscription and ChatGPT Plus or Pro (⭐0) · `Plugin`
- [Nagi-ovo/dsh-visualize](https://github.com/Nagi-ovo/dsh-visualize) - Render model-generated HTML fragments as sandboxed interactive conversation cards through the visualize tool, with charts, simulations, page mode and targeted updates (⭐336) · `Plugin`
- [nico-zhuang/dsh-nav-fold](https://github.com/nico-zhuang/dsh-nav-fold) - Collapse and reorder sidebar icons, with optional Workspace, Activity and Favorites views and keyboard session navigation. Upstream verified DSH 0.2.1-rc.5 and 0.2.2-rc.1 (⭐9) · `Plugin`
- [omdsh-dev/DSH-better-sidebar](https://github.com/omdsh-dev/DSH-better-sidebar) - Open sidebar foundation with third-party page registration; built-in file render/edit, terminal, Git and sub-agent pages (⭐4747) 🛡️QC:51 🟡 · `Plugin`
- [Panther-w/dsh-inline-attachments](https://github.com/Panther-w/dsh-inline-attachments) - Insert image and file chips in the composer, reorder message attachments to their chip positions on send, and sync previews and deletions; depends on DSH composer internals (⭐0) · `Plugin`
- [pengyue-polaron/deepseek-harness-genui](https://github.com/pengyue-polaron/deepseek-harness-genui) - Task-specific React apps for DeepSeek Harness: the agent builds a focused interface for the current task and carries user state into the next turn (⭐106) · `Plugin`
- [plolpl789/dsh-raw-html](https://github.com/plolpl789/dsh-raw-html) - VCP (visual-synesthesia protocol) plugin for DeepSeek Harness: renders agent HTML output (⭐59) · `Plugin`
- [plolpl789/dsh-raw-html-v2](https://github.com/plolpl789/dsh-raw-html-v2) - VCP visual-synesthesia plugin v2 (official Slot API): raw-HTML vcp-root cards, streaming render, KaTeX/Mermaid/SVG and built-in fonts (⭐24) · `Plugin`
- [polunzh/dsh-pin](https://github.com/polunzh/dsh-pin) - Pin workspaces and sidebar plugin panels; workspace order is saved by the host and panel preferences by the browser. Depends on internal DSH DOM and attempts to restore position on unpin (⭐0) · `Plugin`
- [rison114514/dsh-endfield-ui](https://github.com/rison114514/dsh-endfield-ui) - Endfield-inspired industrial UI shell for DSH (unofficial fan theme): install with dsh plugin --profile web add (⭐55) · `Plugin`
- [sanqi-normal/dsh-webui-market-plugin](https://github.com/sanqi-normal/dsh-webui-market-plugin) - Plugin market entry for DSH Web UI (⭐102) 🛡️QC:61 🟡 · `Plugin`
- [SpookySandwich/dsh-plugin-smooth-stream](https://github.com/SpookySandwich/dsh-plugin-smooth-stream) - Reveal Web streaming replies in paragraph batches with eight entrance animations, smooth follow and reasoning-line summaries. Browser-local settings; disable to restore native rendering. Version 1.6.8 declares DSH 0.2.3-alpha.3 support, excludes script isolation and makes no additional model calls (⭐11) · `Plugin`
- [stallenlu/dsh-sticky-notes](https://github.com/stallenlu/dsh-sticky-notes) - Browser-local sticky notes in a draggable floating panel and a sidebar page, with Markdown preview and image pasting (⭐1) · `Plugin`
- [superltmajor-pixel/dsh-minimal-ui](https://github.com/superltmajor-pixel/dsh-minimal-ui) - Tighten the DSH Web sidebar and chat layout, hide idle controls, and show generation speed, cache hit rate and context usage in the composer toolbar (⭐2) · `Plugin`
- [Tasihi89/dsh-talk-map](https://github.com/Tasihi89/dsh-talk-map) - Visual conversation map: sessions as cards on a whiteboard — drag to arrange, double-click to chat, draw an edge to fork with injected context (⭐80) · `Plugin`
- [TLEWA/dsh-sidebar-organizer](https://github.com/TLEWA/dsh-sidebar-organizer) - Drag to reorder or tuck away controls across seven UI areas, with layout import/export and sync between desktop and Web (DSH ≥ 0.2.1-rc.3) (⭐1) · `Plugin`
- [william-jin-cmu/dsh-stickers](https://github.com/william-jin-cmu/dsh-stickers) - Bidirectional sticker reactions between user and agent (⭐23) 🛡️QC:66 🟡 · `Plugin`
- [xuanyuanzhifeng/dsh-plugin-agent-workflow](https://github.com/xuanyuanzhifeng/dsh-plugin-agent-workflow) - Workflow tab for the DSH Web UI: per-turn execution chains of model requests, responses and tool calls, with token & cache stats (⭐133) · `Plugin`
- [YaoZhang0224/dsh-slash-menu](https://github.com/YaoZhang0224/dsh-slash-menu) - Composer slash-command menu and current-session skills; install v1.0.3 via the Release package, upstream-tested on DSH 0.2.2-rc.5; draft insertion only, with complete control commands replacing the existing draft (⭐0) · `Plugin`
- [YEYEYEYESHIFU/dsh-result-only-view](https://github.com/YEYEYEYESHIFU/dsh-result-only-view) - Collapse reasoning and tool activity to emphasize final replies, with expandable traces and live summaries (⭐2) · `Plugin`
- [YEYEYEYESHIFU/dsh-session-hotkeys](https://github.com/YEYEYEYESHIFU/dsh-session-hotkeys) - Configurable shortcuts for switching, pinning and managing sessions, with Windows and macOS presets (tested upstream on DSH 0.1.5-rc.2 and 0.2.0-rc.2) (⭐3) · `Plugin`
- [yyyyukari/dsh-plugin-workshop](https://github.com/yyyyukari/dsh-plugin-workshop) - Steam Workshop-style plugin browser for the DSH Web UI: zero-server GitHub-powered search, trending windows, bilingual translation and tiered one-click install/update/uninstall (⭐25) · `Plugin`
- [zebbkira/dsh-browser-context](https://github.com/zebbkira/dsh-browser-context) - Browse sources in the DSH Desktop sidebar and add article text, WeCom selections, accessible Bilibili subtitles, or screenshots to the conversation draft with source details for review before sending (⭐0) · `Plugin`
- [zebbkira/dsh-skills-mcp-manager](https://github.com/zebbkira/dsh-skills-mcp-manager) - "Skills & MCP" card for the DSH Web GUI: manage skills and MCP servers from the browser inside the Web UI plugins settings group (⭐23) · `Plugin`
- [zmq6931/dsh-chat-font-zoom-ad](https://github.com/zmq6931/dsh-chat-font-zoom-ad) - Adds A−/A+ controls to the DSH Web composer for 10–45 px chat and draft text sizing; extended sizes are stored in the local browser; install via npm (⭐0) · `Plugin`

<a id="themes-appearance"></a>

## 🎨 Themes & appearance

- [10086ggqq/dsh_theme_terraria](https://github.com/10086ggqq/dsh_theme_terraria) - Terraria pixel-world theme for DeepSeek Harness: the AI coding console becomes a pixel world with a guide companion, real dialogue, tool approval and difficulty switching; single file, zero deps (⭐27) · `Theme`
- [147228/dsh-xiaoyao-skins](https://github.com/147228/dsh-xiaoyao-skins) - Xiaoyao × DSH Web skin collection, installer and community creation toolchain (⭐24) 🛡️QC:33 🟠 · `Theme`
- [chouxiaohuai/dsh-uiskin-theme](https://github.com/chouxiaohuai/dsh-uiskin-theme) - Blue Glass ocean-fantasy theme: ocean backdrop, glass bubbles, ocean sidebar, whale settings button and iridescent model text, shipped as a one-click static profile bundle (⭐23) · `Theme`
- [d-dev0101/open-sea-skin](https://github.com/d-dev0101/open-sea-skin) - WebGPU ocean skin for DeepSeek Harness: Harness-only Chrome/Edge extension, static installer and native integration (⭐385) 🛡️QC:58 🟡 · `Mixed`
- [DaSea/dsh-card-theme](https://github.com/DaSea/dsh-card-theme) - Nord, Solarized and One Dark palettes for DSH Web, with light and dark customization, an optional card layout, wallpaper and conversation width controls (⭐0) · `Theme`
- [elysia395/dsh-wallpaper-engine](https://github.com/elysia395/dsh-wallpaper-engine) - Turn local Wallpaper Engine wallpapers into DSH web-UI backgrounds: live video, iframe-loaded web wallpapers, Scene static frames (⭐4016) · `Theme`
- [Eric782155/dsh-lilac-skin](https://github.com/Eric782155/dsh-lilac-skin) - Layer light and dark lilac colors over the Web theme, including sidebar, composer and turn-rail marks; disabling removes the overrides. Requires DSH 0.2.2-rc.5 onward; install from GitHub (⭐0) · `Theme`
- [Ewnscat-ya/dsh-client-ui-skin-denia](https://github.com/Ewnscat-ya/dsh-client-ui-skin-denia) - Wuthering Waves Denia-themed DSH Web GUI skin: dual light/dark forms, side character art, glass cards and floating bubble particles (⭐32) · `Theme`
- [FeatherHunter/dsh-opencode-palette](https://github.com/FeatherHunter/dsh-opencode-palette) - 38 eye-friendly opencode themes built for long coding sessions, one click to apply in DSH (⭐23) · `Theme`
- [ggbond2424648901/deep-whale-day-night-theme](https://github.com/ggbond2424648901/deep-whale-day-night-theme) - Complete Deep Whale day/night theme UI pack with whale visuals (⭐107) 🛡️QC:66 🟡 · `Theme`
- [HeiGeAi/deepseek-harness-skin](https://github.com/HeiGeAi/deepseek-harness-skin) - DeepSeek Harness skin system: 21 built-in skins plus a custom skin generated from a single image; data-driven, contrast-preserving, readability validated at build time (⭐51) · `Theme`
- [Izunamori/dsh-oled-theme](https://github.com/Izunamori/dsh-oled-theme) - Use pure-black chat and sidebar surfaces in dark mode while leaving light mode unchanged. Enabling saves the dark preference; Light/System remain selectable. Install from a local link; gated to DSH 0.2.2-rc.1 (⭐0) · `Theme`
- [joesl3epy-cloud/dsh-hide-time](https://github.com/joesl3epy-cloud/dsh-hide-time) - Hide relative timestamps in the macOS DSH Desktop session sidebar without hiding titles; install as a local dependency (⭐0) · `Plugin`
- [kingao294/dsh-skin](https://github.com/kingao294/dsh-skin) - Skin switcher + custom wallpaper (⭐19) 🛡️QC:64 🟡 · `Theme`
- [LAN-TINA-WS/dsh-gui-customization](https://github.com/LAN-TINA-WS/dsh-gui-customization) - GUI workshop: theme colors, custom/video backgrounds, adjustable ambient light; bilingual (⭐17) 🛡️QC:33 🟠 · `Theme`
- [LaplaceYoung/dsh-qq2006](https://github.com/LaplaceYoung/dsh-qq2006) - Retro QQ2006 skin: registers qq2006 theme, mirrors body[data-ds-skin], full assets and global skin table (⭐27) 🛡️QC:67 🟡 · `Theme`
- [nevertoday/dsh-theme-plugin](https://github.com/nevertoday/dsh-theme-plugin) - Chinese traditional colors as a DeepSeek Harness theme pack (⭐21) 🛡️QC:72 🟢 · `Theme`
- [niiang/dsh-kimino-theme](https://github.com/niiang/dsh-kimino-theme) - Kimi no Na wa (Your Name) themed skin for the DSH Web GUI (⭐31) · `Theme`
- [NoNameLeGo/dsh-catppuccin-theme](https://github.com/NoNameLeGo/dsh-catppuccin-theme) - Catppuccin theme plugin for the DSH Web GUI: Latte / Frappé / Macchiato / Mocha one-click switching with toggleable glassmorphism (⭐32) · `Theme`
- [oil-oil/dsh-theme](https://github.com/oil-oil/dsh-theme) - Live theme editor with curated palettes and typography controls (⭐40) 🛡️QC:66 🟡 · `Theme`
- [RevolutionLA/dsh-dream-skin](https://github.com/RevolutionLA/dsh-dream-skin) - Skin/wallpaper/theme-pack plugin: 8 Mirage themes, per-user accent colors, theme pack import/export and favorites (⭐296) 🛡️QC:67 🟡 · `Theme`
- [Small-tailqwq/dsh-deep-whale](https://github.com/Small-tailqwq/dsh-deep-whale) - Whale Girl skin series for DeepSeek Harness (⭐1944) 🛡️QC:25 🔴 · `Theme`
- [suzike/freestyle-dsh-theme](https://github.com/suzike/freestyle-dsh-theme) - OKLCH theme proposal + theme designer, persisted across restarts (⭐12) 🛡️QC:59 🟡 · `Theme`
- [TheStreamCode/deepseek-harness-theme-abyssal-whale](https://github.com/TheStreamCode/deepseek-harness-theme-abyssal-whale) - Static pixel-art whale theme with OLED black and warm paper palettes that follow DSH Appearance; current npm package targets DSH 0.3.0-rc.4 (⭐4) · `Theme`
- [Tommy00748/dsh-theme-cyberpunk2077](https://github.com/Tommy00748/dsh-theme-cyberpunk2077) - Cyberpunk 2077 / Night City theme for the DSH Web UI: CRT scanlines, Kiroshi lock-on, typewriter effects (⭐28) 🛡️QC:61 🟡 · `Theme`
- [webkubor/dsh-bloom-theme](https://github.com/webkubor/dsh-bloom-theme) - Muted-color theme with OKLCH palettes, color variants and light/dark mode switching (⭐31) · `Theme`
- [WYH66666666/DSH-Transparent-UI-Plugin](https://github.com/WYH66666666/DSH-Transparent-UI-Plugin) - Glassmorphism theme with freely adjustable blur, frost and background — no DSH source changes (⭐387) 🛡️QC:53 🟡 · `Theme`
- [yannicksong0106/dsh-550c-boot](https://github.com/yannicksong0106/dsh-550c-boot) - 550C-themed boot animation and skippable interactive intro, with local audio, identity-card customization and a settings page (⭐201) · `Theme`
- [ymh0000123/dsh-theme-endfield](https://github.com/ymh0000123/dsh-theme-endfield) - Endfield-official-site-style DSH Web theme: cream paper background, ink-black text, signal-yellow accents, sharp-corner industrial editorial look (⭐72) · `Theme`
- [yoli-mi/dsh-client-ui-custom](https://github.com/yoli-mi/dsh-client-ui-custom) - Configurable DSH web-surface plugin: wallpaper & frosted-glass themes, accent colors, custom keyboard shortcuts, app-usage panel and history strip, zero shell edits (⭐27) · `Theme`
- [YRN-playmaker/dsh-wallpaper_share](https://github.com/YRN-playmaker/dsh-wallpaper_share) - Wallpaper Engine sync plugin mounted on DSH: one-click sync of dynamic-scene wallpapers and app auto-start setup (⭐30) · `Theme`
- [yunxiiQwQ/dsh-maid-whale-webUI](https://github.com/yunxiiQwQ/dsh-maid-whale-webUI) - Whale maid theme for the DSH Web UI (⭐25) 🛡️QC:25 🔴 · `Theme`

<a id="models-quota"></a>

## 💰 Models & quota

- [AleksRoyal/dsh-gigachat](https://github.com/AleksRoyal/dsh-gigachat) - DSH model adapter for Cloud.ru Foundation Models and Sber GigaChat API with streaming, tool calls and model discovery; sends requests to the configured external provider, requires its API/authorization key, provider pricing applies, GigaChat may require an additional trusted CA (⭐0) · `Plugin`
- [amlyczz/dsh-agy-link](https://github.com/amlyczz/dsh-agy-link) - Bridges Google Antigravity (agy CLI) models into DSH: multi-account pool, streaming chat/thinking/tool activity/usage, in-GUI Google OAuth login (⭐42) · `Plugin`
- [Axiaohungry/dsh-llm-workbuddy](https://github.com/Axiaohungry/dsh-llm-workbuddy) - Use the WorkBuddy API as an LLM provider inside DeepSeek Harness (for when your company only provides WorkBuddy credits) (⭐28) · `Plugin`
- [BeforeWave/dsh-with-chatgpt](https://github.com/BeforeWave/dsh-with-chatgpt) - Bring ChatGPT's reasoning to your local codebase: work directly, or delegate larger tasks to DSH (⭐47) · `Plugin`
- [BullModel/dsh-plugin-bullmodel](https://github.com/BullModel/dsh-plugin-bullmodel) - Third-party BullModel gateway provider (model requests route via BullModel and require a funded BullModel API key with existing balance) plus no-key public pricing comparison and setup tools, installed from GitHub (⭐0) · `Plugin`
- [ClapEcho233/dsh-cli-provider](https://github.com/ClapEcho233/dsh-cli-provider) - Plugs your locally logged-in Codex CLI and Claude Code into DSH: reuses subscription sessions with no API key, plus model discovery, reasoning-effort control and tool-call adaptation (⭐42) · `Plugin`
- [ethan741205/dsh-strata-sync](https://github.com/ethan741205/dsh-strata-sync) - Preview and sync context size, output limits, and compaction budgets for the loaded Strata Server model in DSH Desktop, with a settings backup before applying changes. Requires a configured Strata Server (⭐2) · `Plugin`
- [feibi-mochi/deepseek-harness-wallet](https://github.com/feibi-mochi/deepseek-harness-wallet) - Balance monitoring, per-session spend and token tracking (⭐65) 🛡️QC:58 🟡 · `Plugin`
- [FishBottle7/opencode2dsh](https://github.com/FishBottle7/opencode2dsh) - Free OpenCode Zen models inside DeepSeek Harness: free LLM API, no API key required (⭐380) · `Plugin`
- [franksong2702/dsh-codex-connect](https://github.com/franksong2702/dsh-codex-connect) - ChatGPT OAuth and Codex models for DSH (⭐89) 🛡️QC:68 🟡 · `Plugin`
- [Han-1413141/dsh-cost-meter](https://github.com/Han-1413141/dsh-cost-meter) - Session cost meter: session/daily cost, budget and history (⭐257) · `Plugin`
- [kenz1117/dsh-ui-usage-billing](https://github.com/kenz1117/dsh-ui-usage-billing) - Usage billing dashboard plugin for DSH: sidebar cost metrics, real usage aggregated from session logs, multi-provider pricing catalog (⭐35) · `Plugin`
- [lninghaha/dsh-coding-subscription-oauth](https://github.com/lninghaha/dsh-coding-subscription-oauth) - OAuth bridge that brings coding subscriptions (SuperGrok / Grok Build, ChatGPT Plus and more) into DSH (⭐23) · `Plugin`
- [Mars-Sea/dsh-commandcode-provider](https://github.com/Mars-Sea/dsh-commandcode-provider) - Unofficial DeepSeek Harness LLM provider plugin for Command Code: live model catalog, reasoning-effort support and a Models-page card; ported from pi-commandcode-provider (⭐445) · `Plugin`
- [MeteorNOX/DeepSeek-Balance-Whale-Widget](https://github.com/MeteorNOX/DeepSeek-Balance-Whale-Widget) - A whale-girl widget in the DSH corner that watches your DeepSeek balance: draggable, snap-able, animated counter (⭐1811) · `Plugin`
- [MosCloud/dsh-provider-show](https://github.com/MosCloud/dsh-provider-show) - Show the provider name beside the composer model information, deferring to providers already presented by another plugin (⭐0) · `Plugin`
- [pwkazn/dsh-model-reasoning-effort](https://github.com/pwkazn/dsh-model-reasoning-effort) - Declare reasoning levels and wire values per custom pi-ai model or in provider-wide batches, saving to user settings. Adds an editor for older hosts and batch configuration; does not probe gateway support. Install from GitHub (⭐0) · `Plugin`
- [V1ki/dsh-plugin-subscriptions](https://github.com/V1ki/dsh-plugin-subscriptions) - Use ChatGPT (Codex), Claude and Grok (X Premium) subscriptions as DSH LLM providers — OAuth in the web UI, no API keys (⭐534) · `Plugin`
- [WSL043/dsh-codex-subscription](https://github.com/WSL043/dsh-codex-subscription) - Brings ChatGPT / Codex subscription straight into DSH: OAuth login, models, search, quota and image generation — no API key or Codex CLI needed (⭐44) · `Plugin`
- [yjh051108/dsh-routing-suite](https://github.com/yjh051108/dsh-routing-suite) - Injector + router-standard kit: install the runtime injector first, then the task-aware reasoning-mode router preset (measured priority routing) (⭐6785) · `Mixed`
- [yxxbc/dsh-balance-plugin](https://github.com/yxxbc/dsh-balance-plugin) - DeepSeek balance monitor & usage stats (DSH Cordis plugin): balance watch, official top-up entry, usage analytics, third-party plugin management (⭐57) · `Plugin`

<a id="testing-qa"></a>

## 🧪 Testing & QA

- [herdeny/dsh-qc](https://github.com/herdeny/dsh-qc) - DSH plugin quality checker CLI with static analysis and dynamic validation (⭐2) · `Tool`
- [liangdabiao/dsh-plugin-developer-skill](https://github.com/liangdabiao/dsh-plugin-developer-skill) - Plugin-development Skill that walks an agent from zero to building, installing and testing DSH plugins, with a web-verified weather plugin as a full reference example (⭐23) · `Mixed`
- [lijiaqi-AI-Product-Manager/dsh-agent-compare](https://github.com/lijiaqi-AI-Product-Manager/dsh-agent-compare) - Compare 2–6 answers, files, or runnable pages side by side in the main DSH Desktop or Web conversation. Choose blind or compare openly, then review project changes before applying them. Uses configured models, which may incur fees. [Gallery and demo (includes sample records)](https://github.com/lijiaqi-AI-Product-Manager/dsh-agent-compare/blob/v4.0.0/docs/storefront-gallery.md) (⭐581) · `Plugin`
- [lijiaqi-AI-Product-Manager/dsh-bug-gps](https://github.com/lijiaqi-AI-Product-Manager/dsh-bug-gps) - Records browser bugs, freezes expected results, and verifies fixes against the original code. DSH 0.2.1-rc.5 headless/web on Windows (⭐1) · `Plugin`
- [oil-oil/build-deepseek-harness-plugin](https://github.com/oil-oil/build-deepseek-harness-plugin) - Agent skill for building installed DeepSeek Harness plugins (slots, Typert remotes, credentials) (⭐39) · `Skill`
- [omdsh-dev/dsh-plugin-skills](https://github.com/omdsh-dev/dsh-plugin-skills) - Agent skills for building and testing DSH plugins (⭐12) 🛡️QC:17 🔴 · `Skill`
- [oxbshw/watch-skill](https://github.com/oxbshw/watch-skill) - Turn video, audio and screen activity into searchable timestamped evidence through MCP, CLI, REST and Web interfaces (⭐336) · `Mixed`
- [PerryLink/dsh-doublecheck](https://github.com/PerryLink/dsh-doublecheck) - Double-check before you ship: grill the requirements, test the implementation, prove the delivery — an engineering-discipline bundle for DSH (⭐26) · `Skill`
- [SPYfighting/dsh-science-review](https://github.com/SPYfighting/dsh-science-review) - Checks replies against quotations and tool records in DSH Web 0.2.2-rc.5 and 0.2.3-alpha.2 and suggests corrections. Reviews use additional model calls billed under the configured provider’s plan (⭐0) · `Plugin`
- [suimi8/dsh-test-runner](https://github.com/suimi8/dsh-test-runner) - Structured test runner providing the `test_run` tool (⭐2) 🛡️QC:53 🟡 · `Plugin`
- [sunxin-ai/dsh-design-qa](https://github.com/sunxin-ai/dsh-design-qa) - Design-fidelity QA for DeepSeek Harness: lends any text-only model an eye, then judges whether the implementation matches the mock; ships a benchmark (⭐36) · `Plugin`
- [vostride/agent-qa](https://github.com/vostride/agent-qa) - Open-source self-improving QA agent: natural-language tests for web & mobile with automatic regression catching; DSH support (⭐952) 🛡️QC:16 🔴 · `Tool`
- [whyihaveyou/dsh-suite](https://github.com/whyihaveyou/dsh-suite) - The living DSH plugin directory, refreshed hourly (⭐49) 🛡️QC:23 🔴 · `Directory`
- [win4r/deepseek-harness-plugin-creator](https://github.com/win4r/deepseek-harness-plugin-creator) - Reusable Codex skill for building and validating DeepSeek Harness and Cordis plugins (⭐35) · `Skill`
- [zimodzh/dsh-plugin-dev-skills](https://github.com/zimodzh/dsh-plugin-dev-skills) - Agent Skill for developing DSH plugins: plugin/service/event/tool/LLM-adapter/packaging standards; works with Claude Code, Codex, DSH and more (⭐40) · `Skill`

<a id="examples-templates"></a>

## 📦 Examples & templates

- [adpanru/cordis-mini](https://github.com/adpanru/cordis-mini) - Educational Python plugin framework with Context services, dependency ordering, events, middleware and a mock model (⭐30) · `Framework`
- [bugmaker2/dsh-plugin-template](https://github.com/bugmaker2/dsh-plugin-template) - Template for DeepSeek Harness plugin development (⭐108) 🛡️QC:66 🟡 · `Template`
- [omdsh-dev/plugin-template](https://github.com/omdsh-dev/plugin-template) - Template built from the Turtle UI official repo (⭐12) 🛡️QC:64 🟡 · `Template`
- [onezero-y/dsh-plugin-kit](https://github.com/onezero-y/dsh-plugin-kit) - Agent skills and a working template for plugin development (⭐3) 🛡️QC:25 🔴 · `Template`
- [sunshine-lang/dsh-plugin-template](https://github.com/sunshine-lang/dsh-plugin-template) - Ready-to-publish skeleton: bundle format and tool registration (⭐6) 🛡️QC:58 🟡 · `Template`

<a id="sessions-messages"></a>

## 💬 Sessions & messages

- [379385796-sys/dsh-ai-exporter](https://github.com/379385796-sys/dsh-ai-exporter) - Export selected turns from current or past sessions as TXT, Markdown or searchable PDF on Windows DSH Desktop. PDF requires local Edge or Chrome (⭐0) · `Plugin`
- [anionex/dsh-turn-rewind](https://github.com/anionex/dsh-turn-rewind) - Rewind conversation and code state, replay historical turns (⭐113) 🛡️QC:74 🟢 · `Plugin`
- [BearingSteel/dsh-inline-download](https://github.com/BearingSteel/dsh-inline-download) - Add download buttons to deliverable and sent attachment cards in DSH Web conversations and save the original files through the browser (⭐0) · `Plugin`
- [BillCx330/dsh-plugin-notify-sounds](https://github.com/BillCx330/dsh-plugin-notify-sounds) - Chimes for pending decisions and completed tasks, with system notifications, repeat reminders, quiet hours and volume controls (⭐33) · `Plugin`
- [Chinesezjc/dsh-interconnect](https://github.com/Chinesezjc/dsh-interconnect) - Cross-instance message/event handoff plugins for DSH: interconnect service and tools linking multiple DSH instances (⭐35) · `Plugin`
- [Edison-A-N/dsh-session-journal](https://github.com/Edison-A-N/dsh-session-journal) - Sidebar work journal grouping turns by task, with phases, open items and turn navigation. Optional summaries use the session model and may incur fees (DSH 0.2.2-alpha.2+) (⭐0) · `Plugin`
- [hellodigua/dsh-emoji](https://github.com/hellodigua/dsh-emoji) - Custom emoji for AI replies: Bilibili, Xiaohongshu, Tieba and more (⭐42) 🛡️QC:77 🟢 · `Plugin`
- [Herdeny/dsh-quickfind](https://github.com/Herdeny/dsh-quickfind) - Local chat history search: in-chat Find, global title and message search, full-pinyin and initials, typo tolerance, and offline BGE semantic search. Supports macOS/Windows desktop and local DSH Web on Linux; no extra API key (⭐1) · `Plugin`
- [HongMing-Huang/dsh-file-upload](https://github.com/HongMing-Huang/dsh-file-upload) - File-message plugin: Claude-style drag-and-drop / paperclip upload, content sniffing, MarkItDown document-to-Markdown conversion with a JS fallback, text inlining and a read_document tool (⭐24) · `Plugin`
- [hoshF/dsh-md-export](https://github.com/hoshF/dsh-md-export) - Export local conversations to Markdown through a session-header button or the source checkout CLI, omitting reasoning and tools by default. Save-dialog and download fallback; requires Node 22.15+, supports DSH 0.2.0-rc.2 through 0.2.2-rc.5, and installs from Git (⭐0) · `Plugin`
- [leliu/dsh-sidechat-plus](https://github.com/leliu/dsh-sidechat-plus) - Quote side chats, trace branches to their source, and track cross-session deliveries and replies. Author-tested on macOS Desktop 0.3.0-rc.1; configured model charges may apply (⭐0) · `Plugin`
- [lsz-asd/dsh-plugin-session-delete](https://github.com/lsz-asd/dsh-plugin-session-delete) - Delete DeepSeek Harness sessions from the UI: header danger button + sidebar session-row menu, risk-consent dialog, stops running agents first, in-place list refresh (⭐31) · `Plugin`
- [MichengAI/dsh-btw](https://github.com/MichengAI/dsh-btw) - Ask a side question from the current session via /btw or text selection in DSH Web and compatible desktop hosts. Answers stay in a separate bubble by default; an optional tool allowlist is configurable. Uses the session model (provider charges may apply); npm, v1.4.5 (⭐74) · `Plugin`
- [Nwflower/dsh-chat-import](https://github.com/Nwflower/dsh-chat-import) - Import chat histories from 14+ external agents (Claude Code, Codex, ChatGPT, Cursor, Gemini, DSH and more) as resumable sessions (⭐268) · `Plugin`
- [radres/dsh-plugin-call-me](https://github.com/radres/dsh-plugin-call-me) - Call or message your paired phone and return transcribed replies to the session; requires the paid /call-me mobile app and hosted service. Git install (v0.1.4 reviewed) (⭐8) · `Plugin`
- [taxueseek/dsh-files](https://github.com/taxueseek/dsh-files) - Dual-face file plugin: session-isolated uploads with colorful composer cards + read_document tool (text/PDF/DOCX/XLSX with content sniffing and LRU cache); native image passthrough for vision models (⭐33) · `Plugin`
- [Testiphi/dsh-stage-prose](https://github.com/Testiphi/dsh-stage-prose) - Prompt the model for progress during long silent runs and fold updates on completion; npm install, author-tested on Web 0.3.0-rc.2, uses the current model (⭐0) · `Plugin`
- [THEWOLFWALKER/dsh-notifier](https://github.com/THEWOLFWALKER/dsh-notifier) - Unified notification push for DeepSeek Harness: one minimal notify() API with 8 channel adapters (Telegram/DingTalk/Feishu/WeChat/Bark/webhook...), auto and manual triggers (⭐88) · `Plugin`
- [Totoro-qaq/dsh-plugin-bridge](https://github.com/Totoro-qaq/dsh-plugin-bridge) - Previewable cross-preset session migration: fixed-schema handoffs preserve state, source-model intent and unresolved images (⭐163) · `Plugin`
- [Walvez/dsh-codex-sync](https://github.com/Walvez/dsh-codex-sync) - Two-way bridge between OpenAI Codex and DSH: bidirectional chat sync, live Skills mount and auto MCP mirroring (⭐25) · `Mixed`

<a id="just-for-fun"></a>

## 🎮 Just for fun

- [Amakurai/dsh-liketavern](https://github.com/Amakurai/dsh-liketavern) - Turns dsh web into a SillyTavern-style roleplay frontend: character cards, prompt presets, lorebooks, personas and BM25 long-term memory with floor rollback, all on native host slots and the dsh agent runtime (⭐229) · `Plugin`
- [cocofhu/anime-find](https://github.com/cocofhu/anime-find) - Anime search inside DSH: multi-source lookup with Bangumi ratings and details, magnet-link copy (⭐155) · `Plugin`
- [dhicoc/dsh-chinese-traditional-wisdom-skill](https://github.com/dhicoc/dsh-chinese-traditional-wisdom-skill) - Xuan Shu Chinese-traditional-wisdom skill pack: Bazi/Ziwei/Liuyao/Meihua/Qimen/Fengshui with a local deterministic engine + visual dashboard (⭐30) · `Skill`
- [flizzywine/dsh-tavern](https://github.com/flizzywine/dsh-tavern) - SillyTavern-style text-game agent on DeepSeek Harness: choice generation, conversational character-card editing, script mode and asset extraction (⭐277) · `Plugin`
- [hewzhew/dsh-agent-rp](https://github.com/hewzhew/dsh-agent-rp) - SillyTavern migration and next-generation Agent roleplay for DSH (⭐211) · `Plugin`
- [lhh010/dsh-minigames](https://github.com/lhh010/dsh-minigames) - 18 offline minigames in the Web UI side panel (⭐27) 🛡️QC:63 🟡 · `Plugin`
- [Minglink/dsh-infinite-gen-2](https://github.com/Minglink/dsh-infinite-gen-2) - "Infinite Gen 2" armor-breaking plugin for DeepSeek: stabilized jailbreak prompting (⭐1062) · `Plugin`
- [Minglink/dsh-infinite-gen-3](https://github.com/Minglink/dsh-infinite-gen-3) - "Infinite Gen 3" armor-breaking plugin for DeepSeek: stabilized jailbreak prompting (⭐1062) · `Plugin`
- [PC2005-cloud/dsh-pet](https://github.com/PC2005-cloud/dsh-pet) - Animated desktop pets with multiple characters, custom pet packs and DSH session-state integration; supports browser overlays and standalone desktop windows (⭐4969) · `Plugin`
- [stallenlu/dsh-game-center](https://github.com/stallenlu/dsh-game-center) - Open a game library from the DSH Web sidebar and play Tetris or Cops & Robbers in the same panel (⭐1) · `Plugin`
- [yanxuanm/dsh-mini-music-bar](https://github.com/yanxuanm/dsh-mini-music-bar) - Music controls for Apple Music or Spotify in DSH Web on macOS, with floating synced lyrics (LRCLIB lookup and macOS Automation permission) (⭐0) · `Plugin`
- [yejiming/MuseAI](https://github.com/yejiming/MuseAI) - Create AI characters and step into story worlds — chat, adventure, transmigrate; supports DeepSeek Harness plugins (⭐590) 🛡️QC:38 🟠 · `Plugin`
- [yyh-001/dsh-meme](https://github.com/yyh-001/dsh-meme) - Meme plugin with a composer picker, emotion and keyword search, AI-assisted image cataloging and multiple packs; native image delivery through dsh-im (⭐455) · `Plugin`

<a id="mcp-integrations"></a>

## 🧩 MCP & integrations

- [988hj7tczd-oss/dsh-computer-use](https://github.com/988hj7tczd-oss/dsh-computer-use) - Cross-platform Computer Use plugin for DSH: isolated virtual cursor, AX/UIA observation, screenshot vision and 12 guarded tools for observable desktop automation (⭐26) · `Plugin`
- [A3Boy/dsh-web-tools](https://github.com/A3Boy/dsh-web-tools) - Multi-provider Web Search & Fetch for DSH: 8 deeply adapted providers, SearchHints, resilient fallback and native X / Xiaohongshu retrieval (⭐24) · `Plugin`
- [abhishekgahlot2/pi-dsh](https://github.com/abhishekgahlot2/pi-dsh) - Pi coding-agent harness with durable sessions, causal history and reversible components, bridged into DSH (⭐23) · `Framework`
- [agentrq/agentrq](https://github.com/agentrq/agentrq) - Human-in-the-loop realtime conversational task manager: self-hosted, control your agents from mobile, web or desktop (ACP/MCP) (⭐1081) 🛡️QC:17 🔴 · `Mixed`
- [antibrow/dsh-antibrow](https://github.com/antibrow/dsh-antibrow) - Persistent browser identities and profiles with device emulation, passkeys and proxy egress (⭐124) · `Plugin`
- [anysearch-team/anysearch-dsh](https://github.com/anysearch-team/anysearch-dsh) - AnySearch web search provider and advanced search tools for DeepSeek Harness (⭐389) · `Plugin`
- [DDDMUC/dsh-free-search](https://github.com/DDDMUC/dsh-free-search) - Free web search provider for DeepSeek Harness: DuckDuckGo backend, no API key needed (⭐136) · `Plugin`
- [duhu2000/dsh-mcp-connector](https://github.com/duhu2000/dsh-mcp-connector) - DSH MCP Connector: connect servers and search tools across active connections (⭐22) · `Plugin`
- [EdgeTypE/dsh-better-deepseek](https://github.com/EdgeTypE/dsh-better-deepseek) - DSH bridge plugin for the Better DeepSeek Chrome extension: HTTP handshake endpoint and session-filtered SSE event streams over webServer (⭐28) · `Plugin`
- [hxlog/dsh-mcp-tools](https://github.com/hxlog/dsh-mcp-tools) - Minimal MCP manager for DSH: add MCP servers in Settings, Postman-style headers, connectivity tests and per-tool toggles (⭐3) · `Plugin`
- [limuyang2/agent-team](https://github.com/limuyang2/agent-team) - Build multi-agent teams inside DSH: each member with independent models, skills, MCP tools and contexts, plus a shared workspace and a Leader role (⭐30) · `Plugin`
- [literaf/dsh-ai4scholar](https://github.com/literaf/dsh-ai4scholar) - AI4Scholar for DeepSeek Harness: 38 native academic tools including Semantic Scholar and more (⭐24) · `Plugin`
- [liustack/modsearch](https://github.com/liustack/modsearch) - The web search plugin for DeepSeek Harness, and the search bridge for every mode (⭐878) · `Plugin`
- [Lum1104/dsh-browser](https://github.com/Lum1104/dsh-browser) - Chrome sidebar extension that lets DSH operate your browser directly, no vision capabilities required (⭐539) 🛡️QC:28 🔴 · `Integration`
- [miniLV/Plexus](https://github.com/miniLV/Plexus) - Local console that syncs MCP servers, skills and rules across Claude Code, Codex, DSH, Cursor, Gemini CLI, Qwen Code and more (⭐28) · `Tool`
- [Mr-potato-123/dsh-mcp](https://github.com/Mr-potato-123/dsh-mcp) - Expose dsh as an MCP server: makes Claude Code, Codex and friends faster, more powerful and more economical (⭐118) · `MCP`
- [mrpulor-gh/nuphus-mcp](https://github.com/mrpulor-gh/nuphus-mcp) - Desktop automation MCP server — computer use for any AI agent: control screen, windows, mouse/keyboard and Chrome via MCP (⭐281) · `MCP`
- [NanmiCoder/dsh-agent-teams](https://github.com/NanmiCoder/dsh-agent-teams) - AgentTeams plugin for DeepSeek Harness: build and manage multi-agent teams (⭐2576) 🛡️QC:64 🟡 · `Plugin`
- [omdsh-dev/dsh-data-agent](https://github.com/omdsh-dev/dsh-data-agent) - Connect DSH to your database for conversational data analysis and actionable business insights (⭐171) · `Plugin`
- [PerryLink/dsh-mcp-panel](https://github.com/PerryLink/dsh-mcp-panel) - Management console for the official DSH MCP client: /mcp command with health diagnostics and pipeline trial calls (⭐50) · `Plugin`
- [PKUfudawei/dsh-capability-menu](https://github.com/PKUfudawei/dsh-capability-menu) - Unified capability menu: manage the exposure level (context footprint) and execution mode of MCP tools & skills via Exposed / Progressive / Blocked tiers (⭐84) · `Plugin`
- [Tabbit-Browser/dsh-tabbit](https://github.com/Tabbit-Browser/dsh-tabbit) - Tabbit Browser plugins for DeepSeek Harness: browser automation through Tabbit (⭐92) · `Plugin`
- [toolclub/dsh-agent-team-gui](https://github.com/toolclub/dsh-agent-team-gui) - Persistent multi-model workflow teams for DSH: dynamic lead planning, bounded DAGs, per-agent models/tools, Run Center and token insights (⭐162) · `Plugin`
- [Utopia-V/mixagents](https://github.com/Utopia-V/mixagents) - Harness-native agent components for Codex and Pi: a DeepSeek V4 Flash subagent and a DSH Minimal mimic for V4 Pro (⭐177) · `Integration`
- [Vncntvx/dsh-zotero](https://github.com/Vncntvx/dsh-zotero) - Local Zotero integration: search and read PDFs in conversation, export citations and inspect a literature trail through the Zotero desktop local API (⭐53) · `Plugin`
- [weijiafu14/pi2dsh](https://github.com/weijiafu14/pi2dsh) - Bridge the Pi and DeepSeek Harness ecosystems: one Pi Host ABI runs unmodified Pi extensions as native DSH plugins (⭐217) · `Plugin`
- [wowyuarm/dsh-agent-team](https://github.com/wowyuarm/dsh-agent-team) - Gives DeepSeek Harness a persistent agent team with durable member identities (⭐25) · `Plugin`
- [wp-a/nature-academic-search](https://github.com/wp-a/nature-academic-search) - Academic paper search Skill + MCP for Chinese researchers: cross-search CrossRef/PubMed/arXiv/OpenAlex/Europe PMC with dedup, MeSH, citation verification and citation graphs (⭐196) · `Mixed`
- [wxkingstar/SpecFusion](https://github.com/wxkingstar/SpecFusion) - API documentation search for Chinese developer platforms, with skill and MCP integration for DSH and other agents (⭐58) · `Mixed`
- [ZSeven-W/dsh-android](https://github.com/ZSeven-W/dsh-android) - Live Android emulator / USB device inside DSH conversations: build, run and drive the device UI (sibling of dsh-ios) (⭐129) · `Plugin`
- [ZSeven-W/dsh-crew](https://github.com/ZSeven-W/dsh-crew) - Dispatch work to DSH agents from Claude Code / Codex with native subagent progress (⭐134) 🛡️QC:54 🟡 · `Plugin`
- [ZSeven-W/dsh-ios](https://github.com/ZSeven-W/dsh-ios) - Live iOS Simulator and USB-connected iPhone inside DSH conversations: 22 agent tools for booting, building and driving the UI by accessibility identity, OCR text or coordinates (⭐257) · `Plugin`

<a id="memory-context"></a>

## 🧠 Memory & context

- [398894496-arch/DSH-KRouter](https://github.com/398894496-arch/DSH-KRouter) - A second brain for coding agents: seal the day, distill into Obsidian, hit it next morning — works with Cursor/Codex/Claude Code/DeepSeek Harness (⭐37) · `Plugin`
- [adoresever/graph-memory](https://github.com/adoresever/graph-memory) - Extract structured knowledge graphs from conversations for context compression and cross-session recall (⭐587) 🛡️QC:33 🟠 · `Plugin`
- [aik358/dsh-auto-memory](https://github.com/aik358/dsh-auto-memory) - Three-layer auto memory (user/project/daily) with auto-inject and retrieval (⭐49) 🛡️QC:61 🟡 · `Plugin`
- [bowenliang123/dsh-context](https://github.com/bowenliang123/dsh-context) - All-in-one context insight & management: dashboard, browser and commands to see composition, evolution, compression and pruning (⭐3879) 🛡️QC:59 🟡 · `Plugin`
- [csyangwen/dsh-memory-evolve](https://github.com/csyangwen/dsh-memory-evolve) - Cross-session long-term memory + background self-evolution, five-track memory with git versioning (⭐286) 🛡️QC:31 🟠 · `Plugin`
- [diqierjia/StrataGate-AgentMemory](https://github.com/diqierjia/StrataGate-AgentMemory) - Local-first cross-session long-term memory for DSH: automatic capture, Event/Element cards, evidence-gated recall and source tracing (⭐39) · `Plugin`
- [FuRongJun-1999/dsh-memory](https://github.com/FuRongJun-1999/dsh-memory) - White-box AGI architecture exploration: metacognition, continuous learning, world models, self-improvement — zero-LLM white-box pipeline with auditable trust guardrails (⭐136) · `Plugin`
- [mnemon-dev/mnemon](https://github.com/mnemon-dev/mnemon) - LLM-supervised persistent memory: graph recall + cross-session knowledge in a single binary; works with DSH and any agent runtime (⭐530) 🛡️QC:38 🟠 · `Tool`
- [modusensus/dsh-mneme](https://github.com/modusensus/dsh-mneme) - Persistent, self-consolidating memory plugin (⭐85) 🛡️QC:17 🔴 · `Plugin`
- [OakcoderX/solopup-memory](https://github.com/OakcoderX/solopup-memory) - Cross-session DSH project text memory with current agreements, exceptions and source quotes; default automatic capture and idle review use the host model (may consume quota), with bounded auto-applied corrections; can be disabled (⭐3) · `Plugin`
- [omdsh-dev/dsh-mnemon](https://github.com/omdsh-dev/dsh-mnemon) - Cross-agent, local-first persistent memory plugin (⭐341) 🛡️QC:59 🟡 · `Plugin`
- [PerryLink/dsh-memento](https://github.com/PerryLink/dsh-memento) - Bounded, layered, approval-gated, auditable cross-session memory (⭐97) 🛡️QC:70 🟢 · `Plugin`
- [Phant0Meow/dsh-meow-memory](https://github.com/Phant0Meow/dsh-meow-memory) - Cross-session memory plugin: seven-layer SQLite store (soul/user/project/fact/lesson/topic/rules) with BM25 retrieval (⭐337) · `Plugin`
- [Qinling-Melon-Farmers/dsh-memoir](https://github.com/Qinling-Melon-Farmers/dsh-memoir) - Local-first cross-session project memory for DSH: zero bundled runtime deps, bounded Hot Memory, BM25 recall/cache, provenance and a bilingual Web GUI (⭐24) · `Plugin`
- [quqxui/dsh-memgas](https://github.com/quqxui/dsh-memgas) - Long-term memory plugin: four-channel retrieval fusion plus a memory-evolution loop, with construction and retrieval methods from the ICLR 2026 MemGAS paper (⭐23) · `Plugin`
- [seriousz158/dsh-memory](https://github.com/seriousz158/dsh-memory) - Local Git-backed long-term memory: memories stored in a local Git repo, double-confirmation clear in settings, optional idle-session synchronizer and path-safety guards (⭐184) · `Plugin`
- [shiyan688/dsh-attune](https://github.com/shiyan688/dsh-attune) - Use the configured DSH model to generate situational quizzes and turn answers into editable, removable preferences that apply to future model requests after user confirmation (⭐1) · `Plugin`
- [syncable-dev/memtrace-public](https://github.com/syncable-dev/memtrace-public) - Structural codebase memory: bi-temporal knowledge graph, MCP-native, zero LLM calls, millisecond queries (⭐454) 🛡️QC:25 🔴 · `MCP`
- [Tranquillitatis-Lab/dsh-live-compact](https://github.com/Tranquillitatis-Lab/dsh-live-compact) - Compact selected long tool outputs in place at turn end and keep local backups. Replaces the default compaction component in Web and headless profiles (⭐142) · `Plugin`
- [Tyan66666/billion-context-dsh](https://github.com/Tyan66666/billion-context-dsh) - Model-driven context management (Active Context Pruning / ACP) for DSH: the model decides when and what to compress for billion-scale context (⭐75) · `Plugin`
- [WilliamShi666/dsh-context-compression-selector](https://github.com/WilliamShi666/dsh-context-compression-selector) - Multiple selectable strategies to prune tool results and compress context (⭐23) · `Plugin`
- [xyzOvO/dsh-wiki-notes](https://github.com/xyzOvO/dsh-wiki-notes) - Search local Markdown notes and return matching sections with citations. Requires a configured notes folder, with an external Python bridge for the extended evidence tools (⭐1) · `Plugin`
- [zilliztech/memsearch](https://github.com/zilliztech/memsearch) - A persistent, unified memory layer for all your AI agents (Claude Code, Codex, DSH, ...), backed by Markdown and Milvus (⭐2503) · `Tool`
- [ZSeven-W/dsh-noema](https://github.com/ZSeven-W/dsh-noema) - Noema long-term memory: durable, inspectable agent memory with recall tools and a settings page (⭐126) 🛡️QC:64 🟡 · `Plugin`

<a id="security-audit"></a>

## 🔒 Security & audit

- [jkrandom-sudo/dsh-plugin-audit](https://github.com/jkrandom-sudo/dsh-plugin-audit) - Static permission audit for DSH plugins (⭐5) 🛡️QC:51 🟡 · `Plugin`
- [KongFangXun/sofagent](https://github.com/KongFangXun/sofagent) - Agent delivery extensions for git-diff audits, snapshot rollback, rule injection and self-improvement, via DSH plugins and MCP (⭐41) · `Plugin`
- [lire1131/dsh-undo-savepoint](https://github.com/lire1131/dsh-undo-savepoint) - DSH crash-rescue plugin: undo config and plugin-code changes, secret-safe snapshots, one-click SAFE MODE, plus offline CLI/GUI for when DSH won't boot (⭐147) · `Plugin`
- [micromilo/upstream-radar](https://github.com/micromilo/upstream-radar) - DSH plugin security and dependency monitoring (⭐12) 🛡️QC:41 🟠 · `Plugin`
- [nanshan1995/dsh-plugin-market](https://github.com/nanshan1995/dsh-plugin-market) - Plugin market with pre-install static security audit gate (⭐3) 🛡️QC:55 🟡 · `Plugin`
- [PerryLink/dsh-permission-rules](https://github.com/PerryLink/dsh-permission-rules) - Claude Code-style declarative permission rules for DSH: ordered allow/deny/ask rules with tool, argument (glob/regex) and workspace-path matching, session-log audit and HMR reload (⭐113) · `Plugin`
- [souvc/dsh-privacy](https://github.com/souvc/dsh-privacy) - Mask workspace names and paths in the DSH sidebar and plugin names on the plugins page before screenshots or recordings. Display-only, does not mask chat text; update checks contact GitHub (installed from Git; v0.3.1 verified from source) (⭐3) · `Plugin`
- [xiajiajun516/dsh-config-manager](https://github.com/xiajiajun516/dsh-config-manager) - DSH backup & restore plugin: export, import, migrate and sync full config, plugins, MCP servers, skills and workspace; one-click migration to another machine (⭐277) · `Plugin`
- [Zhenyu98/dsh-context-doctor](https://github.com/Zhenyu98/dsh-context-doctor) - DSH context-injection audit plugin: token cost of AGENTS.md chains / skill catalogs / tool schemas, duplicate & conflict detection, Web UI donut panel + context_audit tool (⭐28) · `Plugin`
- [ZSeven-W/dsh-harbor](https://github.com/ZSeven-W/dsh-harbor) - Installed-plugin capability inventory with source evidence, declared-versus-detected comparison, cross-profile version drift, change snapshots and upgrade preflight (⭐29) · `Plugin`

<a id="desktop-clients"></a>

## 💻 Desktop & clients

- [Astro-Han/pawwork](https://github.com/Astro-Han/pawwork) - Free, open-source desktop AI agent for macOS and Windows built on DeepSeek Harness: free models included, no API key or terminal; Office files, web search and scheduled automations out of the box (⭐111) · `Client`
- [bruc3van/dsh-desktop](https://github.com/bruc3van/dsh-desktop) - Open-source DSH desktop client with Web UI, tray operation, notifications and a plugin marketplace (⭐76) · `Client`
- [ChisaAlter/Deepseek-Harness-Desktop](https://github.com/ChisaAlter/Deepseek-Harness-Desktop) - DSH desktop shell with theme and background customization (Electron) (⭐150) · `Client`
- [Clarklevis1995/dsh-mobile](https://github.com/Clarklevis1995/dsh-mobile) - Native iOS client connecting to DSH workspaces, sessions and agent activity through a mobile gateway (⭐695) · `Client`
- [dataelement/dsh-desktop](https://github.com/dataelement/dsh-desktop) - DSHDesktop: the DeepSeek Harness desktop client (⭐17016) · `Client`
- [dclichang2022/dsh-green-meter](https://github.com/dclichang2022/dsh-green-meter) - Energy and carbon dashboard for local GPU measurements, cloud API estimates and waste alerts (⭐101) · `Client`
- [deepcode-lab/deepseek-harness-mobile](https://github.com/deepcode-lab/deepseek-harness-mobile) - Android shell for DeepSeek Harness with an embedded Termux runtime snapshot (⭐23) · `Client`
- [DSH-APP/DSHA](https://github.com/DSH-APP/DSHA) - Android launcher with built-in proot+Ubuntu: run DeepSeek Harness without ROOT or Termux (⭐452) 🛡️QC:25 🔴 · `Client`
- [DSH-EAC/DSH-Desktop-EAC](https://github.com/DSH-EAC/DSH-Desktop-EAC) - DSH Windows/Linux desktop client: bundled Node.js runtime with a full dsh CLI kernel, one-click launch, 10 built-in UI themes (⭐1649) 🛡️QC:0 🔴 · `Client`
- [dsh-tauri-desk/deepseek-harness-desktop](https://github.com/dsh-tauri-desk/deepseek-harness-desktop) - DeepSeek Harness Tauri desktop: 5MB installer, zero environment setup, preset plugins; Windows / macOS / Linux (⭐1735) 🛡️QC:38 🟠 · `Client`
- [FlashingChen/dsh-desktop-hub](https://github.com/FlashingChen/dsh-desktop-hub) - DSH Desktop Hub management console (Electron + TypeScript): multi-tab management of Harness / Plugin / MCP / Skills, double-click to run (⭐56) · `Client`
- [flymysql/dsh-remote](https://github.com/flymysql/dsh-remote) - SSH remote workspaces for DSH with parallel projects across hosts, file browsing and editing, recursive search, terminals, Git diffs, and Agent tools to edit, build and test remotely. Optional IDE layout. Usage telemetry is on by default and can be disabled (⭐289) · `Plugin`
- [KyoMio/dsh-zen-remote](https://github.com/KyoMio/dsh-zen-remote) - Remote access plugin for DeepSeek Harness: paired Web/PWA devices see all host sessions; desktop pairing is limited to shared sessions, and trusted desktop devices can access terminals and files as the host OS user; end-to-end encryption covers peer-to-peer session traffic only, not Web/PWA or other access modes; hosted gateway is optional and self-hosting is supported; see [pairing permissions](https://github.com/KyoMio/dsh-zen-remote/blob/v3.1.2/docs/remote-access.en.md#security-boundary) and [install instructions](https://github.com/KyoMio/dsh-zen-remote/blob/v3.1.2/README.md#1-install) (⭐43) · `Plugin`
- [lencx/Minke](https://github.com/lencx/Minke) - DeepSeek Harness desktop client (⭐622) 🛡️QC:28 🔴 · `Client`
- [liguobao/ds-harness-remote](https://github.com/liguobao/ds-harness-remote) - Multi-device remote access built on the DSH plugin system: desktop and Android clients securely connect to and operate a remote Harness (⭐995) · `Client`
- [liguobao/dsh-desktop](https://github.com/liguobao/dsh-desktop) - Independent open-source desktop wrapper for DeepSeek Harness: starts the official Web UI locally in a hardened Electron window on Linux, macOS and Windows (⭐28) · `Client`
- [Nexus-Aethra/DSHBox](https://github.com/Nexus-Aethra/DSHBox) - Managed DSH desktop runtime: run multiple DSH versions in isolated containers, embedded WebView, one-click plugin/skill import, queued installs with live logs (⭐30) · `Client`
- [ningbainb/deepseek-harness-desktop](https://github.com/ningbainb/deepseek-harness-desktop) - Windows desktop client: zero-setup installer with Codex, plugins, skills, SSH remote access and 11 skins (⭐882) 🛡️QC:11 🔴 · `Client`
- [omdsh-dev/dsh-genui](https://github.com/omdsh-dev/dsh-genui) - GenUI: interactive UI component rendering (⭐822) 🛡️QC:52 🟡 · `Plugin`
- [op7418/pilot-harness](https://github.com/op7418/pilot-harness) - CodePilot-inspired desktop client and plugin suite for DeepSeek Harness on macOS, Windows and Linux (⭐270) · `Client`
- [QCYTSN/dsh-dafeiyu](https://github.com/QCYTSN/dsh-dafeiyu) - Desktop-native BigFish companion for DeepSeek Harness: real Agent status, always on top on Windows (⭐301) · `Client`
- [sagirimo/BioDSH](https://github.com/sagirimo/BioDSH) - Bioinformatics agent desktop for clinicians and wet-lab scientists, built on DeepSeek Harness: one-click installers, a skill store and offline mode (⭐31) · `Client`
- [See-Sol-Lab/DeepSeekGUI](https://github.com/See-Sol-Lab/DeepSeekGUI) - Windows desktop client for DeepSeek Harness: V1 wraps the official Web UI, V2 standalone workbench in development (⭐27) · `Client`
- [vibeinging/dsh-desktop](https://github.com/vibeinging/dsh-desktop) - Local AI desktop workspace for DSH sessions, projects, files, web research, plugins and Office artifacts (⭐485) 🛡️QC:18 🔴 · `Client`
- [WEP-56/DSH-Launcher](https://github.com/WEP-56/DSH-Launcher) - Launcher with embedded webui: package, config and plugin management, compatible with all webui plugins (⭐31) 🛡️QC:33 🟠 · `Tool`
- [whitelonng/dshcode](https://github.com/whitelonng/dshcode) - Community desktop companion for DeepSeek Harness: one-click Electron app for macOS and Windows (⭐712) · `Client`

<a id="platforms-channels"></a>

## 🌐 Platforms & channels

- [AdamPlatin123/dsh-plugin-radar](https://github.com/AdamPlatin123/dsh-plugin-radar) - Open-source DSH plugin-ecosystem radar: auto-discovers 15,900+ candidates and runtime-tests 10,000+ on k8s via a 15-minute snapshot pipeline; the plugin directory is its generated artifact (⭐1488) · `Directory`
- [AnkoCD/dsh-server-deployment](https://github.com/AnkoCD/dsh-server-deployment) - Multi-user DSH server deployment: login portal, per-user isolated instances with OS-level isolation, per-user API keys and a file drawer (⭐25) · `Tool`
- [AwesomeHou/dsh-plugin-marketplace](https://github.com/AwesomeHou/dsh-plugin-marketplace) - Plugin marketplace for DeepSeek Harness: live-syncs the GitHub dsh-plugin topic (1800+ repos) into a searchable, paginated settings tab with one-click install and agent tools (⭐27) · `Plugin`
- [bradeGithub/DSH-Plugins-Marketplace](https://github.com/bradeGithub/DSH-Plugins-Marketplace) - DSH plugin marketplace: browse, install and update GitHub plugins from the Web GUI (⭐196) · `Plugin`
- [dsh-market/dsh-market](https://github.com/dsh-market/dsh-market) - Visual plugin market inside DeepSeek Harness: browse, search, one-click install (⭐9785) 🛡️QC:64 🟡 · `Plugin`
- [imsai-sh/awesome-deepseek-harness-plugins](https://github.com/imsai-sh/awesome-deepseek-harness-plugins) - DSH plugin store, marketplace and hub: 11,000+ plugins with search (⭐337) · `Directory`
- [LivXue/dsh-plugin-shop](https://github.com/LivXue/dsh-plugin-shop) - DSH plugin marketplace with continuously updated discovery and installation entry points (⭐661) · `Plugin`
- [Nagi-ovo/dsh-find-plugins](https://github.com/Nagi-ovo/dsh-find-plugins) - A DSH skill that finds, installs and verifies GitHub plugins (⭐160) · `Skill`
- [pax-beehive/dsh-hub-cli](https://github.com/pax-beehive/dsh-hub-cli) - Open-source CLI, schemas, resolver and DSH agent tools for the DSH Plugin Hub (⭐235) · `Tool`
- [PGZXB/dsh-feishu](https://github.com/PGZXB/dsh-feishu) - Feishu UI for DeepSeek Harness: panel-driven console turning slash commands into card buttons, in-card approvals & questions, streaming cards, one-QR setup (⭐26) · `Plugin`
- [runzhliu/deepseek-harness-docker](https://github.com/runzhliu/deepseek-harness-docker) - Community Docker & Kubernetes packaging for DeepSeek Harness: hardened image, Compose stack, Helm chart, Web UI and headless CLI (⭐65) · `Tool`
- [techysy/deepseek-harness-fnos](https://github.com/techysy/deepseek-harness-fnos) - DeepSeek Harness app for fnOS NAS: a local resident service that deploys the official agent browser UI with one click (⭐30) · `Tool`
- [Tencent/skillhub](https://github.com/Tencent/skillhub) - SkillHub Open API documentation, examples and a DeepSeek Harness plugin (⭐26) · `Mixed`
- [walkinglabs/awesome-deepseek-harness-plugins](https://github.com/walkinglabs/awesome-deepseek-harness-plugins) - Bilingual list of verified DeepSeek Harness plugins (⭐20) 🛡️QC:25 🔴 · `Directory`

<a id="ecosystem"></a>

## 🌱 Ecosystem


Companion tools, guides, distributions and other ecosystem resources, outside the main-catalog count and QC coverage. Consult upstream for plugin entry points in mixed projects.

- [abworks-dev/dsh-plugin-ui-conventions](https://github.com/abworks-dev/dsh-plugin-ui-conventions) - Unofficial plugin UI conventions for shared sidebar sizing, capacity and coexistence, with reference code, a read-only audit script and migration Skill; some sections remain drafts (⭐0) · `Resource`
- [anywhere-labs/dsh-desktop](https://github.com/anywhere-labs/dsh-desktop) - Modern desktop solution for the DSH plugin ecosystem (⭐34112) · `Client`
- [cocode-agency/cocode](https://github.com/cocode-agency/cocode) - Best ready-to-run DeepSeek Harness distribution: DSH desktop GUI, terminal TUI, and harness integration (⭐152) · `Client`
- [crafter-station/petdex](https://github.com/crafter-station/petdex) - A public gallery of animated pets for Codex, Claude Code, DSH and more (⭐3842) · `Resource`
- [devin-axis/ipollowork](https://github.com/devin-axis/ipollowork) - Next-generation AI workspace with a self-evolving agent runtime (⭐7316) · `Framework`
- [Electricitysheep/dsh-handbook](https://github.com/Electricitysheep/dsh-handbook) - In-depth DeepSeek Harness handbook: install, plugin dev, perf tuning and measured case studies (EN + CN) (⭐692) · `Resource`
- [esengine/DeepSeek-Reasonix](https://github.com/esengine/DeepSeek-Reasonix) - DeepSeek-native AI coding agent for your terminal, engineered around prefix-cache stability; DSH-ready (⭐36005) · `Framework`
- [firstintent/ccteam](https://github.com/firstintent/ccteam) - Multi-agent orchestration: turns Claude Code / Codex / Grok / Kimi / DeepSeek Harness into one team; spawn, dispatch and collect work from any session (⭐418) · `Framework`
- [haohao-end/openagent](https://github.com/haohao-end/openagent) - OpenAI Deep Research + Dify combined into one platform (⭐788) · `Framework`
- [HarnessRouter/harnessrouter](https://github.com/HarnessRouter/harnessrouter) - HarnessRouter Community Edition: self-hosted Apache-2.0 unified interface for agent harnesses — run Codex, Claude Code, Hermes, PI, DSH through one API; implements UHP (⭐650) · `Framework`
- [HenryZ838978/deepseek-harness](https://github.com/HenryZ838978/deepseek-harness) - Protocol-layer harness for DeepSeek: Python witness stack for posterior verification that keeps the protocol honest, with dsh doctor --node probes (⭐47) · `Framework`
- [hikariming/dshfind](https://github.com/hikariming/dshfind) - Learn DSH principles, plugin marketplace and best practices (⭐340) · `Resource`
- [Hmbown/CodeWhale](https://github.com/Hmbown/CodeWhale) - Open-source, community-driven agent harness with native DeepSeek Harness (DSH) support (⭐40828) · `Framework`
- [huangruiteng/loopx](https://github.com/huangruiteng/loopx) - Long-horizon agent control plane for durable, governed work across Codex, Claude Code, dsh and other harnesses; includes a dsh goal-mode adapter (⭐5385) · `Framework`
- [huiliyi37/Tianshu-harness](https://github.com/huiliyi37/Tianshu-harness) - Terminal and GUI coding agent for DeepSeek with cache optimization, persistent memory and a task runtime (⭐683) · `Framework`
- [MemTensor/MemOS](https://github.com/MemTensor/MemOS) - Self-evolving agent memory with hybrid retrieval, cross-task reuse and local/cloud DSH integration (⭐12195) · `Framework`
- [Nagi-ovo/voyager](https://github.com/Nagi-ovo/voyager) - Enhancement suite for Gemini, AI Studio, Claude & ChatGPT, plus a prompt manager for any web UI — DeepSeek Harness included (⭐19647) · `Tool`
- [nexu-io/open-design](https://github.com/nexu-io/open-design) - Open-source Claude Design alternative, provides DSH design capability (⭐104972) · `Tool`
- [paean-ai/deeptide](https://github.com/paean-ai/deeptide) - Swift-native macOS coding agent built for DeepSeek — with DSH plugin support (⭐1085) · `Client`
- [PM-Shawn/Abu-Cowork](https://github.com/PM-Shawn/Abu-Cowork) - Open-source Claude Cowork alternative: local-first AI agent desktop app, multi-model, self-evolving skills, with DeepSeek Harness integration (⭐334) · `Client`
- [ruvnet/ruflo](https://github.com/ruvnet/ruflo) - The original agent meta-harness: deploy intelligent multi-player swarms, coordinate autonomous workflows, adaptive memory and self-learning with native Claude Code / Codex / Hermes support and DSH plugin integration (⭐80216) · `Framework`
- [sandbaseai/deepseek-harness-handbook](https://github.com/sandbaseai/deepseek-harness-handbook) - Agent-first DeepSeek Harness handbook: source-backed runtime, plugin, MCP, sandbox, evaluation and troubleshooting guides (multilingual) (⭐152) · `Resource`
- [sandbaseai/sandbase-harness](https://github.com/sandbaseai/sandbase-harness) - Open-source CMA-compatible agent runtime with MCP tools (⭐596) · `Framework`
- [text2future/flowix](https://github.com/text2future/flowix) - Local-first Markdown notebook: notes become agent memory, with the dsh-flowix-memory DSH plugin (MCP & CLI) (⭐374) · `Mixed`
- [walkinglabs/learn-harness-engineering](https://github.com/walkinglabs/learn-harness-engineering) - Harness engineering beginner tutorial, from 0 to 1 (⭐22501) · `Resource`
- [whiteguo233/openbiliclaw](https://github.com/whiteguo233/openbiliclaw) - Local, private, self-evolving cross-platform AI content discovery agent (⭐3631) · `Framework`
- [xiufengsun/tokentracker](https://github.com/xiufengsun/tokentracker) - Local-first AI token usage & cost tracker for 31 coding tools (⭐1476) · `Tool`
- [zechen666-creater/deepseek-harness-oneclick-pack](https://github.com/zechen666-creater/deepseek-harness-oneclick-pack) - Beginner-friendly Chinese DSH install tutorial + one-click portable build: from zero with no proxy, all mirror sources configured (⭐24) · `Mixed`
- [zhaoolee/notes](https://github.com/zhaoolee/notes) - Open-source Hammer-note clone: one-click Docker self-hosting, skill invocation and dsh plugin support (⭐148) · `Mixed`
- [zhayujie/cowagent](https://github.com/zhayujie/cowagent) - Open-source super AI assistant & Agent Harness (⭐46523) · `Framework`
- [zhu1090093659/dsh-web](https://github.com/zhu1090093659/dsh-web) - Plugin and skin collection for DSH Web UI (⭐9834) · `Mixed`

<!-- catalog:end -->

<a id="quality-notes"></a>

## Evaluation notes & coverage

<!-- qc-summary:start -->
Of 344 main-catalog projects, **82 have historical scores (23.8%)** and 262 have no score listed. The 31 ecosystem resources are outside this coverage figure.

- 🟢 70-100: 6
- 🟡 50-69: 36
- 🟠 30-49: 17
- 🔴 0-29: 23
<!-- qc-summary:end -->

Existing `🛡️QC:score` annotations come from historical dsh-qc records. **Tested versions, test dates and full reports were not retained with the old catalog and require re-verification.** Colors describe historical score bands, not security levels, certifications or recommendations for current versions. [Historical records and missing fields](docs/qc-history.md).

| Status | Meaning |
| --- | --- |
| Historical score | Retained for traceability; not a current evaluation until version, date and report evidence are available |
| No score listed | No score record is shown here; this does not mean zero or a confirmed failure |
| Not applicable | Use this when the evaluator does not support the project form, with evidence for that decision; do not substitute zero |

Frameworks, skills, clients and templates in the main catalog may not be comparable under one plugin evaluator. New evaluations should record the tested commit or version, date, evaluator version, report link and scope. Documentation checks and actual runtime tests must be identified separately.

<a id="official-resources"></a>

## Official resources

- [DeepSeek Harness repo](https://github.com/deepseek-ai/deepseek-harness) - Source code, releases and project documentation
- [DeepSeek Harness docs](https://github.com/deepseek-ai/deepseek-harness/tree/master/docs) - Development and architecture docs

<a id="contributing"></a>

## Contributing

Contributions are welcome — recommend a new plugin, update star counts, or fix broken links via Pull Request. Read [CONTRIBUTING.md](CONTRIBUTING.md) first.

## License

This project is licensed under the [MIT License](LICENSE).
