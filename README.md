# AnyReverse

> 轻量级，高效率和广覆盖的逆向工程技能。我们认为多数AI模型已拥有足够自主探索能力，而市面上同类技能依然较为臃肿和强行设计表演形式的工作流。因此我们开发了这个装进Agent无负担，只提供最佳实践工具链和部分经验的技能，旨在减少工作摩擦而非设置多余形式化限制和破坏工作流。

```text
AnyReverse/
├── need/           # 理想工具链：不绑机器、不标状态；开源附链接，商业自行下载
│   ├── 01-core-re.md           核心二进制
│   ├── 02-lang-app-re.md       多语言 / 应用平台
│   ├── 03-analysis-support.md  分析与自动化支撑
│   └── 04-language-compilers.md 各语言编译器与打包工具
├── installed/      # 本机路径与 agent 接入配置（是否已装只看这里；.gitignore 忽略）
│   ├── paths.md
│   └── mcp-config.md
├── methods/        # 工具用法与具体稀疏操作（13 篇）
└── dist/           # 二进制投放区（.gitignore 忽略）
```

## 方法目录

具体方法索引与覆盖说明见 [methods/README.md](methods/README.md)；另有一份可选的轻量 [工作流建议](WORKFLOW.md)（非强制）。

## 使用顺序

1. **先看理想工具链 `need/`**：确认某类分析该用什么工具、性质与配合关系（不写安装状态）。
2. **再查本机情况 `installed/`**：路径、版本与 agent 接入；**优先安装 Pulse**，本机情况用 Pulse MCP 实时查证（`installed` + `pulse`：按工具名核对可执行文件是否已装、装在哪；软件内开启 MCP 并一次性允许始终运行，不可用时备用 everything-cli）。
3. `methods/` 直接按目标类型取具体操作；需要完整推导时按文内相对路径回 `../reverse-skill`。
4. 本项目不可能始终包含所有最佳工具；效果不佳时请先自行网络搜索或 GitHub API 搜索新工具与解法。

## 维护

- `need/` 只写工具与性质，不写绝对路径与安装状态；`installed/` 只写机器绑定信息。
- **`dist/` 与 `installed/` 都已加入 `.gitignore`**：二进制与本机状态均不进版本库，换机只重建 `installed/`。
- 二进制放 `dist/`（git 忽略）或原仓库 `tools/`，按版本分目录，不复制双份。

## 致谢

在本人工作记录外，部分方法与格式细节提炼自以下公开项目，特此致谢：

- [morluto/rea](https://github.com/morluto/rea) — Reverse Engineer Anything（格式与运行时解析文档）
- [zhaoxuya520/reverse-skill](https://github.com/zhaoxuya520/reverse-skill) — 安全任务技能路由包（工具链与实战案例记录）

## 本地 Skill 安装（全局技能菜单）

全局技能目录支持 Windows 目录联接（junction，无需管理员），把本仓库映射进去即可：改仓库即时生效，无需复制。

```powershell
New-Item -ItemType Junction -Path "$env:USERPROFILE\.agents\skills\anyreverse" -Target "<本仓库绝对路径>"
```

`SKILL.md` 提供技能入口，全局 skill 菜单即可见 `anyreverse`；本机实际映射见 `installed/README.md`（已忽略）。

## 许可证

本项目文档采用 [MIT License](LICENSE)；所引用第三方工具与项目各遵其原许可证。
