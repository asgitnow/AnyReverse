# 01 · 核心二进制逆向

> 开源附链接，商业软件用户自行下载，支持 agent 接入的写「配置进 agent」。本机是否安装见 `../installed/paths.md`。

| 工具 | 性质 | 用途与配合 |
|---|---|---|
| **IDA Pro 9.5**（官方 MCP、idalib/idat） | 商业软件，用户自行下载 | 主力静态反编译、xref/结构恢复；配置进 agent；配套 `ida_nativeaot` / `nativeaot_ida` |
| **x64dbg / x32dbg** | 开源 · [x64dbg](https://github.com/x64dbg/x64dbg) | 主力动态调试；配 [x64dbg-automate](https://github.com/dariushoule/x64dbg-automate) 按需拉起调试器并配置进 agent |
| **ScyllaHide / Scylla** | 开源 · [ScyllaHide](https://github.com/x64dbg/ScyllaHide)、[Scylla](https://github.com/NtQuery/Scylla) | 反反调试、IAT 重建与 dump 修复；与 x64dbg/IDA 配合 |
| **Detect It Easy（DIE / diec）** | 开源 · [Detect-It-Easy](https://github.com/horsicq/Detect-It-Easy) | 文件类型、编译器与加壳识别；与节区熵、EP 特征交叉验证 |
| **WinHex** | 商业软件，用户自行下载 | 十六进制编辑、字节补丁、磁盘取证 |
| **Ghidra** | 开源 · [Ghidra](https://github.com/NationalSecurityAgency/ghidra) | 免费反编译与无头批处理；配 [GhidraMCP](https://github.com/LaurieWired/GhidraMCP) 配置进 agent；与 IDA 交叉验证 |
| radare2 全家桶（r2 / rabin2 / rasm2 / radiff2 / r2pipe） | 开源 · [radare2](https://github.com/radareorg/radare2) | 轻量脚本化分析、无 GUI 环境交叉验证 |
| Binary Ninja（HLIL/MLIL） | 商业软件，用户自行下载 | IL 表达与 Python API |
| JEB Pro | 商业软件，用户自行下载 | 商业 Android/ARM 反编译 |
| dogbolt.org | 在线服务 · [dogbolt.org](https://dogbolt.org/) | 多反编译器横向对照 |

分工：IDA 深挖伪代码与结构；x64dbg 负责断点、单步、内存与解包落点；Ghidra 用于批量与交叉验证；DIE 先判局面再进 [脱壳方法](../methods/01-triage-packing.md)。**较大文件在 IDA 中执行会明显卡顿，换 Binary Ninja（HLIL/批处理）可显著提速。**
