# need/ — 理想工具链（不绑定机器）

> 只列「该有什么工具、什么性质、彼此怎么配合」。**是否已安装一律由 `../installed/` 体现**，这里不标状态。
> 开源项目附官方链接；商业软件标注用户自行下载；支持 agent 接入的统一写「配置进 agent」。
>
> **特别重要 · 优先安装：Pulse**——寻找工具链与配置时刻都要用；MCP 需在 Pulse 软件内开启并完成一次「始终允许运行调用」授权。Pulse 不可用时备用 Everything + [everything-cli](https://github.com/voidtools/ES)（`es.exe`）。

| 文件 | 覆盖范围 |
|---|---|
| [01-core-re.md](01-core-re.md) | 核心二进制：IDA、x64dbg、Ghidra、DIE、WinHex、ScyllaHide |
| [02-lang-app-re.md](02-lang-app-re.md) | 多语言/应用平台：.NET、JS/Electron、Go/Rust、Python、JVM/Android、WASM、HarmonyOS |
| [03-analysis-support.md](03-analysis-support.md) | 模拟/密码/自动化支撑与容器环境 |
| [04-language-compilers.md](04-language-compilers.md) | 各语言编译器、打包器与构建工具（用于对照编译结果、复现样本） |

配套：本机落位与 agent 配置见 `../installed/`；工具用法见 `../methods/`；随包二进制投放见 `../dist/`（git 忽略）。
