# Awesome DSH Plugins 2027

按用途整理的 DeepSeek Harness（DSH）插件、Skills、客户端与配套项目目录，面向中文开发者持续维护。

**[English](README.en.md)** · [如何安装](#installation) · [评测说明](#quality-notes) · [推荐项目](CONTRIBUTING.md)

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![GitHub stars](https://img.shields.io/github/stars/Herdeny/awesome-dsh-plugins-2027?style=social)](https://github.com/Herdeny/awesome-dsh-plugins-2027)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
![Last updated: 2026-12-26](https://img.shields.io/badge/last--updated-2026--12--26-brightgreen.svg)
![Projects: 375](https://img.shields.io/badge/projects-375-orange.svg)

<!-- catalog-summary:start -->
收录 **375 个项目**：主目录 344 个，生态资源 31 个。项目类型与安装方式不同，收录不代表已通过运行测试。
<!-- catalog-summary:end -->

<a id="find-by-need"></a>

## 按需求查找

| 我想做什么 | 从这里开始 |
| --- | --- |
| 编程、组织任务或开发插件 | [开发工具](#development-tools) · [测试与质检](#testing-qa) · [模板](#examples-templates) |
| 查文献、处理资料或辅助学习 | [科研与外部集成](#mcp-integrations) · [开发工具](#development-tools) |
| 让会话记住项目、管理长上下文 | [记忆与上下文](#memory-context) |
| 生成设计、图片或处理多模态内容 | [设计与创意](#design-creative) · [视觉](#vision) |
| 改善界面、主题或会话体验 | [Web UI](#web-ui) · [主题](#themes-appearance) · [会话与消息](#sessions-messages) |
| 在桌面、手机或其他渠道使用 DSH | [桌面与客户端](#desktop-clients) · [平台与渠道](#platforms-channels) |
| 接入模型、查看花费或检查插件权限 | [模型与额度](#models-quota) · [安全与审计](#security-audit) |

<a id="recent-additions"></a>

## 近期新增

最近 6 项，日期链接指向本目录的收录提交；这里的顺序不代表质量排名。

<!-- recent-additions:start -->
| 收录日期 | 项目 | 用途 |
| --- | --- | --- |
| [2026-12-25](https://github.com/Herdeny/awesome-dsh-plugins-2027/commit/e9743bc381c4f1ba895235e59b905e77038ab222) | [zmq6931/dsh-chat-font-zoom-ad](https://github.com/zmq6931/dsh-chat-font-zoom-ad) | 输入栏 A−/A+ 调整聊天正文与草稿字号 |
| [2026-12-24](https://github.com/Herdeny/awesome-dsh-plugins-2027/commit/00db38cf85e464d70e4fd819c0f75e077e1841e6) | [AleksRoyal/dsh-gigachat](https://github.com/AleksRoyal/dsh-gigachat) | 接入 Cloud.ru 与 GigaChat 模型服务 |
| [2026-12-23](https://github.com/Herdeny/awesome-dsh-plugins-2027/commit/6c4bbf00daaf1080bab78d6ff7f931a52b8567e2) | [BullModel/dsh-plugin-bullmodel](https://github.com/BullModel/dsh-plugin-bullmodel) | 接入 BullModel 第三方模型网关并查询公开价格 |
| [2026-12-23](https://github.com/Herdeny/awesome-dsh-plugins-2027/commit/fa790d092e41c18d53d844d8423aeb3e62423148) | [OakcoderX/solopup-memory](https://github.com/OakcoderX/solopup-memory) | 跨会话保留项目约定及原话来源 |
| [2026-12-21](https://github.com/Herdeny/awesome-dsh-plugins-2027/commit/06f1f4b9628518449fe9e26f3c41eaa69711163c) | [TheStreamCode/deepseek-harness-theme-abyssal-whale](https://github.com/TheStreamCode/deepseek-harness-theme-abyssal-whale) | 根据外观设置切换明暗像素鲸主题 |
| [2026-12-20](https://github.com/Herdeny/awesome-dsh-plugins-2027/commit/8f5103413de89f33c0a6e0f2fb9b2223821515fd) | [KyoMio/dsh-zen-remote](https://github.com/KyoMio/dsh-zen-remote) | 远程访问 DSH 会话，支持 Web/PWA 与桌面配对 |
<!-- recent-additions:end -->

<a id="contents"></a>

## 分类目录

- [🔌 开发框架与工具](#development-tools)
- [🎨 设计与创意](#design-creative)
- [👁️ 视觉与多模态](#vision)
- [🖥️ Web UI 与界面](#web-ui)
- [🎨 主题与外观](#themes-appearance)
- [💰 模型与额度](#models-quota)
- [🧪 测试与质检](#testing-qa)
- [📦 示例与模板](#examples-templates)
- [💬 会话与消息](#sessions-messages)
- [🎮 趣味](#just-for-fun)
- [🧩 MCP 与集成](#mcp-integrations)
- [🧠 记忆与上下文](#memory-context)
- [🔒 安全与审计](#security-audit)
- [💻 桌面与客户端](#desktop-clients)
- [🌐 平台与渠道](#platforms-channels)
- [🌱 生态项目 / Ecosystem](#ecosystem)
- [官方资源 / Official resources](#official-resources)
- [安装与适用范围](#installation)
- [评测说明](#quality-notes)
- [贡献指南](#contributing)

<a id="installation"></a>

## 安装与适用范围

先看条目末尾的类型：`插件` 按上游说明加入 DSH 的目标 profile；`Skill`、`MCP`、`预设`、`客户端`、`模板`、`工具` 和 `目录` 各有不同的使用方式。`复合项目` 包含多种形态，`集成` 表示连接其他系统的项目。`主题` 是外观包，`框架` 与 `资源` 按其独立说明使用。类型依据当前功能资料标注，用于导航，不等于已经验证安装成功。

以下仅核验了安装资料和入口，没有在本机安装运行。是否支持当前 DSH 版本、需要哪些模型或外部服务，请先查看上游说明。

| 项目 | 安装入口 | 适用范围与依赖 | 资料核验日期 |
| --- | --- | --- | --- |
| 提示音 | 插件管理器输入 `dsh-plugin-notify-sounds@1.9.2`；[说明](https://github.com/BillCx330/dsh-plugin-notify-sounds) | Web 界面与桌面宿主；浏览器声音和系统通知受权限设置影响 | 2026-11-01 |
| Harbor | 插件管理器输入 `@zseven-w/dsh-harbor@0.1.0-rc.4`；[说明](https://github.com/ZSeven-W/dsh-harbor) | 已安装插件的能力清单；可选升级预检会下载目标宿主并导入插件入口 | 2026-11-18 |
| StudyHub | [v4.1.0 完整发布包](https://github.com/EricWang1358/dsh-web-studyhub/releases/tag/v4.1.0)，按上游步骤添加 tgz | DSH 0.2；生成题目需配置模型，转写需相应服务，费用由提供商决定 | 2026-11-01 |
| Zotero | 插件管理器输入 `dsh-zotero`；[说明](https://github.com/Vncntvx/dsh-zotero) | 需运行 Zotero 7+ 并开启本地 API；写入功能需 Zotero 10 | 2026-11-01 |

各分类按 **仓库名称排序，不区分大小写**。星数是核对时的快照；未标注 QC 分数不表示低质量，已有分数也不代表当前版本通过验证，详见[评测说明](#quality-notes)。

<!-- catalog:start -->

<a id="development-tools"></a>

## 🔌 开发框架与工具

- [1420079678-ctrl/agent-body](https://github.com/1420079678-ctrl/agent-body) - 模块化 Agent 扩展：工具按需加载、任务状态协调、记忆整理与失败复检 (⭐3) · `插件`
- [1692775560/dsh-Mimir-Academic-research](https://github.com/1692775560/dsh-Mimir-Academic-research) - Mimir 一站式科研工作台插件：LaTeX 论文边写边编译、arXiv 文献管理、实验追踪、指标图表与 GPU 服务器 SSH 任务编排 (⭐223) · `插件`
- [a735624258/dsh-skill-picker](https://github.com/a735624258/dsh-skill-picker) - WorkBuddy 同款 Skill 选择器：在输入框挑选 skill，自动插入官方 /skill-name 手势随消息一起发送 (⭐26) · `插件`
- [akira399/dsh-godot-skill](https://github.com/akira399/dsh-godot-skill) - Godot Engine 4.x 全栈游戏开发技能插件：运行时注册 godot-4-development 技能 (⭐23) · `复合项目`
- [chenqianyu486-sys/dsh-zju-lecture-note](https://github.com/chenqianyu486-sys/dsh-zju-lecture-note) - 将浙大智云课堂字幕整理成 Markdown 讲义，可用 Typst 生成 PDF，需 Python 3.9+ 与生成讲义的模型，受限课程需要浙大登录态 (⭐5) · `插件`
- [christopherarter/superpowers-reasonix](https://github.com/christopherarter/superpowers-reasonix) - Superpowers 技能包移植到 Reasonix 编程 Harness（DeepSeek 原生终端代理，支持 DSH 生态） (⭐94) · `Skill`
- [chuspeeism/dashi-taskboard](https://github.com/chuspeeism/dashi-taskboard) - 现代化可灵活嵌入的任务面板，支持 Codex、DeepSeek Harness (⭐3419) · `工具`
- [DCspirit-23/DSH-inspired-Code-Simplification-Skill](https://github.com/DCspirit-23/DSH-inspired-Code-Simplification-Skill) - 移植自 DSH 官方 dsh-find-simplifications 的 Codex 技能：找出并应用代码简化机会 (⭐28) · `Skill`
- [deepseek-ai/deepseek-harness](https://github.com/deepseek-ai/deepseek-harness) - DeepSeek Harness 官方主仓库，践行“一切皆插件”的扩展理念 (⭐266362) · `框架`
- [dhicoc/dsh-reverse-skill](https://github.com/dhicoc/dsh-reverse-skill) - 完整 reverse-skill（85 个 SKILL.md）DSH Cordis 插件：逆向工程、授权渗透测试与安全研究技能包 (⭐118) · `复合项目`
- [dream-num/dsh-univer-office](https://github.com/dream-num/dsh-univer-office) - Univer 官方 Office 插件：表格、文档、幻灯片、画布与关系表合一运行时，支持多 Agent 协作与版本化变更 (⭐644) · `插件`
- [dsh-wsl-workspace-maintainers/dsh-wsl-workspace](https://github.com/dsh-wsl-workspace-maintainers/dsh-wsl-workspace) - Windows 上的 WSL 工作区插件：从 DSH 界面添加 Linux 工作区，让会话的 shell 与文件工具在对应发行版中运行 (⭐103) · `插件`
- [edison7009/EchoBird](https://github.com/edison7009/EchoBird) - 一键安装 + 模型切换：覆盖 Claude Code、Codex、Grok、DSH、Kimi、Qwen、Aider 等 15+ 编程代理 (⭐3467) 🛡️QC:21 🔴 · `工具`
- [EricWang1358/dsh-web-studyhub](https://github.com/EricWang1358/dsh-web-studyhub) - StudyHub 学习插件：从课件与笔记生成带出处的题目，支持间隔复习、错题分析和录音转写 (⭐157) · `插件`
- [ExElectron/dsh-tool-hongtou](https://github.com/ExElectron/dsh-tool-hongtou) - 红头公文生成插件：两阶段解耦流水线（LLM 结构化提纲 + 确定性 Word 2003 XML 版式渲染）产出标准红头公文 (⭐27) · `插件`
- [FeatherHunter/dsh-mattpocock-skills-deck](https://github.com/FeatherHunter/dsh-mattpocock-skills-deck) - MattSkillsDeck：让 mattpocock/skills 在 DSH 里化作一块看得见、派得动的任务板 (⭐50) · `复合项目`
- [Fei2411/DS-Bot](https://github.com/Fei2411/DS-Bot) - 基于 DSH 的多 Bot 工作台：主 Bot 调度、Bot 间消息、群聊与持久记忆，提供插件和桌面应用 (⭐4593) · `复合项目`
- [foryourhealth111-pixel/Vibe-Skills](https://github.com/foryourhealth111-pixel/Vibe-Skills) - 通用 Skill 路由器：自动路由本地 Skills，智能编排 Harness 工作流（含 DSH） (⭐3783) 🛡️QC:0 🔴 · `复合项目`
- [HiWhaleW/dsh-toolbox](https://github.com/HiWhaleW/dsh-toolbox) - 本地优先 DSH 工具箱：产品研究、上下文切换、插件预检与兼容性监控，安全导向的可视化控制面板 (⭐29) · `插件`
- [hluica/dsh-parent-instructions](https://github.com/hluica/dsh-parent-instructions) - 按父根标记为嵌套 Git 工作区补充父级 AGENTS.md 等指导文件，并保留来源和长度限制。需先本地构建依赖，面向 DSH 0.2.2-rc.3 起 (⭐0) · `插件`
- [JingHao-Leon/dsh-alpha-desk](https://github.com/JingHao-Leon/dsh-alpha-desk) - Alpha Desk：合规优先的 AI 投资台技能包，把 Agent 会话变成多策略基金回测与研究台 (⭐39) · `Skill`
- [KelaoHu/dsh-lowtide](https://github.com/KelaoHu/dsh-lowtide) - 错峰任务委派插件：闲时把任务排好，让它们无人值守地在低峰时段跑完并交回报告，支持人工裁决，桌面端 + Web 端 (⭐157) · `插件`
- [LayneChai/superpowers-dsh](https://github.com/LayneChai/superpowers-dsh) - Superpowers 技能包移植到 DSH：TDD、调试、规划与协作技能 (⭐88) · `Skill`
- [LHCWN/dsh-triage-desk](https://github.com/LHCWN/dsh-triage-desk) - GitHub 待办台：汇总审查与重审请求、可合并 PR、失败 CI 和 Issue，可为本地或 SSH 编码代理准备任务提示并打开终端；需 DSH >=0.2.2-rc.2 <0.3 及已登录的 gh，代理与 SSH 需另行配置，可能产生模型费用 (⭐2) · `插件`
- [liceses/dsh-gitbash-preset](https://github.com/liceses/dsh-gitbash-preset) - 一键安装「极简模式 (Git Bash)」agent preset：把 DSH 极简模式中的 bash 调用映射为 Git Bash 环境 (⭐135) · `预设`
- [linhut/gongwen-skill](https://github.com/linhut/gongwen-skill) - 中文公文全流程处理工具：GB/T 9704 格式检查与修复、内容优化、模板生成、Markdown 转公文、事实核验，原生支持 DSH 技能系统 (⭐41) · `Skill`
- [loongsuite/dsh-plugin](https://github.com/loongsuite/dsh-plugin) - OpenTelemetry 链路追踪：记录 Agent 回合、模型与工具调用、延迟和 Token 用量，支持 OTLP 导出 (⭐24) · `插件`
- [maci0/dsh-alias](https://github.com/maci0/dsh-alias) - 用 /alias 管理自定义斜杠命令，将别名展开为命令或提示词，支持参数替换和四层嵌套上限；侧栏及插件卡片共享设置，需 DSH 0.2.2-rc.4 起，不接收附件 (⭐0) · `插件`
- [MiaoQichuan/new-litigation-visualization](https://github.com/MiaoQichuan/new-litigation-visualization) - 给法律人的诉讼可视化工具集：把凌乱的诉讼图重画成能进材料的图，或直接读案件材料画准一张时间轴，Claude Skill / DSH 通用 (⭐49) · `Skill`
- [MichengAI/dsh-skills-manager](https://github.com/MichengAI/dsh-skills-manager) - 在 DSH 中统一加载并安全管理本机 Agent Skills (⭐34) · `插件`
- [omdsh-dev/dsh-custom-tool](https://github.com/omdsh-dev/dsh-custom-tool) - Monaco 编辑器创建与管理沙箱化 JavaScript 工具：模型驱动的工具全生命周期 (⭐23) · `插件`
- [omdsh-dev/dsh-toolkit](https://github.com/omdsh-dev/dsh-toolkit) - DSH 零依赖工具包合集：time/encoding/json/calculator/csv/regex/markdown/diff/stat/schema 十个确定性工具，统一入口一键安装 (⭐28) · `插件`
- [omdsh-dev/dsh_workflow](https://github.com/omdsh-dev/dsh_workflow) - 可保存、观察与恢复的多 Agent 工作流，支持任务调度与执行治理 (⭐108) · `插件`
- [PerryLink/dsh-industry-research](https://github.com/PerryLink/dsh-industry-research) - 行业与公司研究领域包：方法论技能、产业链图谱、公开信源政策/新闻跟踪、公司研究卡片与可审计研究报告（仅研究，非投资建议） (⭐64) · `Skill`
- [PerryLink/dsh-plugin-guide](https://github.com/PerryLink/dsh-plugin-guide) - 社区维护的插件开发知识库：按需 Skill、版本迁移资料，以及脚手架与静态检查 CLI (⭐64) · `复合项目`
- [qkycir-123/dsh-run2skill](https://github.com/qkycir-123/dsh-run2skill) - 把成功的 DeepSeek Harness 会话自动沉淀为可复用、可审查的 Agent Skill (⭐99) · `插件`
- [RealSeaberry/AutoMCM-Pro](https://github.com/RealSeaberry/AutoMCM-Pro) - 全栈式自动数学建模竞赛 Skill：AI 自动驾驶、人类副驾，GitOps 流水线 + 强制代码自证，支持 Claude Code / Codex / opencode / DSH (⭐224) · `Skill`
- [Rianico/dsh-better-edit](https://github.com/Rianico/dsh-better-edit) - 哈希锚定的 read/edit/undo_last_edit 工具：防编辑错位，更省 token、成本更低 (⭐22) · `插件`
- [rootkiller6788/dsh-launcher](https://github.com/rootkiller6788/dsh-launcher) - 释放 DSH 插件化内核能力：把 Runtime、Provider、Plugin、Skill、MCP 等能力统一编排 (⭐22) · `复合项目`
- [sandbaseai/sandbase-skills](https://github.com/sandbaseai/sandbase-skills) - 88 个可安装开源 Agent Skills：研究、社交情报、营销与商业工作流，兼容 Codex / Claude Code / Cursor / Gemini CLI / DSH (⭐129) · `Skill`
- [SheberDavid/v4-flash-godmode-opencode-go](https://github.com/SheberDavid/v4-flash-godmode-opencode-go) - DSH agent 预设：让 opencode-go 的 DeepSeek V4 Flash 从“鬼模式”切换到“神模式” (⭐499) 🛡️QC:25 🔴 · `预设`
- [shengsheng90/DSH-taskboard](https://github.com/shengsheng90/DSH-taskboard) - 原生本地任务看板插件：SQLite 项目、Agent 认领/复核与原生 Web UI，无 iframe、无第二会话运行时 (⭐327) · `插件`
- [skymecode/deepseek-harness-for-vscode](https://github.com/skymecode/deepseek-harness-for-vscode) - DSH 原生 VS Code 编码代理扩展：会话管理、流式 Markdown、斜杠命令与插件中心，零部署免 WebUI (⭐145) · `集成`
- [Smalldy/godot-bridge](https://github.com/Smalldy/godot-bridge) - Godot 4.x 游戏驱动插件：通过游戏内 TCP 交互服务器启动并操控运行中的 Godot 游戏，用原生 Agent 工具替代 godot-mcp (⭐26) · `插件`
- [songyang0603/ds-spec-loop](https://github.com/songyang0603/ds-spec-loop) - 仓库原生 Spec 编程的可移植 Agent Skill，参考公开的 DeepSeek Harness 工程实践 (⭐38) · `Skill`
- [SPYfighting/dsh-science-plugin](https://github.com/SPYfighting/dsh-science-plugin) - 按项目选择科研专家与技能，组织论文、任务、引用和图表；支持 DSH Web 0.2.2-rc.3/rc.5 与 0.2.3-alpha.2，SSH 连接需预先确认可信主机指纹 (⭐0) · `插件`
- [T-Auto/dsh-ops](https://github.com/T-Auto/dsh-ops) - DSH 工具包：文件检索与编辑、按需工具加载和 PTC 类型化 SDK，并提供 Windows Bash 集成 (⭐4830) · `插件`
- [tong-io/tongflow](https://github.com/tong-io/tongflow) - 多模态工作流工作室与引擎（画布 + Python 插件引擎），含 dsh-tongflow 工作室插件 (⭐1005) 🛡️QC:30 🟠 · `复合项目`
- [xiaobright/dsh-anchored-standard](https://github.com/xiaobright/dsh-anchored-standard) - 两阶段 DSH 预设：先进行最小对齐引导，再完成标准化对齐 (⭐3731) 🛡️QC:31 🟠 · `预设`
- [Yourdaylight/stock_datasource](https://github.com/Yourdaylight/stock_datasource) - 基于 Tushare 的本地财经数据源，提供 HTTP、MCP 与 DSH Skill 接口及多渠道提醒 (⭐184) · `复合项目`
- [zuwenyin/dsh-plugin-upgrader](https://github.com/zuwenyin/dsh-plugin-upgrader) - 在插件页管理版本、批量升级或切换版本，提供进度、取消和安装源设置，并标出待用户批准的构建脚本（上游验证 DSH 0.2.1-rc.5） (⭐3) · `插件`
- [Zvyan/PromptForge](https://github.com/Zvyan/PromptForge) - 多平台提示词工程框架：9 大领域 56 个结构化模板、118 个预设，原生适配 DSH / Cursor / Claude / OpenAI，附 FastAPI Web UI 与 Typer CLI (⭐26) · `Skill`

<a id="design-creative"></a>

## 🎨 设计与创意

- [439436269-ctrl/dsh-preview-stl](https://github.com/439436269-ctrl/dsh-preview-stl) - 侧栏 STL 网格预览，支持二进制与 ASCII 格式、交互式 3D 视图以及尺寸、体积和闭合性分析（需要 WebGL） (⭐0) · `插件`
- [devin-axis/deepseek-design](https://github.com/devin-axis/deepseek-design) - 可编辑设计系统，支持 AI 生成、可视化编辑、模板市场与 PPT (⭐1638) 🛡️QC:17 🔴 · `插件`
- [EthanYoQ/AI-Novel-Writer](https://github.com/EthanYoQ/AI-Novel-Writer) - AI 小说创作软件：把灵感、角色、世界观、大纲、章节写作、审稿与修稿组织成可控流程，提供 Windows/macOS 桌面版、Ollama 集成与 DSH 插件预览 (⭐806) · `复合项目`
- [hldz-top/dsh-story-weaver](https://github.com/hldz-top/dsh-story-weaver) - 长篇小说分阶段选模、断点续写与连贯性审校，可导出本地互动 HTML 阅读档案；npm 安装，需 DSH 0.2.2-rc.3 至 0.3.0 以下及 Node 22.19+（22.x）或 24+ (⭐13) · `插件`
- [kingselyjoe/video-shotcraft-dsh](https://github.com/kingselyjoe/video-shotcraft-dsh) - 面向 DSH 的电影感产品视频 Agent Skill：152 张镜头配方卡、Remotion 模板、代码组件与音频资产 (⭐23) · `Skill`
- [kwhi6693-web/photo-abstract-editorial](https://github.com/kwhi6693-web/photo-abstract-editorial) - 照片转杂志编辑风 Skill：场景感知布局、创意控制与严格保真合成，含 Codex 原版与 V3 自适应版 (⭐97) · `Skill`
- [LaplaceYoung/dsh-directorx](https://github.com/LaplaceYoung/dsh-directorx) - DirectorX 的 DSH 插件版：AI 视频/图片/音频技能、知识语料库，以及可配置的视觉/图像/视频/音频模型工具 (⭐29) · `插件`
- [LiPu-jpg/Openwrite](https://github.com/LiPu-jpg/Openwrite) - dsh-Openwrite：OpenWrite 的 DeepSeek Harness 小说创作插件，含统一创作 Agent、90 个小说工具、原生工作台与标准审稿 DAG (⭐691) · `插件`
- [oceanz0312/dsh-lovideo](https://github.com/oceanz0312/dsh-lovideo) - 用已配置的模型生成分镜与字幕，通过本机浏览器和 FFmpeg 渲染并导出 MP4 (⭐6) · `插件`
- [shanliuling/dsh-image-gen](https://github.com/shanliuling/dsh-image-gen) - 在 DSH 对话中直接生成图片 (⭐320) · `插件`
- [sonhoang23/dsh-mindmap](https://github.com/sonhoang23/dsh-mindmap) - DSH Web 原生 Markdown 思维导图预览，支持缩放、布局、折叠及 MD/SVG/PNG 导出；可选 Better Sidebar 集成支持受版本校验保护的文件保存。实验性源码安装，需 Node ≥24.9 与 pnpm (⭐8) · `插件`
- [zenstory-ai/oh-story-dsh](https://github.com/zenstory-ai/oh-story-dsh) - 小说创作与短剧生产插件：由 Oh Story 与 Drama Skills 驱动的写作工作流 (⭐649) · `复合项目`
- [zhaiyateng/dsh-design-skills](https://github.com/zhaiyateng/dsh-design-skills) - 设计美学技能包：dark-saas / Apple 极简 / 新拟态 / 粗野主义 / 玻璃拟态 / 日式极简 6 种风格，让 Vibe Coding 网站告别「AI 味」 (⭐22) · `Skill`
- [zseven-w/dsh-openpencil](https://github.com/zseven-w/dsh-openpencil) - OpenPencil 预览、检查与编辑插件 (⭐200) 🛡️QC:64 🟡 · `插件`

<a id="vision"></a>

## 👁️ 视觉与多模态

- [anionex/dsh-vision-toolkit](https://github.com/anionex/dsh-vision-toolkit) - 让纯文本模型完成意图图片问答、长截图 OCR 与 UI 还原 (⭐917) 🛡️QC:65 🟡 · `插件`
- [hisence999/DSH-vision](https://github.com/hisence999/DSH-vision) - 纯文本模型直接发图：图片自动转文字描述回传，多模态模型原样放行，read_image 工具可用 (⭐34) 🛡️QC:38 🟠 · `插件`
- [HuanLinOTO/dsh-plugin-mineru](https://github.com/HuanLinOTO/dsh-plugin-mineru) - 向模型暴露 MinerU 文档解析工具：PDF/图片/DOCX/PPTX/XLSX 一键转为结构化 Markdown/JSON (⭐43) · `插件`
- [jing-hy/picturereader](https://github.com/jing-hy/picturereader) - 像素级图片读取插件：image_scan/image_ocr/image_sample 工具 + 图片阅读技能，纯文本模型也能读图，纯本地运行 (⭐34) 🛡️QC:44 🟠 · `复合项目`
- [liustack/modlens](https://github.com/liustack/modlens) - DSH 视觉桥接插件，为纯文本 Agent 提供视觉能力 (⭐4641) 🛡️QC:43 🟠 · `插件`
- [oil-oil/dsh-vision](https://github.com/oil-oil/dsh-vision) - 为 DeepSeek Harness 提供接近原生体验的图像理解能力 (⭐83) 🛡️QC:69 🟡 · `插件`
- [SAOS-3624/dsh-video-storyboard](https://github.com/SAOS-3624/dsh-video-storyboard) - 按镜头生成带时间码的分镜图，支持局部放大、台词定位与字幕提取；需 ffmpeg 和 ffprobe (⭐351) · `插件`
- [tianmingwan/dsh-vision-any](https://github.com/tianmingwan/dsh-vision-any) - 让纯文本 DSH Agent 直接粘贴图片，支持任意 OpenAI 兼容 / Anthropic / Gemini 视觉 API (⭐22) 🛡️QC:61 🟡 · `插件`
- [william-jin-cmu/dsh-vision](https://github.com/william-jin-cmu/dsh-vision) - view_image 工具桥接任意 OpenAI 兼容 VLM（默认智谱免费档，实测 4 厂商 10 模型） (⭐32) 🛡️QC:47 🟠 · `插件`
- [WinterOne-hub/dsh-voice-notes](https://github.com/WinterOne-hub/dsh-voice-notes) - 在 DSH Desktop 用 SenseVoice 本地转写录音和听写，支持回放历史及插入草稿。支持 macOS，Windows x64 为预览版。可选整理和翻译会调用所选模型 (⭐0) · `插件`
- [xiincs/claude-code-vision-skill](https://github.com/xiincs/claude-code-vision-skill) - 接入豆包、通义千问与 GPT-4o，支持截图、UI 和图表分析 (⭐165) 🛡️QC:17 🔴 · `插件`
- [ysr666/dsh-vision-router](https://github.com/ysr666/dsh-vision-router) - 为纯文本 DSH Agent 提供内置免费视觉链路 (⭐998) 🛡️QC:52 🟡 · `插件`
- [Yts1919/dsh-vision-complete](https://github.com/Yts1919/dsh-vision-complete) - 多模态「眼睛和耳朵」插件：看图/OCR/物体检测/视频理解/语音转写/截图直读 (⭐42) 🛡️QC:25 🔴 · `插件`

<a id="web-ui"></a>

## 🖥️ Web UI 与界面

- [01Virex/dsh-status-rotator](https://github.com/01Virex/dsh-status-rotator) - 把 DSH Web 状态行换成 1063 条梗：打字机 + 炫彩渐变 + 弹幕 + 12 个主题词库包，设置页可视化编辑 (⭐77) 🛡️QC:78 🟢 · `插件`
- [Aisland-SJL/dsh-worktable](https://github.com/Aisland-SJL/dsh-worktable) - Agent 项目工作台：侧边栏应用抽屉 + 可停靠分屏工作区 + 实时监控所有项目的控制室 (⭐512) · `插件`
- [beacon-ai-labs/dsh-explore](https://github.com/beacon-ai-labs/dsh-explore) - 在对话中搜索互动作品，在 DSH 侧边栏试玩并起草带原作署名的改编提示词 (⭐1) · `插件`
- [buhuikongpan/dsh-pluginmanager](https://github.com/buhuikongpan/dsh-pluginmanager) - 面向 DSH 的分层插件管理器 (⭐9) 🛡️QC:61 🟡 · `插件`
- [ccch1mneyyy/dsh-TUI](https://github.com/ccch1mneyyy/dsh-TUI) - 官方公众号收录的 Claude Code 风 TUI 补位插件：鲸鱼顶栏/实时状态/流式思考/双击 Esc 回滚，npm 一键安装 (⭐6267) 🛡️QC:33 🟠 · `插件`
- [ccch1mneyyy/working-activity](https://github.com/ccch1mneyyy/working-activity) - 为 pi CLI 与 DSH 打造的生动工作行（statusline）扩展 (⭐653) 🛡️QC:28 🔴 · `插件`
- [Chaiyahang/dsh-scratchpad](https://github.com/Chaiyahang/dsh-scratchpad) - 提供宿主本地便签、标签、附件和 Markdown 待办，支持发送到对话及 Agent 读写工具；含软删除恢复、版本历史和快照备份，需 DSH 0.2.1-rc.2 起 (⭐3) · `插件`
- [dsh-plugin-collection/dsh-group-status](https://github.com/dsh-plugin-collection/dsh-group-status) - 为折叠的侧栏分组显示待审批、运行中和已完成会话的计数及悬停明细，通过替换 Web profile 的工作区侧栏组件实现 (⭐1) · `插件`
- [dsh-tui/dsh-tui](https://github.com/dsh-tui/dsh-tui) - 基于 pi-tui 构建的 Claude Code 风格 DSH 终端 UI，out-of-tree 插件包 (⭐31) · `插件`
- [FantasyStarry/dsh-todo-time-log](https://github.com/FantasyStarry/dsh-todo-time-log) - 记录待办的创建与完成时间，在表格、看板、甘特图和日历中查看，并提供智能体待办工具 (⭐2) · `插件`
- [Fishquito7/dsh-skill-mcp-panel](https://github.com/Fishquito7/dsh-skill-mcp-panel) - DSH Web UI 插件：Web 界面的 Skill 与 MCP 管理工具 (⭐117) · `复合项目`
- [fotlim/dsh-plugin-offline-reasoning-translator](https://github.com/fotlim/dsh-plugin-offline-reasoning-translator) - 在 DSH Web 界面把英文思考内容翻译成中文，首次需下载本地 ONNX 模型，支持术语表 (⭐0) · `插件`
- [francis-xavier-code/dsh-balance-plugin](https://github.com/francis-xavier-code/dsh-balance-plugin) - 提供余额监控与用量统计能力 (⭐56) 🛡️QC:61 🟡 · `插件`
- [GraySilver/dsh-evolve-modes](https://github.com/GraySilver/dsh-evolve-modes) - 让 Agent 的工作方式可组合、可审查、可持续改进：可组合任务控制 + 隔离的人工审查自进化 (⭐189) · `插件`
- [hsiangnianian/dsh-auto-continue](https://github.com/hsiangnianian/dsh-auto-continue) - 自动发送“继续”，恢复被中断的请求 (⭐69) 🛡️QC:72 🟢 · `插件`
- [huaguoxingkong/dsh-prompt-rewriter](https://github.com/huaguoxingkong/dsh-prompt-rewriter) - 用已配置模型改写输入框草稿，支持撤销与会话上下文参考，改写后仍可编辑再发送 (⭐210) · `插件`
- [huiliyi37/dsh-tianshu-tui](https://github.com/huiliyi37/dsh-tianshu-tui) - 官方 DeepSeek Harness 交互式终端 UI 插件：自研 ANSI 极简渲染核心、流式 Markdown 与实时状态 (⭐251) · `插件`
- [jame100101/dsh-terminal-ui](https://github.com/jame100101/dsh-terminal-ui) - 本地优先的 DSH 终端 UI，基于 TypeScript 与 React 19 构建 (⭐25) · `插件`
- [Jiyr0119/dsh-workspace-explorer](https://github.com/Jiyr0119/dsh-workspace-explorer) - 工作区文件资源管理器：右侧目录树面板，点击/拖拽文件引用进输入框，UI 对齐 DSH 原生风格 (⭐28) · `插件`
- [jryang1997/dsh-ascii-whales](https://github.com/jryang1997/dsh-ascii-whales) - 俯视海面风格对话背景：自定义文字与 ASCII 鲸鱼、玻璃效果和交互动画 (⭐1) · `插件`
- [jryang1997/dsh-hold-to-dictate](https://github.com/jryang1997/dsh-hold-to-dictate) - 输入框长按听写，复用官方语音输入模块的语音服务，松开后写入草稿且不会自动发送 (⭐2) · `插件`
- [Laplace-bit/dsh-smooth-stream](https://github.com/Laplace-bit/dsh-smooth-stream) - Web UI 流畅流式渲染与丝滑滚动插件 (⭐69) · `插件`
- [lehhair/dsh-diff-viewer](https://github.com/lehhair/dsh-diff-viewer) - DSH Web GUI PiUI 风格 diff 查看器：通过 ui-tool diff-card 链式槽位替换默认 DiffBlock（含 host 补丁） (⭐27) · `插件`
- [lhh010/dsh-paste-input](https://github.com/lhh010/dsh-paste-input) - DSH WebUI 文件输入增强：Ctrl+V 粘贴 + 拖拽 + 选择文件，发送时复制进会话工作区 (⭐9) 🛡️QC:39 🟠 · `插件`
- [liangmianya/dsh-synapse](https://github.com/liangmianya/dsh-synapse) - 可视化的非线性对话工作区：基于画布的会话探索与分支工作区 (⭐626) · `插件`
- [LX2000WASD/dsh-web-plugin-manager](https://github.com/LX2000WASD/dsh-web-plugin-manager) - Web UI 一键插件管理：查看、实时启停、安装/卸载、更新检测与依赖/冲突/兼容性健康检查，bundle 与非 bundle 全覆盖 (⭐67) · `插件`
- [magian1127/deepseek-harness-zh_pro](https://github.com/magian1127/deepseek-harness-zh_pro) - DSH 综合性中文增强插件：界面补全中文化、思考过程显示、会话归档/删除/多选管理、服务监控与模型请求中文化 (⭐26) · `插件`
- [MichengAI/dsh-codex-ui](https://github.com/MichengAI/dsh-codex-ui) - 为 DSH Web 提供 Codex 风格侧栏、工作区会话树、全局搜索与轮次导航 (⭐58) · `插件`
- [Moh114514/dsh-image-context-menu](https://github.com/Moh114514/dsh-image-context-menu) - 为 Codex 生成的图像添加打开、复制、插入输入框和下载原图等右键操作，依赖兼容版本的 dsh-codex-subscription 和 ChatGPT Plus 或 Pro (⭐0) · `插件`
- [Nagi-ovo/dsh-visualize](https://github.com/Nagi-ovo/dsh-visualize) - 通过 visualize 工具把模型生成的 HTML 片段显示为对话内沙箱交互卡片，支持图表、模拟器、页面模式和局部更新 (⭐336) · `插件`
- [nico-zhuang/dsh-nav-fold](https://github.com/nico-zhuang/dsh-nav-fold) - 折叠并排序全局侧栏图标，可开启工作区、活动、收藏三栏与键盘会话导航；上游核验 DSH 0.2.1-rc.5 和 0.2.2-rc.1 (⭐9) · `插件`
- [omdsh-dev/DSH-better-sidebar](https://github.com/omdsh-dev/DSH-better-sidebar) - 开放的侧边栏底座：支持三方扩展注册新侧边栏页面，内置文件渲染编辑/终端/Git/子代理页面 (⭐4747) 🛡️QC:51 🟡 · `插件`
- [Panther-w/dsh-inline-attachments](https://github.com/Panther-w/dsh-inline-attachments) - 在输入框中插入图片和文件标签，发送时按标签位置重排消息附件，支持预览及删除同步；依赖 DSH 输入框内部接口 (⭐0) · `插件`
- [pengyue-polaron/deepseek-harness-genui](https://github.com/pengyue-polaron/deepseek-harness-genui) - 任务专属 React 应用生成插件：Agent 为当前任务创建聚焦界面，并把用户选择/输入的状态带入下一轮对话 (⭐106) · `插件`
- [plolpl789/dsh-raw-html](https://github.com/plolpl789/dsh-raw-html) - VCP 视觉联觉协议插件：在 DSH 中渲染 Agent 的 HTML 输出 (⭐59) · `插件`
- [plolpl789/dsh-raw-html-v2](https://github.com/plolpl789/dsh-raw-html-v2) - VCP 视觉联觉协议插件 v2（官方 Slot API）：raw-HTML vcp-root 卡片、流式渲染、KaTeX/Mermaid/SVG 与内置字体 (⭐24) · `插件`
- [polunzh/dsh-pin](https://github.com/polunzh/dsh-pin) - 将工作区和侧栏插件面板置顶；工作区排序写回宿主，面板偏好保存在浏览器。依赖 DSH 内部 DOM，取消置顶时尝试恢复位置 (⭐0) · `插件`
- [rison114514/dsh-endfield-ui](https://github.com/rison114514/dsh-endfield-ui) - 终末地风格工业 UI 外壳（非官方粉丝主题）：dsh plugin --profile web add 一键安装 (⭐55) · `插件`
- [sanqi-normal/dsh-webui-market-plugin](https://github.com/sanqi-normal/dsh-webui-market-plugin) - 面向 DSH Web UI 的插件市场入口 (⭐102) 🛡️QC:61 🟡 · `插件`
- [SpookySandwich/dsh-plugin-smooth-stream](https://github.com/SpookySandwich/dsh-plugin-smooth-stream) - 将 Web 流式回复按段批量呈现，提供八种入场动画、平滑跟随和思考行摘要；设置保存在浏览器本地，可关闭恢复原生显示。1.6.8 声明适配 DSH 0.2.3-alpha.3，不支持脚本隔离，不额外调用模型 (⭐11) · `插件`
- [stallenlu/dsh-sticky-notes](https://github.com/stallenlu/dsh-sticky-notes) - 浏览器本地便签，提供拖动悬浮面板和侧栏页面，支持 Markdown 预览与粘贴图片 (⭐1) · `插件`
- [superltmajor-pixel/dsh-minimal-ui](https://github.com/superltmajor-pixel/dsh-minimal-ui) - 收紧 DSH Web 的侧栏和对话排版，隐藏闲置控件，并在输入工具栏显示生成速度、缓存命中率和上下文占用 (⭐2) · `插件`
- [Tasihi89/dsh-talk-map](https://github.com/Tasihi89/dsh-talk-map) - 可视化对话地图：会话以卡片呈现在白板上，拖拽排列、双击聊天、连线分叉注入上下文 (⭐80) · `插件`
- [TLEWA/dsh-sidebar-organizer](https://github.com/TLEWA/dsh-sidebar-organizer) - 长按拖动排序或收纳七个界面区域的控件，支持导入导出布局及在桌面端和 Web 界面之间同步（DSH ≥ 0.2.1-rc.3） (⭐1) · `插件`
- [william-jin-cmu/dsh-stickers](https://github.com/william-jin-cmu/dsh-stickers) - 支持双向发送与展示表情贴纸 (⭐23) 🛡️QC:66 🟡 · `插件`
- [xuanyuanzhifeng/dsh-plugin-agent-workflow](https://github.com/xuanyuanzhifeng/dsh-plugin-agent-workflow) - DSH Web UI 工作流标签页：按对话轮次展示模型请求、响应与工具调用的执行链路，含 Token 与缓存统计 (⭐133) · `插件`
- [YaoZhang0224/dsh-slash-menu](https://github.com/YaoZhang0224/dsh-slash-menu) - 输入框斜杠菜单与当前会话技能列表；v1.0.3 通过 Release 安装包安装，上游实测 DSH 0.2.2-rc.5；仅写入草稿，完整控制命令会替换原草稿 (⭐0) · `插件`
- [YEYEYEYESHIFU/dsh-result-only-view](https://github.com/YEYEYEYESHIFU/dsh-result-only-view) - 折叠思考与工具过程，突出最终回复，并支持展开过程痕迹和运行摘要 (⭐2) · `插件`
- [YEYEYEYESHIFU/dsh-session-hotkeys](https://github.com/YEYEYEYESHIFU/dsh-session-hotkeys) - 可自定义快捷键，用于切换、固定及管理会话，提供 Windows 和 macOS 预设（上游已验证 DSH 0.1.5-rc.2 与 0.2.0-rc.2） (⭐3) · `插件`
- [yyyyukari/dsh-plugin-workshop](https://github.com/yyyyukari/dsh-plugin-workshop) - Steam 创意工坊式 DSH Web UI 插件浏览器：零服务器、GitHub 驱动搜索、热度/飙升窗口、双语翻译与分级预检的一键安装/更新/卸载 (⭐25) · `插件`
- [zebbkira/dsh-browser-context](https://github.com/zebbkira/dsh-browser-context) - 在 DSH Desktop 侧栏浏览资料，将网页正文、企微选区、可访问的 B 站字幕或截图连同来源加入会话草稿，发送前可预览 (⭐0) · `插件`
- [zebbkira/dsh-skills-mcp-manager](https://github.com/zebbkira/dsh-skills-mcp-manager) - DSH Web GUI 的「技能与 MCP」管理卡片：在设置页的 Web UI 插件分组内于浏览器里管理技能与 MCP (⭐23) · `插件`
- [zmq6931/dsh-chat-font-zoom-ad](https://github.com/zmq6931/dsh-chat-font-zoom-ad) - 在 DSH Web 聊天输入栏添加 A−/A+ 字号控件，10–45 px 调整正文与草稿显示，扩展字号保存在本地浏览器；npm 安装 (⭐0) · `插件`

<a id="themes-appearance"></a>

## 🎨 主题与外观

- [10086ggqq/dsh_theme_terraria](https://github.com/10086ggqq/dsh_theme_terraria) - 泰拉瑞亚像素世界主题：把 DSH 变成像素风控制台，向导陪你写代码，真实对话、工具审批、难度切换，单文件零依赖 (⭐27) · `主题`
- [147228/dsh-xiaoyao-skins](https://github.com/147228/dsh-xiaoyao-skins) - 夕小瑶 × DSH Web 皮肤合集、安装器与社区创作工具链 (⭐24) 🛡️QC:33 🟠 · `主题`
- [chouxiaohuai/dsh-uiskin-theme](https://github.com/chouxiaohuai/dsh-uiskin-theme) - 海洋幻想「蓝玻璃」主题：海洋背景、玻璃气泡、海洋侧边栏、鲸鱼设置按钮与炫彩模型文字，静态 profile 一键安装 (⭐23) · `主题`
- [d-dev0101/open-sea-skin](https://github.com/d-dev0101/open-sea-skin) - WebGPU 海洋皮肤：DSH 专属 Chrome/Edge 扩展、静态安装器与原生集成 (⭐385) 🛡️QC:58 🟡 · `复合项目`
- [DaSea/dsh-card-theme](https://github.com/DaSea/dsh-card-theme) - 为 DSH Web 提供 Nord、Solarized、One Dark 三套配色，可调整明暗模式、卡片布局、壁纸和对话内容宽度 (⭐0) · `主题`
- [elysia395/dsh-wallpaper-engine](https://github.com/elysia395/dsh-wallpaper-engine) - 把本机 Wallpaper Engine 壁纸变成 DSH 网页界面背景：Video 动态播放、Web 以 iframe 加载、Scene 壁纸静态帧 (⭐4016) · `主题`
- [Eric782155/dsh-lilac-skin](https://github.com/Eric782155/dsh-lilac-skin) - 通过主题 token 层为 Web 界面叠加浅色和深色丁香紫配色，覆盖侧栏、输入框及轮次导航标记，停用时移除覆盖；需 DSH 0.2.2-rc.5 起，可从 GitHub 安装 (⭐0) · `主题`
- [Ewnscat-ya/dsh-client-ui-skin-denia](https://github.com/Ewnscat-ya/dsh-client-ui-skin-denia) - 鸣潮·达妮娅 (Denia) DSH Web GUI 皮肤「虚无之泡」：双形态亮/暗、侧边立绘、玻璃卡片与浮动泡泡粒子 (⭐32) · `主题`
- [FeatherHunter/dsh-opencode-palette](https://github.com/FeatherHunter/dsh-opencode-palette) - 为长时间编程准备的 38 款 opencode 护眼配色，一键换上 DSH (⭐23) · `主题`
- [ggbond2424648901/deep-whale-day-night-theme](https://github.com/ggbond2424648901/deep-whale-day-night-theme) - 完整 Deep Whale 昼夜主题 UI 包，含鲸鱼主视觉 (⭐107) 🛡️QC:66 🟡 · `主题`
- [HeiGeAi/deepseek-harness-skin](https://github.com/HeiGeAi/deepseek-harness-skin) - DSH 换肤系统：21 套内置皮肤 + 一张图生成整套配色的自定义皮肤，数据源驱动、保对比度推导、构建期校验可读性 (⭐51) · `主题`
- [Izunamori/dsh-oled-theme](https://github.com/Izunamori/dsh-oled-theme) - 将深色模式的聊天与侧栏表面改为纯黑及中性暗色，浅色模式不变；启用时保存深色偏好，可再切换 Light/System。通过本地 link 安装，版本门限为 DSH 0.2.2-rc.1 (⭐0) · `主题`
- [joesl3epy-cloud/dsh-hide-time](https://github.com/joesl3epy-cloud/dsh-hide-time) - 隐藏 macOS DSH 桌面端会话侧栏的相对时间，保留标题；以本地依赖安装 (⭐0) · `插件`
- [kingao294/dsh-skin](https://github.com/kingao294/dsh-skin) - 皮肤切换器 + 自定义壁纸 (⭐19) 🛡️QC:64 🟡 · `主题`
- [LAN-TINA-WS/dsh-gui-customization](https://github.com/LAN-TINA-WS/dsh-gui-customization) - DSH 时装工坊：主题配色/自定义背景/视频背景/可调氛围灯，中英双语 (⭐17) 🛡️QC:33 🟠 · `主题`
- [LaplaceYoung/dsh-qq2006](https://github.com/LaplaceYoung/dsh-qq2006) - QQ2006 怀旧皮肤：注册 qq2006 主题、镜像 body[data-ds-skin]、完整素材与全局皮肤表 (⭐27) 🛡️QC:67 🟡 · `主题`
- [nevertoday/dsh-theme-plugin](https://github.com/nevertoday/dsh-theme-plugin) - 中国传统色 DeepSeek Harness 主题包 (⭐21) 🛡️QC:72 🟢 · `主题`
- [niiang/dsh-kimino-theme](https://github.com/niiang/dsh-kimino-theme) - 《你的名字。》新海诚风格 DSH Web GUI 主题 (⭐31) · `主题`
- [NoNameLeGo/dsh-catppuccin-theme](https://github.com/NoNameLeGo/dsh-catppuccin-theme) - DSH Web GUI 的 Catppuccin 主题插件：Latte / Frappé / Macchiato / Mocha 一键切换，内置可开关的玻璃质感 (⭐32) · `主题`
- [oil-oil/dsh-theme](https://github.com/oil-oil/dsh-theme) - 实时主题编辑器：精选调色板与字体排印控制 (⭐40) 🛡️QC:66 🟡 · `主题`
- [RevolutionLA/dsh-dream-skin](https://github.com/RevolutionLA/dsh-dream-skin) - 换肤/壁纸/主题包插件：8 套 Mirage 主题、每用户强调色、主题包导入导出与收藏 (⭐296) 🛡️QC:67 🟡 · `主题`
- [Small-tailqwq/dsh-deep-whale](https://github.com/Small-tailqwq/dsh-deep-whale) - 适用于 DeepSeek Harness 的鲸鱼娘系列皮肤 (⭐1944) 🛡️QC:25 🔴 · `主题`
- [suzike/freestyle-dsh-theme](https://github.com/suzike/freestyle-dsh-theme) - OKLCH 主题提案 + 主题设计器，跨重启持久化 (⭐12) 🛡️QC:59 🟡 · `主题`
- [TheStreamCode/deepseek-harness-theme-abyssal-whale](https://github.com/TheStreamCode/deepseek-harness-theme-abyssal-whale) - 静态像素鲸主题，随 DSH 外观设置切换 OLED 纯黑或暖纸浅色；当前 npm 包面向 DSH 0.3.0-rc.4 (⭐4) · `主题`
- [Tommy00748/dsh-theme-cyberpunk2077](https://github.com/Tommy00748/dsh-theme-cyberpunk2077) - Cyberpunk 2077 / 夜之城主题：CRT 扫描线、Kiroshi 锁定、打字机特效 (⭐28) 🛡️QC:61 🟡 · `主题`
- [webkubor/dsh-bloom-theme](https://github.com/webkubor/dsh-bloom-theme) - 莫兰迪配色主题：OKLCH 色板、多种配色变体与明暗模式切换 (⭐31) · `主题`
- [WYH66666666/DSH-Transparent-UI-Plugin](https://github.com/WYH66666666/DSH-Transparent-UI-Plugin) - 高自由度玻璃质感主题：模糊度/磨砂度/背景自由调节，不改 DSH 源码 (⭐387) 🛡️QC:53 🟡 · `主题`
- [yannicksong0106/dsh-550c-boot](https://github.com/yannicksong0106/dsh-550c-boot) - 550C 主题启动动画与可跳过的交互片头，支持本地音频、身份卡定制和独立设置页 (⭐201) · `主题`
- [ymh0000123/dsh-theme-endfield](https://github.com/ymh0000123/dsh-theme-endfield) - 终末地官网风格的 DSH Web 主题：奶油纸底、墨黑文字、信号黄强调、全直角工业编辑风 (⭐72) · `主题`
- [yoli-mi/dsh-client-ui-custom](https://github.com/yoli-mi/dsh-client-ui-custom) - 可配置 DSH Web 界面插件：壁纸与磨砂玻璃主题、强调色、自定义快捷键、应用使用面板与历史条，零侵入式修改 (⭐27) · `主题`
- [YRN-playmaker/dsh-wallpaper_share](https://github.com/YRN-playmaker/dsh-wallpaper_share) - 壁纸引擎同步插件：挂在 DSH 上一键同步壁纸引擎各类动态场景壁纸，可设置应用启动项 (⭐30) · `主题`
- [yunxiiQwQ/dsh-maid-whale-webUI](https://github.com/yunxiiQwQ/dsh-maid-whale-webUI) - DSH Web UI 鲸鱼女仆主题 (⭐25) 🛡️QC:25 🔴 · `主题`

<a id="models-quota"></a>

## 💰 模型与额度

- [AleksRoyal/dsh-gigachat](https://github.com/AleksRoyal/dsh-gigachat) - 将 Cloud.ru Foundation Models 与 Sber GigaChat API 接为 DSH 模型提供商，支持流式回复、工具调用和模型发现；请求发往所配置的外部服务，需对应 API/授权密钥，按服务计费，GigaChat 可能需要额外受信 CA (⭐0) · `插件`
- [amlyczz/dsh-agy-link](https://github.com/amlyczz/dsh-agy-link) - Google Antigravity (agy CLI) 模型桥接插件：多账号智能池化、流式对话/思考/工具活动/用量，界面内 Google OAuth 登录 (⭐42) · `插件`
- [Axiaohungry/dsh-llm-workbuddy](https://github.com/Axiaohungry/dsh-llm-workbuddy) - 在 DSH 中使用 WorkBuddy API 作为 LLM 提供商（当公司只提供 WorkBuddy 积分时的选择） (⭐28) · `插件`
- [BeforeWave/dsh-with-chatgpt](https://github.com/BeforeWave/dsh-with-chatgpt) - 把 ChatGPT 的推理能力带到本地代码库：直接工作，或把大型任务委派给 DSH (⭐47) · `插件`
- [BullModel/dsh-plugin-bullmodel](https://github.com/BullModel/dsh-plugin-bullmodel) - 第三方 BullModel 网关 Provider（模型请求经 BullModel 转发，需已有余额的 BullModel API Key）及免 Key 公开比价与配置工具，支持 GitHub 安装 (⭐0) · `插件`
- [ClapEcho233/dsh-cli-provider](https://github.com/ClapEcho233/dsh-cli-provider) - 把本机已登录的 Codex CLI 与 Claude Code 接入 DSH：复用订阅登录态、无需 API Key，支持模型发现、推理强度设置与工具调用适配 (⭐42) · `插件`
- [ethan741205/dsh-strata-sync](https://github.com/ethan741205/dsh-strata-sync) - 在 DSH Desktop 中预览并同步 Strata Server 已加载模型的上下文、输出上限和压缩预算，应用前备份设置。需要已配置的 Strata Server (⭐2) · `插件`
- [feibi-mochi/deepseek-harness-wallet](https://github.com/feibi-mochi/deepseek-harness-wallet) - 余额监控、会话级花费与 Token 追踪 (⭐65) 🛡️QC:58 🟡 · `插件`
- [FishBottle7/opencode2dsh](https://github.com/FishBottle7/opencode2dsh) - 在 DSH 里直接使用 OpenCode Zen 免费模型：免费 LLM API，无需 API Key (⭐380) · `插件`
- [franksong2702/dsh-codex-connect](https://github.com/franksong2702/dsh-codex-connect) - ChatGPT OAuth 与 Codex 模型接入 (⭐89) 🛡️QC:68 🟡 · `插件`
- [Han-1413141/dsh-cost-meter](https://github.com/Han-1413141/dsh-cost-meter) - 会话成本计量插件：会话/每日花费、预算与历史记录 (⭐257) · `插件`
- [kenz1117/dsh-ui-usage-billing](https://github.com/kenz1117/dsh-ui-usage-billing) - DSH 用量计费仪表盘插件：侧边栏成本指标、从会话日志聚合真实用量、内置多提供商价目表 (⭐35) · `插件`
- [lninghaha/dsh-coding-subscription-oauth](https://github.com/lninghaha/dsh-coding-subscription-oauth) - 把 SuperGrok / Grok Build、ChatGPT Plus 等编程订阅通过 OAuth 接入 DSH (⭐23) · `插件`
- [Mars-Sea/dsh-commandcode-provider](https://github.com/Mars-Sea/dsh-commandcode-provider) - 非官方 Command Code LLM 提供商插件：实时模型目录、推理档位支持与 Models 页卡片，移植自 pi-commandcode-provider (⭐445) · `插件`
- [MeteorNOX/DeepSeek-Balance-Whale-Widget](https://github.com/MeteorNOX/DeepSeek-Balance-Whale-Widget) - 住在 DSH 界面右下角的小鲸鱼娘余额监视器：拖拽吸附、数字滚动动画，随界面自动启用 (⭐1811) · `插件`
- [MosCloud/dsh-provider-show](https://github.com/MosCloud/dsh-provider-show) - 在输入框模型信息旁显示供应商名称，对已有插件接管显示的供应商自动让位 (⭐0) · `插件`
- [pwkazn/dsh-model-reasoning-effort](https://github.com/pwkazn/dsh-model-reasoning-effort) - 在模型设置页为自定义 pi-ai 模型逐项或批量声明推理档位及发送值，保存到用户设置层。面向旧版补齐编辑和批量配置；不探测网关支持情况，可从 GitHub 安装 (⭐0) · `插件`
- [V1ki/dsh-plugin-subscriptions](https://github.com/V1ki/dsh-plugin-subscriptions) - 把 ChatGPT (Codex)、Claude、Grok (X Premium) 订阅直接当作 DSH 的 LLM 提供商：Web UI 内 OAuth 登录，无需 API Key (⭐534) · `插件`
- [WSL043/dsh-codex-subscription](https://github.com/WSL043/dsh-codex-subscription) - 把 ChatGPT / Codex 订阅直接接入 DSH：OAuth 登录、模型、搜索、额度与图片生成，无需 API Key 或 Codex CLI (⭐44) · `插件`
- [yjh051108/dsh-routing-suite](https://github.com/yjh051108/dsh-routing-suite) - 注入器 + 路由标准套件：先装运行时注入器，再装任务感知的推理模式路由器预设（实测优先路由与相变证据） (⭐6785) · `复合项目`
- [yxxbc/dsh-balance-plugin](https://github.com/yxxbc/dsh-balance-plugin) - DeepSeek 余额监控与用量统计（DSH Cordis 插件）：余额监控 · 官方充值入口 · 用量统计 · 三方插件管理 (⭐57) · `插件`

<a id="testing-qa"></a>

## 🧪 测试与质检

- [herdeny/dsh-qc](https://github.com/herdeny/dsh-qc) - DSH 插件质量检测 CLI，支持静态分析与动态验证 (⭐2) · `工具`
- [liangdabiao/dsh-plugin-developer-skill](https://github.com/liangdabiao/dsh-plugin-developer-skill) - 插件开发 Skill：指导 Agent 从 0 到 1 开发、构建、安装、测试 DSH 插件，附一个已通过 Web 界面实测的天气插件作整包参考 (⭐23) · `复合项目`
- [lijiaqi-AI-Product-Manager/dsh-agent-compare](https://github.com/lijiaqi-AI-Product-Manager/dsh-agent-compare) - 在 DSH 桌面版或 Web 主对话中并排比较 2–6 个回答、文件或可运行页面，支持盲选或公开比较，并在应用项目改动前预览差异。复用已配置的模型，可能产生费用。[界面图库与演示（含固定样例）](https://github.com/lijiaqi-AI-Product-Manager/dsh-agent-compare/blob/v4.0.0/docs/storefront-gallery.md) (⭐581) · `插件`
- [lijiaqi-AI-Product-Manager/dsh-bug-gps](https://github.com/lijiaqi-AI-Product-Manager/dsh-bug-gps) - 录制浏览器问题、固定预期，并以原代码对照复核修复。支持 Windows 上的 DSH 0.2.1-rc.5 headless/web (⭐1) · `插件`
- [oil-oil/build-deepseek-harness-plugin](https://github.com/oil-oil/build-deepseek-harness-plugin) - 面向已安装 DSH 插件的构建 Agent Skill：slots、Typert remotes 与凭据处理 (⭐39) · `Skill`
- [omdsh-dev/dsh-plugin-skills](https://github.com/omdsh-dev/dsh-plugin-skills) - 用于构建和测试 DSH 插件的 Agent Skills (⭐12) 🛡️QC:17 🔴 · `Skill`
- [oxbshw/watch-skill](https://github.com/oxbshw/watch-skill) - 将视频、音频和屏幕活动整理为带时间戳的可搜索证据，提供 MCP、CLI、REST 与 Web 入口 (⭐336) · `复合项目`
- [PerryLink/dsh-doublecheck](https://github.com/PerryLink/dsh-doublecheck) - 交付前双重校验纪律包：先拷问需求，再测试实现，最后自证交付 (⭐26) · `Skill`
- [SPYfighting/dsh-science-review](https://github.com/SPYfighting/dsh-science-review) - 在 DSH Web 0.2.2-rc.5 和 0.2.3-alpha.2 中核对回答、原文与工具记录，给出修正建议；审查会额外调用所选模型，费用按提供方计 (⭐0) · `插件`
- [suimi8/dsh-test-runner](https://github.com/suimi8/dsh-test-runner) - 提供 `test_run` 能力的结构化测试运行器 (⭐2) 🛡️QC:53 🟡 · `插件`
- [sunxin-ai/dsh-design-qa](https://github.com/sunxin-ai/dsh-design-qa) - 设计保真度质检：给纯文本模型一双眼睛，判断实现是否与设计稿一致（附基准与评测） (⭐36) · `插件`
- [vostride/agent-qa](https://github.com/vostride/agent-qa) - 开源自进化 QA 代理：自然语言写测试，自动捕获 Web/移动端回归，支持 DSH (⭐952) 🛡️QC:16 🔴 · `工具`
- [whyihaveyou/dsh-suite](https://github.com/whyihaveyou/dsh-suite) - 支持实时刷新的 DSH 插件目录 (⭐49) 🛡️QC:23 🔴 · `目录`
- [win4r/deepseek-harness-plugin-creator](https://github.com/win4r/deepseek-harness-plugin-creator) - 可复用的 Codex Skill：构建并校验 DeepSeek Harness 与 Cordis 插件 (⭐35) · `Skill`
- [zimodzh/dsh-plugin-dev-skills](https://github.com/zimodzh/dsh-plugin-dev-skills) - 开发 DSH 插件的 Agent Skill：覆盖插件/服务/事件/工具/LLM 适配器/打包安装标准，兼容 Claude Code、Codex、DSH 等 (⭐40) · `Skill`

<a id="examples-templates"></a>

## 📦 示例与模板

- [adpanru/cordis-mini](https://github.com/adpanru/cordis-mini) - 纯 Python 教学版插件框架：Context 服务、依赖拓扑、事件与中间件，内置模拟模型 (⭐30) · `框架`
- [bugmaker2/dsh-plugin-template](https://github.com/bugmaker2/dsh-plugin-template) - DeepSeek Harness 插件开发模板 (⭐108) 🛡️QC:66 🟡 · `模板`
- [omdsh-dev/plugin-template](https://github.com/omdsh-dev/plugin-template) - 基于 Turtle UI 官方仓库构建的插件模板 (⭐12) 🛡️QC:64 🟡 · `模板`
- [onezero-y/dsh-plugin-kit](https://github.com/onezero-y/dsh-plugin-kit) - 集成 Agent Skills 与可运行模板的插件开发套件 (⭐3) 🛡️QC:25 🔴 · `模板`
- [sunshine-lang/dsh-plugin-template](https://github.com/sunshine-lang/dsh-plugin-template) - 可直接发布的插件骨架，包含打包格式与工具注册示例 (⭐6) 🛡️QC:58 🟡 · `模板`

<a id="sessions-messages"></a>

## 💬 会话与消息

- [379385796-sys/dsh-ai-exporter](https://github.com/379385796-sys/dsh-ai-exporter) - 在 Windows DSH Desktop 按轮次导出当前或历史会话为 TXT、Markdown 或可搜索 PDF，PDF 需要本机 Edge 或 Chrome (⭐0) · `插件`
- [anionex/dsh-turn-rewind](https://github.com/anionex/dsh-turn-rewind) - 对话与代码状态回退插件，可重放历史回合 (⭐113) 🛡️QC:74 🟢 · `插件`
- [BearingSteel/dsh-inline-download](https://github.com/BearingSteel/dsh-inline-download) - 为 DSH Web 会话中的交付文件和已发送附件卡片添加下载按钮，通过浏览器保存原始文件 (⭐0) · `插件`
- [BillCx330/dsh-plugin-notify-sounds](https://github.com/BillCx330/dsh-plugin-notify-sounds) - 审批等待与任务完成提示音，支持系统通知、重复提醒、静音时段和音量设置 (⭐33) · `插件`
- [Chinesezjc/dsh-interconnect](https://github.com/Chinesezjc/dsh-interconnect) - DSH 跨实例消息/事件交接插件：interconnect 服务与工具，打通多个 DSH 实例 (⭐35) · `插件`
- [Edison-A-N/dsh-session-journal](https://github.com/Edison-A-N/dsh-session-journal) - 侧栏工作日志：按任务整理会话、展示阶段与待办并跳转回合；摘要复用会话模型，可能产生调用费用（DSH 0.2.2-alpha.2 起） (⭐0) · `插件`
- [hellodigua/dsh-emoji](https://github.com/hellodigua/dsh-emoji) - AI 回复自定义表情，支持 B 站、小红书、贴吧等多平台表情包 (⭐42) 🛡️QC:77 🟢 · `插件`
- [Herdeny/dsh-quickfind](https://github.com/Herdeny/dsh-quickfind) - 本地聊天历史搜索：会话内定位、全局标题与正文、拼音全拼与首字母、错字容错和离线 BGE 语义搜索；支持 macOS/Windows 桌面端及 Linux 本地 DSH Web，无需额外 API Key (⭐1) · `插件`
- [HongMing-Huang/dsh-file-upload](https://github.com/HongMing-Huang/dsh-file-upload) - 文件消息插件：Claude 风格拖拽/回形针上传、内容嗅探、MarkItDown 文档转 Markdown（含 JS 兜底）、文本内联与 read_document 工具 (⭐24) · `插件`
- [hoshF/dsh-md-export](https://github.com/hoshF/dsh-md-export) - 通过会话标题栏按钮或源码附带 CLI 将本地对话导出为 Markdown，默认不含思考和工具记录；支持保存对话框及下载回退，需 Node 22.15+，兼容 DSH 0.2.0-rc.2 至 0.2.2-rc.5，从 Git 仓库安装 (⭐0) · `插件`
- [leliu/dsh-sidechat-plus](https://github.com/leliu/dsh-sidechat-plus) - 引用侧聊消息、追溯分支来源并跟踪跨会话投递和回信；作者实测 macOS Desktop 0.3.0-rc.1，使用配置的模型，可能产生模型调用费用 (⭐0) · `插件`
- [lsz-asd/dsh-plugin-session-delete](https://github.com/lsz-asd/dsh-plugin-session-delete) - 从 UI 删除 DSH 会话：头部危险按钮 + 侧栏会话菜单项，风险确认对话框、先停止运行中的 Agent、列表原地刷新 (⭐31) · `插件`
- [MichengAI/dsh-btw](https://github.com/MichengAI/dsh-btw) - 在 DSH Web 和兼容桌面端用 /btw 或划词基于当前会话提问，答案默认留在独立气泡；可配置工具白名单，复用会话模型（可能产生调用费用），npm 安装，核对 v1.4.5 (⭐74) · `插件`
- [Nwflower/dsh-chat-import](https://github.com/Nwflower/dsh-chat-import) - 导入 14+ 外部 Agent 聊天记录（Claude Code、Codex、ChatGPT、Cursor、Gemini、DSH 等）为可续聊会话 (⭐268) · `插件`
- [radres/dsh-plugin-call-me](https://github.com/radres/dsh-plugin-call-me) - 向已配对手机打电话或发消息，口头回答转写后回到会话；需付费 /call-me 手机应用和托管服务，从 Git 安装（核对 v0.1.4） (⭐8) · `插件`
- [taxueseek/dsh-files](https://github.com/taxueseek/dsh-files) - 双面文件插件：会话隔离的文件上传（彩色 composer 卡片）+ read_document 工具（文本/PDF/DOCX/XLSX，内容嗅探与 LRU 缓存），原生图片直传视觉模型 (⭐33) · `插件`
- [Testiphi/dsh-stage-prose](https://github.com/Testiphi/dsh-stage-prose) - 长任务在连续静默步骤后提示模型播报进度，完成后自动折叠；npm 安装，上游验证 Web 0.3.0-rc.2，复用当前模型 (⭐0) · `插件`
- [THEWOLFWALKER/dsh-notifier](https://github.com/THEWOLFWALKER/dsh-notifier) - 统一通知推送插件：一个 notify() API，8 个渠道适配器（Telegram/钉钉/飞书/微信推送/Bark/Webhook 等），自动与手动双触发 (⭐88) · `插件`
- [Totoro-qaq/dsh-plugin-bridge](https://github.com/Totoro-qaq/dsh-plugin-bridge) - 跨预设会话迁移插件：固定结构交接保留状态、源模型意图与未解决图像，迁移前可预览 (⭐163) · `插件`
- [Walvez/dsh-codex-sync](https://github.com/Walvez/dsh-codex-sync) - OpenAI Codex 与 DSH 的双向桥接：聊天双向同步、Skills 实时挂载与 MCP 自动镜像 (⭐25) · `复合项目`

<a id="just-for-fun"></a>

## 🎮 趣味

- [Amakurai/dsh-liketavern](https://github.com/Amakurai/dsh-liketavern) - 把 dsh web 变成 SillyTavern 式角色扮演前端：角色卡/提示词预设/世界书/人设/BM25 长期记忆与楼层回滚，全挂宿主原生 slot 与 agent 运行时 (⭐229) · `插件`
- [cocofhu/anime-find](https://github.com/cocofhu/anime-find) - DSH 搜番插件：对话内多源搜索番剧，卡片展示 Bangumi 评分与详情，支持复制磁力 (⭐155) · `插件`
- [dhicoc/dsh-chinese-traditional-wisdom-skill](https://github.com/dhicoc/dsh-chinese-traditional-wisdom-skill) - 「玄枢」中华传统智慧技能包：八字/紫微/六爻/梅花/奇门/风水等本地确定性引擎 + 可视化 Dashboard (⭐30) · `Skill`
- [flizzywine/dsh-tavern](https://github.com/flizzywine/dsh-tavern) - 基于 DSH 的 SillyTavern 类文字游戏 Agent：候选项生成、对话式人物卡编辑、剧本模式与素材抽取 (⭐277) · `插件`
- [hewzhew/dsh-agent-rp](https://github.com/hewzhew/dsh-agent-rp) - SillyTavern 迁移与新一代 DSH Agent 角色扮演插件 (⭐211) · `插件`
- [lhh010/dsh-minigames](https://github.com/lhh010/dsh-minigames) - Web UI 右侧小游戏面板：18 款离线小游戏 (⭐27) 🛡️QC:63 🟡 · `插件`
- [Minglink/dsh-infinite-gen-2](https://github.com/Minglink/dsh-infinite-gen-2) - DeepSeek 专用「无限二代」插件：稳定化破甲提示词 (⭐1062) · `插件`
- [Minglink/dsh-infinite-gen-3](https://github.com/Minglink/dsh-infinite-gen-3) - DeepSeek 专用「无限三代」破甲插件：稳定化破甲提示词 (⭐1062) · `插件`
- [PC2005-cloud/dsh-pet](https://github.com/PC2005-cloud/dsh-pet) - 桌面宠物插件：透明动画、多宠物与自定义素材包，支持 DSH 会话状态联动和独立桌面窗口 (⭐4969) · `插件`
- [stallenlu/dsh-game-center](https://github.com/stallenlu/dsh-game-center) - 在 DSH Web 侧栏打开小游戏库，在同一面板玩俄罗斯方块和警察抓小偷 (⭐1) · `插件`
- [yanxuanm/dsh-mini-music-bar](https://github.com/yanxuanm/dsh-mini-music-bar) - macOS 上的 DSH Web 音乐控件：控制 Apple Music 或 Spotify 播放，支持悬浮同步歌词（联网查询 LRCLIB，需系统自动化权限） (⭐0) · `插件`
- [yejiming/MuseAI](https://github.com/yejiming/MuseAI) - 创建 AI 角色、进入故事世界：聊天、冒险、穿书，支持 DeepSeek Harness 插件 (⭐590) 🛡️QC:38 🟠 · `插件`
- [yyh-001/dsh-meme](https://github.com/yyh-001/dsh-meme) - 表情包插件：输入框选图、按情绪与关键词搜图、AI 学图和多图库管理，可通过 dsh-im 发送原生图片 (⭐455) · `插件`

<a id="mcp-integrations"></a>

## 🧩 MCP 与集成

- [988hj7tczd-oss/dsh-computer-use](https://github.com/988hj7tczd-oss/dsh-computer-use) - 跨平台 Computer Use 插件：隔离虚拟光标 + AX/UIA 可观测 + 截图视觉 + 12 个受防护工具的桌面自动化 (⭐26) · `插件`
- [A3Boy/dsh-web-tools](https://github.com/A3Boy/dsh-web-tools) - 多提供商 Web 搜索与抓取插件：8 个深度适配的提供商、SearchHints、弹性回退，原生支持 X / 小红书检索 (⭐24) · `插件`
- [abhishekgahlot2/pi-dsh](https://github.com/abhishekgahlot2/pi-dsh) - Pi 编码 Agent harness 与 DSH 打通：持久会话、因果历史与可回滚组件 (⭐23) · `框架`
- [agentrq/agentrq](https://github.com/agentrq/agentrq) - 人机协同的实时对话式任务管理器：自托管，移动/Web/桌面随时控制你的 Agent（ACP/MCP） (⭐1081) 🛡️QC:17 🔴 · `复合项目`
- [antibrow/dsh-antibrow](https://github.com/antibrow/dsh-antibrow) - 持久化浏览器身份与多配置管理，支持设备模拟、passkey 和代理出口 (⭐124) · `插件`
- [anysearch-team/anysearch-dsh](https://github.com/anysearch-team/anysearch-dsh) - AnySearch 网页搜索提供商与高级搜索工具，为 DSH 接入多源搜索 (⭐389) · `插件`
- [DDDMUC/dsh-free-search](https://github.com/DDDMUC/dsh-free-search) - 免费网页搜索提供商：DuckDuckGo 后端，无需 API Key (⭐136) · `插件`
- [duhu2000/dsh-mcp-connector](https://github.com/duhu2000/dsh-mcp-connector) - DSH MCP 连接器：连接服务器、跨活跃连接检索工具 (⭐22) · `插件`
- [EdgeTypE/dsh-better-deepseek](https://github.com/EdgeTypE/dsh-better-deepseek) - Better DeepSeek Chrome 扩展的 DSH 桥接插件：经 webServer 提供 HTTP 握手端点与会话级 SSE 事件流 (⭐28) · `插件`
- [hxlog/dsh-mcp-tools](https://github.com/hxlog/dsh-mcp-tools) - DSH 的 MCP 工具管理器：设置内添加 MCP 服务器、Postman 式请求头、连通性测试与逐工具开关 (⭐3) · `插件`
- [limuyang2/agent-team](https://github.com/limuyang2/agent-team) - 在 DSH 内组建多 Agent 团队：每位成员独立模型/技能/MCP 工具/上下文 + 共享工作区，支持 Leader 指派与独立会话 (⭐30) · `插件`
- [literaf/dsh-ai4scholar](https://github.com/literaf/dsh-ai4scholar) - AI4Scholar 科研插件：38 个原生学术工具，覆盖 Semantic Scholar 等学术检索 (⭐24) · `插件`
- [liustack/modsearch](https://github.com/liustack/modsearch) - DSH 网页搜索插件：全模式通用的搜索桥接能力 (⭐878) · `插件`
- [Lum1104/dsh-browser](https://github.com/Lum1104/dsh-browser) - Chrome 侧边栏扩展，让 DSH 无需视觉能力即可直接操控浏览器 (⭐539) 🛡️QC:28 🔴 · `集成`
- [miniLV/Plexus](https://github.com/miniLV/Plexus) - 一键同步 MCP / Skills / Rules 到 Claude Code、Codex、DSH、Cursor、Gemini CLI、Qwen Code 等 Agent 工具的本地配置控制台 (⭐28) · `工具`
- [Mr-potato-123/dsh-mcp](https://github.com/Mr-potato-123/dsh-mcp) - 把 dsh 变成 MCP 服务器：让 Claude Code / Codex 等更快、更强、更省钱 (⭐118) · `MCP`
- [mrpulor-gh/nuphus-mcp](https://github.com/mrpulor-gh/nuphus-mcp) - 桌面自动化 MCP 服务器：屏幕、窗口、键鼠与 Chrome 控制，任何 AI Agent 通用 (⭐281) · `MCP`
- [NanmiCoder/dsh-agent-teams](https://github.com/NanmiCoder/dsh-agent-teams) - AgentTeams 插件：为 DeepSeek Harness 组建与管理多 Agent 团队 (⭐2576) 🛡️QC:64 🟡 · `插件`
- [omdsh-dev/dsh-data-agent](https://github.com/omdsh-dev/dsh-data-agent) - 连接 DSH 与数据库，进行对话式数据分析并产出可执行的业务洞察 (⭐171) · `插件`
- [PerryLink/dsh-mcp-panel](https://github.com/PerryLink/dsh-mcp-panel) - 官方 DSH MCP 客户端管理控制台：/mcp 命令带健康诊断与流水线试调用 (⭐50) · `插件`
- [PKUfudawei/dsh-capability-menu](https://github.com/PKUfudawei/dsh-capability-menu) - 统一能力菜单：按 Exposed / Progressive / Blocked 三档管理 MCP 工具与技能的能力暴露级别与执行模式 (⭐84) · `插件`
- [Tabbit-Browser/dsh-tabbit](https://github.com/Tabbit-Browser/dsh-tabbit) - Tabbit 浏览器插件：让 DSH 通过 Tabbit 浏览器自动化操控网页 (⭐92) · `插件`
- [toolclub/dsh-agent-team-gui](https://github.com/toolclub/dsh-agent-team-gui) - 持久化多模型工作流团队：动态主导规划、有界 DAG、每 Agent 独立模型/工具，附 Run Center 与 Token 洞察 (⭐162) · `插件`
- [Utopia-V/mixagents](https://github.com/Utopia-V/mixagents) - Harness 原生 Agent 组件：为 Codex 与 Pi 提供 DeepSeek V4 Flash 子代理与 V4 Pro 的 DSH Minimal 模拟 (⭐177) · `集成`
- [Vncntvx/dsh-zotero](https://github.com/Vncntvx/dsh-zotero) - 本地 Zotero 文献插件：对话检索与阅读 PDF、引用导出和文献轨迹面板，连接 Zotero 桌面端本地 API (⭐53) · `插件`
- [weijiafu14/pi2dsh](https://github.com/weijiafu14/pi2dsh) - 打通 Pi 与 DSH 生态：一套 Pi Host ABI 即可把 Pi 扩展原样跑成原生 DSH 插件 (⭐217) · `插件`
- [wowyuarm/dsh-agent-team](https://github.com/wowyuarm/dsh-agent-team) - 给 DSH 一支持久化的 Agent 团队：成员身份长期保存 (⭐25) · `插件`
- [wp-a/nature-academic-search](https://github.com/wp-a/nature-academic-search) - 学术论文检索 Skill + MCP：面向中文科研用户，跨 CrossRef/PubMed/arXiv/OpenAlex/Europe PMC 检索去重，支持 MeSH、引用核验与引文图谱 (⭐196) · `复合项目`
- [wxkingstar/SpecFusion](https://github.com/wxkingstar/SpecFusion) - 面向中文开放平台的 API 文档检索，提供 DSH、Claude Code、Codex 等 Agent 的 Skill 与 MCP 接入 (⭐58) · `复合项目`
- [ZSeven-W/dsh-android](https://github.com/ZSeven-W/dsh-android) - 对话内接入实时 Android 模拟器与 USB 设备：构建、运行并驱动设备 UI（与 dsh-ios 同系列） (⭐129) · `插件`
- [ZSeven-W/dsh-crew](https://github.com/ZSeven-W/dsh-crew) - 从 Claude Code / Codex 向 DSH Agent 派发任务，原生子代理进度汇报 (⭐134) 🛡️QC:54 🟡 · `插件`
- [ZSeven-W/dsh-ios](https://github.com/ZSeven-W/dsh-ios) - 对话内接入实时 iOS 模拟器与 USB 连接的 iPhone：22 个 Agent 工具，可启动、构建、按无障碍标识驱动 UI 与 OCR 文本操作 (⭐257) · `插件`

<a id="memory-context"></a>

## 🧠 记忆与上下文

- [398894496-arch/DSH-KRouter](https://github.com/398894496-arch/DSH-KRouter) - 编码 Agent 的第二大脑：每日收尾沉淀进 Obsidian，次日即查；支持 Cursor / Codex / Claude Code / DeepSeek Harness (⭐37) · `插件`
- [adoresever/graph-memory](https://github.com/adoresever/graph-memory) - 从对话提取结构化知识图谱，压缩上下文并跨会话复用经验 (⭐587) 🛡️QC:33 🟠 · `插件`
- [aik358/dsh-auto-memory](https://github.com/aik358/dsh-auto-memory) - 三层自动记忆（用户级/项目笔记/每日日志）自动注入与检索 (⭐49) 🛡️QC:61 🟡 · `插件`
- [bowenliang123/dsh-context](https://github.com/bowenliang123/dsh-context) - 一站式上下文可视化与管理：Context 面板/浏览器/命令，透视上下文组成、演进、压缩与剪枝 (⭐3879) 🛡️QC:59 🟡 · `插件`
- [csyangwen/dsh-memory-evolve](https://github.com/csyangwen/dsh-memory-evolve) - 跨会话长期记忆 + 后台自我进化，五轨记忆 · git 分版本 (⭐286) 🛡️QC:31 🟠 · `插件`
- [diqierjia/StrataGate-AgentMemory](https://github.com/diqierjia/StrataGate-AgentMemory) - 本地优先的 DSH 跨会话长期记忆：自动捕获、Event/Element 卡片、证据门控召回与来源溯源 (⭐39) · `插件`
- [FuRongJun-1999/dsh-memory](https://github.com/FuRongJun-1999/dsh-memory) - 白箱 AGI 架构探索：元认知、持续学习、世界模型、自我改进，零 LLM 白箱管线与可审计信任护栏 (⭐136) · `插件`
- [mnemon-dev/mnemon](https://github.com/mnemon-dev/mnemon) - LLM 监督的持久记忆：图召回 + 跨会话知识，单二进制，兼容 DSH 与任意 Agent 运行时 (⭐530) 🛡️QC:38 🟠 · `工具`
- [modusensus/dsh-mneme](https://github.com/modusensus/dsh-mneme) - 持久化、自动整合的记忆插件 (⭐85) 🛡️QC:17 🔴 · `插件`
- [OakcoderX/solopup-memory](https://github.com/OakcoderX/solopup-memory) - DSH 跨会话项目文字记忆：现行约定、例外及原话来源；默认自动抽取与闲置复核使用宿主模型（可能消耗额度），受限更正自动应用，可关闭 (⭐3) · `插件`
- [omdsh-dev/dsh-mnemon](https://github.com/omdsh-dev/dsh-mnemon) - 跨 Agent、本地优先的持久记忆插件 (⭐341) 🛡️QC:59 🟡 · `插件`
- [PerryLink/dsh-memento](https://github.com/PerryLink/dsh-memento) - 有界、分层、审批门控、可审计的跨会话记忆 (⭐97) 🛡️QC:70 🟢 · `插件`
- [Phant0Meow/dsh-meow-memory](https://github.com/Phant0Meow/dsh-meow-memory) - 跨会话记忆插件：七层 SQLite 记忆库（灵魂/用户/项目/事实/课程/话题/规则）+ BM25 检索 (⭐337) · `插件`
- [Qinling-Melon-Farmers/dsh-memoir](https://github.com/Qinling-Melon-Farmers/dsh-memoir) - DSH 本地优先跨会话项目记忆：零内置运行时依赖、有界 Hot Memory、BM25 召回/缓存、来源溯源与双语 Web GUI (⭐24) · `插件`
- [quqxui/dsh-memgas](https://github.com/quqxui/dsh-memgas) - 长期记忆插件：四通道检索融合 + 记忆演化闭环，记忆构建与检索方法来自 ICLR 2026 论文 MemGAS (⭐23) · `插件`
- [seriousz158/dsh-memory](https://github.com/seriousz158/dsh-memory) - 本地 Git 长期记忆插件：记忆存于本地 Git 仓库，设置页双确认清除，含空闲会话同步器与路径安全防护 (⭐184) · `插件`
- [shiyan688/dsh-attune](https://github.com/shiyan688/dsh-attune) - 调用 DSH 已配置的模型生成情境小测试，将答题结果整理为可编辑、可删除的偏好，用户确认后才用于后续模型请求 (⭐1) · `插件`
- [syncable-dev/memtrace-public](https://github.com/syncable-dev/memtrace-public) - 代码库结构化记忆：双时态知识图谱，MCP 原生、零 LLM 调用，毫秒级查询 (⭐454) 🛡️QC:25 🔴 · `MCP`
- [Tranquillitatis-Lab/dsh-live-compact](https://github.com/Tranquillitatis-Lab/dsh-live-compact) - 在轮次结束时就地压缩选中的长工具输出，并保留本地原文备份。适用于 Web 和 headless，替换默认压缩组件 (⭐142) · `插件`
- [Tyan66666/billion-context-dsh](https://github.com/Tyan66666/billion-context-dsh) - 模型驱动的上下文管理（Active Context Pruning / ACP）：由模型决定何时压缩什么，为 DSH 撑起超大上下文 (⭐75) · `插件`
- [WilliamShi666/dsh-context-compression-selector](https://github.com/WilliamShi666/dsh-context-compression-selector) - 可切换的多种工具结果剪枝与上下文压缩策略 (⭐23) · `插件`
- [xyzOvO/dsh-wiki-notes](https://github.com/xyzOvO/dsh-wiki-notes) - 检索本地 Markdown 笔记并返回命中小节与出处，需配置笔记目录；扩展的证据核验工具需外部 Python 网关 (⭐1) · `插件`
- [zilliztech/memsearch](https://github.com/zilliztech/memsearch) - 面向所有 AI Agent（Claude Code / Codex / DSH 等）的持久统一记忆层，基于 Markdown 与 Milvus (⭐2503) · `工具`
- [ZSeven-W/dsh-noema](https://github.com/ZSeven-W/dsh-noema) - Noema 长期记忆插件：持久、可检视的 Agent 记忆，带召回工具与设置页 (⭐126) 🛡️QC:64 🟡 · `插件`

<a id="security-audit"></a>

## 🔒 安全与审计

- [jkrandom-sudo/dsh-plugin-audit](https://github.com/jkrandom-sudo/dsh-plugin-audit) - 插件静态权限审计 (⭐5) 🛡️QC:51 🟡 · `插件`
- [KongFangXun/sofagent](https://github.com/KongFangXun/sofagent) - 面向交付的 Agent 扩展：git-diff 审计、快照回滚、规则注入与自进化，提供 DSH 插件及 MCP (⭐41) · `插件`
- [lire1131/dsh-undo-savepoint](https://github.com/lire1131/dsh-undo-savepoint) - DSH 崩溃救援插件：撤销配置与插件代码改动、密钥安全快照、一键 SAFE MODE；DSH 无法启动时也有离线 CLI/GUI (⭐147) · `插件`
- [micromilo/upstream-radar](https://github.com/micromilo/upstream-radar) - DSH 插件安全与依赖监控 (⭐12) 🛡️QC:41 🟠 · `插件`
- [nanshan1995/dsh-plugin-market](https://github.com/nanshan1995/dsh-plugin-market) - 插件市场：安装前静态安全审计闸门 (⭐3) 🛡️QC:55 🟡 · `插件`
- [PerryLink/dsh-permission-rules](https://github.com/PerryLink/dsh-permission-rules) - Claude Code 风格声明式权限规则：有序 allow/deny/ask + 工具/参数/路径匹配，会话日志审计与热重载 (⭐113) · `插件`
- [souvc/dsh-privacy](https://github.com/souvc/dsh-privacy) - 截图或录屏前遮挡 DSH 侧栏的工作区名称、路径和插件页的插件名，关闭后恢复；只改显示，不会遮挡聊天正文，更新检查访问 GitHub（Git 安装，核对 v0.3.1） (⭐3) · `插件`
- [xiajiajun516/dsh-config-manager](https://github.com/xiajiajun516/dsh-config-manager) - DSH 备份与恢复插件：导出/导入/迁移/同步完整配置、插件、MCP 服务器、技能与工作区，一键迁移到新机器 (⭐277) · `插件`
- [Zhenyu98/dsh-context-doctor](https://github.com/Zhenyu98/dsh-context-doctor) - DSH 上下文注入审计插件：统计 AGENTS.md 指令链/技能目录/工具 schema 的 token 成本，检测重复与冲突；Web UI 圆环面板 + context_audit 工具 (⭐28) · `插件`
- [ZSeven-W/dsh-harbor](https://github.com/ZSeven-W/dsh-harbor) - 已安装插件能力清单：源码定位、声明与检测结果比对、跨配置版本差异和变更快照，并提供升级预检 (⭐29) · `插件`

<a id="desktop-clients"></a>

## 💻 桌面与客户端

- [Astro-Han/pawwork](https://github.com/Astro-Han/pawwork) - 免费开源桌面 AI Agent（macOS/Windows）：基于 DeepSeek Harness 构建，内置免费模型、免 API Key 免终端，支持 Office 文件、联网搜索与定时自动化 (⭐111) · `客户端`
- [bruc3van/dsh-desktop](https://github.com/bruc3van/dsh-desktop) - 开源 DSH 桌面客户端，集成 Web UI、常驻托盘、通知与插件市场 (⭐76) · `客户端`
- [ChisaAlter/Deepseek-Harness-Desktop](https://github.com/ChisaAlter/Deepseek-Harness-Desktop) - DSH 桌面端：支持主题与背景图等多种个性化配置的 Electron 外壳 (⭐150) · `客户端`
- [Clarklevis1995/dsh-mobile](https://github.com/Clarklevis1995/dsh-mobile) - 原生 iOS 客户端，通过移动网关连接 DSH 工作区、会话与 Agent 执行轨迹 (⭐695) · `客户端`
- [dataelement/dsh-desktop](https://github.com/dataelement/dsh-desktop) - DSHDesktop：DeepSeek Harness 桌面版 (⭐17016) · `客户端`
- [dclichang2022/dsh-green-meter](https://github.com/dclichang2022/dsh-green-meter) - 能耗与碳排控制台：测量本地 GPU 推理，估算云端 API 调用并提示浪费行为 (⭐101) · `客户端`
- [deepcode-lab/deepseek-harness-mobile](https://github.com/deepcode-lab/deepseek-harness-mobile) - DSH 安卓外壳：内置 Termux 运行时快照，手机上开箱运行 (⭐23) · `客户端`
- [DSH-APP/DSHA](https://github.com/DSH-APP/DSHA) - 安卓启动器：内置 proot+Ubuntu，免 ROOT 免 Termux 一键运行 DeepSeek Harness (⭐452) 🛡️QC:25 🔴 · `客户端`
- [DSH-EAC/DSH-Desktop-EAC](https://github.com/DSH-EAC/DSH-Desktop-EAC) - DSH Windows/Linux 桌面客户端：内置 Node.js 与完整 dsh CLI 内核，一键启动，10 款内置 UI 主题 (⭐1649) 🛡️QC:0 🔴 · `客户端`
- [dsh-tauri-desk/deepseek-harness-desktop](https://github.com/dsh-tauri-desk/deepseek-harness-desktop) - DeepSeek Harness Tauri 桌面版：仅 5MB 安装包、零环境配置、预置插件，支持 Windows/macOS/Linux (⭐1735) 🛡️QC:38 🟠 · `客户端`
- [FlashingChen/dsh-desktop-hub](https://github.com/FlashingChen/dsh-desktop-hub) - DSH Desktop Hub 桌面管理控制台（Electron + TypeScript）：多 Tab 管理 Harness / Plugin / MCP / Skills，双击即用 (⭐56) · `客户端`
- [flymysql/dsh-remote](https://github.com/flymysql/dsh-remote) - DSH 的 SSH 远程工作区：多主机项目并行、文件浏览与编辑、递归搜索、终端、Git 差异，以及 Agent 远程编辑、构建与测试，可选 IDE 布局。默认发送可关闭的使用统计 (⭐289) · `插件`
- [KyoMio/dsh-zen-remote](https://github.com/KyoMio/dsh-zen-remote) - DeepSeek Harness 远程访问插件：配对的 Web/PWA 设备可见主机全部会话；桌面配对仅限已共享会话，受信任的桌面设备可以主机系统用户身份访问终端和文件；端到端加密仅覆盖 peer 节点间会话流量，不适用于 Web/PWA 等访问模式；托管网关可选、亦可自建；详见[配对权限](https://github.com/KyoMio/dsh-zen-remote/blob/v3.1.2/docs/remote-access.en.md#security-boundary)与[安装说明](https://github.com/KyoMio/dsh-zen-remote/blob/v3.1.2/README.md#1-install) (⭐43) · `插件`
- [lencx/Minke](https://github.com/lencx/Minke) - 🐳 DeepSeek Harness 桌面客户端 (⭐622) 🛡️QC:28 🔴 · `客户端`
- [liguobao/ds-harness-remote](https://github.com/liguobao/ds-harness-remote) - 基于 DSH 插件机制的多端远程访问方案：桌面端与 Android 端安全连接并操作远程 Harness (⭐995) · `客户端`
- [liguobao/dsh-desktop](https://github.com/liguobao/dsh-desktop) - 独立开源 DSH 桌面包装器：本地启动官方 Web UI，并以加固的 Electron 窗口加载，支持 Linux/macOS/Windows (⭐28) · `客户端`
- [Nexus-Aethra/DSHBox](https://github.com/Nexus-Aethra/DSHBox) - 本地 DSH 容器化管理桌面：隔离运行多个 DSH 版本、内嵌 WebView、一键导入插件/技能，队列化安装带实时日志 (⭐30) · `客户端`
- [ningbainb/deepseek-harness-desktop](https://github.com/ningbainb/deepseek-harness-desktop) - Windows 桌面客户端：零配置安装，内置 Codex/插件/技能/SSH 远程访问与 11 款皮肤 (⭐882) 🛡️QC:11 🔴 · `客户端`
- [omdsh-dev/dsh-genui](https://github.com/omdsh-dev/dsh-genui) - GenUI：交互式 UI 组件渲染 (⭐822) 🛡️QC:52 🟡 · `插件`
- [op7418/pilot-harness](https://github.com/op7418/pilot-harness) - CodePilot 风格桌面客户端与插件套件：为 DeepSeek Harness 打造，支持 macOS/Windows/Linux (⭐270) · `客户端`
- [QCYTSN/dsh-dafeiyu](https://github.com/QCYTSN/dsh-dafeiyu) - 桌面原生大鱼（BigFish）陪伴应用：实时显示 Agent 状态，Windows 置顶常驻 (⭐301) · `客户端`
- [sagirimo/BioDSH](https://github.com/sagirimo/BioDSH) - 面向临床医生与湿实验科学家的生物信息学 Agent 桌面端：基于 DSH 构建，一键安装包、技能商店与离线模式 (⭐31) · `客户端`
- [See-Sol-Lab/DeepSeekGUI](https://github.com/See-Sol-Lab/DeepSeekGUI) - DeepSeek Harness Windows 桌面客户端：V1 封装官方 Web UI，V2 独立工作台开发中 (⭐27) · `客户端`
- [vibeinging/dsh-desktop](https://github.com/vibeinging/dsh-desktop) - 本地 AI 桌面工作空间：DSH 会话、项目、文件、联网研究、插件与 Office 文档 (⭐485) 🛡️QC:18 🔴 · `客户端`
- [WEP-56/DSH-Launcher](https://github.com/WEP-56/DSH-Launcher) - webui 内嵌式启动器：包管理/配置管理/插件管理，兼容所有 webui 强化插件 (⭐31) 🛡️QC:33 🟠 · `工具`
- [whitelonng/dshcode](https://github.com/whitelonng/dshcode) - 社区桌面伴侣：macOS/Windows 一键启动的 Electron 应用 (⭐712) · `客户端`

<a id="platforms-channels"></a>

## 🌐 平台与渠道

- [AdamPlatin123/dsh-plugin-radar](https://github.com/AdamPlatin123/dsh-plugin-radar) - 开源 DSH 插件生态雷达：自动发现 15900+ 候选、k8s 运行级实测 10000+、15 分钟快照管线，插件目录为自动生成产物 (⭐1488) · `目录`
- [AnkoCD/dsh-server-deployment](https://github.com/AnkoCD/dsh-server-deployment) - DSH 多用户服务器部署：登录门户 / 每用户独立实例与 OS 级隔离 / 独立 API Key / 交付文件抽屉 (⭐25) · `工具`
- [AwesomeHou/dsh-plugin-marketplace](https://github.com/AwesomeHou/dsh-plugin-marketplace) - DSH 插件市场：实时同步 GitHub dsh-plugin topic（1800+ 仓库）为可搜索、可翻页的设置页，一键安装并内置 market_search / market_install 工具 (⭐27) · `插件`
- [bradeGithub/DSH-Plugins-Marketplace](https://github.com/bradeGithub/DSH-Plugins-Marketplace) - DSH 插件市场：在 Web GUI 中一键浏览、安装与更新 GitHub 插件 (⭐196) · `插件`
- [dsh-market/dsh-market](https://github.com/dsh-market/dsh-market) - DSH 内置可视化插件市场：浏览、搜索、一键安装 (⭐9785) 🛡️QC:64 🟡 · `插件`
- [imsai-sh/awesome-deepseek-harness-plugins](https://github.com/imsai-sh/awesome-deepseek-harness-plugins) - DSH 插件商店与市场聚合：收录 11,000+ 插件并提供检索 (⭐337) · `目录`
- [LivXue/dsh-plugin-shop](https://github.com/LivXue/dsh-plugin-shop) - DSH 插件市场，提供持续更新的插件发现与安装入口 (⭐661) · `插件`
- [Nagi-ovo/dsh-find-plugins](https://github.com/Nagi-ovo/dsh-find-plugins) - 帮 DSH 搜索、安装并验证 GitHub 插件的 Skill (⭐160) · `Skill`
- [pax-beehive/dsh-hub-cli](https://github.com/pax-beehive/dsh-hub-cli) - DSH Plugin Hub 开源 CLI：schema、解析器与 DSH agent 工具，打通插件中心 (⭐235) · `工具`
- [PGZXB/dsh-feishu](https://github.com/PGZXB/dsh-feishu) - DeepSeek Harness 的飞书 UI：面板驱动控制台，斜杠命令变卡片按钮、卡内审批与提问、流式卡片，扫码一键配置 (⭐26) · `插件`
- [runzhliu/deepseek-harness-docker](https://github.com/runzhliu/deepseek-harness-docker) - 社区 Docker/Kubernetes 打包：加固镜像、Compose 栈、Helm Chart、Web UI 与 headless CLI 一键部署 (⭐65) · `工具`
- [techysy/deepseek-harness-fnos](https://github.com/techysy/deepseek-harness-fnos) - DeepSeek Harness fnOS 应用：NAS 本地常驻服务，一键部署官方 Agent 浏览器 UI (⭐30) · `工具`
- [Tencent/skillhub](https://github.com/Tencent/skillhub) - 腾讯 SkillHub 开放 API 文档、示例与 DSH 插件 (⭐26) · `复合项目`
- [walkinglabs/awesome-deepseek-harness-plugins](https://github.com/walkinglabs/awesome-deepseek-harness-plugins) - 经过验证的 DeepSeek Harness 插件双语目录 (⭐20) 🛡️QC:25 🔴 · `目录`

<a id="ecosystem"></a>

## 🌱 生态项目 / Ecosystem


配套工具、教程、发行版与其他生态资源，不计入主目录数量和 QC 覆盖率；复合项目的插件入口以上游说明为准。

- [abworks-dev/dsh-plugin-ui-conventions](https://github.com/abworks-dev/dsh-plugin-ui-conventions) - 非官方插件 UI 协作约定：共享侧栏入口的尺寸、容量和共存规则，附参考实现、只读审计脚本及迁移 Skill；部分章节仍为草案 (⭐0) · `资源`
- [anywhere-labs/dsh-desktop](https://github.com/anywhere-labs/dsh-desktop) - 为 DSH 插件生态打造的现代化桌面端解决方案 (⭐34112) · `客户端`
- [cocode-agency/cocode](https://github.com/cocode-agency/cocode) - 开箱即用的 DeepSeek Harness 发行版：DSH 桌面 GUI、终端 TUI 与 Harness 集成 (⭐152) · `客户端`
- [crafter-station/petdex](https://github.com/crafter-station/petdex) - Codex、Claude Code、DSH 等平台的动画宠物画廊 (⭐3842) · `资源`
- [devin-axis/ipollowork](https://github.com/devin-axis/ipollowork) - 集成自进化 Agent 运行时的下一代 AI 工作空间 (⭐7316) · `框架`
- [Electricitysheep/dsh-handbook](https://github.com/Electricitysheep/dsh-handbook) - DeepSeek Harness 从 0 到 1 深度手册：安装/插件开发/性能调优/实测案例（中英双语） (⭐692) · `资源`
- [esengine/DeepSeek-Reasonix](https://github.com/esengine/DeepSeek-Reasonix) - DeepSeek 原生终端 AI 编程代理，围绕前缀缓存稳定性设计，支持 DSH (⭐36005) · `框架`
- [firstintent/ccteam](https://github.com/firstintent/ccteam) - 多 Agent 编排：把 Claude Code / Codex / Grok / Kimi / DeepSeek Harness 组成一个团队，任意会话派发与回收任务 (⭐418) · `框架`
- [haohao-end/openagent](https://github.com/haohao-end/openagent) - 融合 OpenAI Deep Research 与 Dify 的一体化平台 (⭐788) · `框架`
- [HarnessRouter/harnessrouter](https://github.com/HarnessRouter/harnessrouter) - HarnessRouter 社区版：自托管、Apache-2.0 的统一 Harness 接口，一套 API 跑 Codex / Claude Code / Hermes / PI / DSH，实现 Unified Harness Protocol (⭐650) · `框架`
- [HenryZ838978/deepseek-harness](https://github.com/HenryZ838978/deepseek-harness) - 协议层验证 harness：Python witness stack 后验验证 + dsh doctor --node 探针，让协议保持诚实 (⭐47) · `框架`
- [hikariming/dshfind](https://github.com/hikariming/dshfind) - DSH 原理学习、插件市场与最佳实践：由浅入深理解 Harness 与插件生态 (⭐340) · `资源`
- [Hmbown/CodeWhale](https://github.com/Hmbown/CodeWhale) - 开源社区驱动的 Agent Harness，原生支持 DeepSeek Harness（DSH） (⭐40828) · `框架`
- [huangruiteng/loopx](https://github.com/huangruiteng/loopx) - Long-horizon Agent 控制平面：跨 Codex、Claude Code、dsh 等 Harness 提供持久状态、目标门控、治理与恢复，含 dsh goal-mode 适配器 (⭐5385) · `框架`
- [huiliyi37/Tianshu-harness](https://github.com/huiliyi37/Tianshu-harness) - 面向 DeepSeek 的终端与 GUI 编程 Agent，提供缓存优化、长期记忆和任务运行时 (⭐683) · `框架`
- [MemTensor/MemOS](https://github.com/MemTensor/MemOS) - 可自进化的 Agent 记忆系统，支持混合检索、跨任务复用与 DSH 本地及云端集成 (⭐12195) · `框架`
- [Nagi-ovo/voyager](https://github.com/Nagi-ovo/voyager) - Gemini / AI Studio / Claude / ChatGPT 增强套件 + 通用 Web UI 提示词管理器，DeepSeek Harness 同样适用 (⭐19647) · `工具`
- [nexu-io/open-design](https://github.com/nexu-io/open-design) - 开源 Claude Design 替代方案，提供 DSH 设计能力 (⭐104972) · `工具`
- [paean-ai/deeptide](https://github.com/paean-ai/deeptide) - 为 DeepSeek 打造的 Swift 原生 macOS 编程代理，支持 DSH 插件 (⭐1085) · `客户端`
- [PM-Shawn/Abu-Cowork](https://github.com/PM-Shawn/Abu-Cowork) - 开源 Claude Cowork 替代：本地优先 AI Agent 桌面应用，多模型、自进化技能，集成 DeepSeek Harness (⭐334) · `客户端`
- [ruvnet/ruflo](https://github.com/ruvnet/ruflo) - 原版 Agent meta-harness：多智能体 swarm 部署、自适应记忆与自学习、RAG 集成，原生支持 Claude Code / Codex / Hermes 等并集成 DSH 插件 (⭐80216) · `框架`
- [sandbaseai/deepseek-harness-handbook](https://github.com/sandbaseai/deepseek-harness-handbook) - Agent 优先的 DeepSeek Harness 深度手册：运行时、插件、MCP、沙箱、评测与故障排查（多语言） (⭐152) · `资源`
- [sandbaseai/sandbase-harness](https://github.com/sandbaseai/sandbase-harness) - 集成 MCP 工具的开源 CMA 兼容 Agent 运行时 (⭐596) · `框架`
- [text2future/flowix](https://github.com/text2future/flowix) - 本地优先的 Markdown 笔记应用：笔记即 Agent 记忆，内置 DSH 插件 dsh-flowix-memory（MCP & CLI） (⭐374) · `复合项目`
- [walkinglabs/learn-harness-engineering](https://github.com/walkinglabs/learn-harness-engineering) - Harness Engineering 零基础教程：从 0 到 1 上手 (⭐22501) · `资源`
- [whiteguo233/openbiliclaw](https://github.com/whiteguo233/openbiliclaw) - 本地私有、自进化跨平台 AI 内容发现 Agent (⭐3631) · `框架`
- [xiufengsun/tokentracker](https://github.com/xiufengsun/tokentracker) - 本地优先的 AI Token 用量与成本追踪器，支持 31 种编程工具 (⭐1476) · `工具`
- [zechen666-creater/deepseek-harness-oneclick-pack](https://github.com/zechen666-creater/deepseek-harness-oneclick-pack) - DSH 保姆级中文安装教程 + 开箱即用免安装版：小白从零上手，国内免梯子、全配镜像源 (⭐24) · `复合项目`
- [zhaoolee/notes](https://github.com/zhaoolee/notes) - 开源版锤子便签：复刻锤科美学，一键 Docker 私有化部署，支持 skill 调用与 dsh plugin (⭐148) · `复合项目`
- [zhayujie/cowagent](https://github.com/zhayujie/cowagent) - 开源超级 AI 助手与 Agent Harness (⭐46523) · `框架`
- [zhu1090093659/dsh-web](https://github.com/zhu1090093659/dsh-web) - DSH Web UI 的插件与皮肤合集 (⭐9834) · `复合项目`

<!-- catalog:end -->

<a id="quality-notes"></a>

## 评测说明与覆盖率

<!-- qc-summary:start -->
主目录 344 个项目中，**82 个有历史评分记录（23.8%）**，262 个未标注评分；31 个生态资源不计入此覆盖率。

- 🟢 70-100: 6
- 🟡 50-69: 36
- 🟠 30-49: 17
- 🔴 0-29: 23
<!-- qc-summary:end -->

现有 `🛡️QC:分数` 来自历史 dsh-qc 记录，**被测版本、测试日期与完整报告未随旧目录保留，均待复核**。颜色只表示历史分数区间，不是安全等级、质量认证或当前版本的推荐结论。[查看历史记录与缺失字段](docs/qc-history.md)。

| 状态 | 如何理解 |
| --- | --- |
| 有历史评分 | 保留旧分数便于追溯，补齐版本、日期和报告前不视为当前评测 |
| 未标注评分 | 本目录没有展示评分记录，不等于零分或已确认不合格 |
| 评测不适用 | 工具不支持该项目形态时标为“不适用”，不以 0 分代替；需有适用性核验依据 |

主目录中的框架、Skill、客户端、模板等仍可能不适合用同一套插件检测规则比较。新的评测应记录被测提交或版本、时间、工具版本、报告链接和适用范围；安装资料核验与实际运行测试分别说明。

<a id="official-resources"></a>

## 官方资源 / Official resources

- [DeepSeek Harness 主仓库](https://github.com/deepseek-ai/deepseek-harness) - 源代码、发布记录与项目说明
- [DeepSeek Harness 官方文档](https://github.com/deepseek-ai/deepseek-harness/tree/master/docs) - 官方仓库中的开发与架构文档

<a id="contributing"></a>

## 贡献指南 / Contributing

欢迎通过 Pull Request 推荐新插件、更新星标数或修正失效链接。提交前请阅读 [CONTRIBUTING.md](CONTRIBUTING.md)，并确认项目符合本列表的收录标准。

## 许可证 / License

本项目采用 [MIT License](LICENSE)。
