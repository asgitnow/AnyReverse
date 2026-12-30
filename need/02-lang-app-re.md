# 02 · 多语言 / 应用平台工具链

> 开源附链接，商业软件用户自行下载，支持 agent 接入的写「配置进 agent」。本机是否安装见 `../installed/paths.md`。

| 语言 / 平台 | 工具 | 性质 | 用途与配合 |
|---|---|---|---|
| **.NET / C#** | **ilspycmd** | 开源 · [ILSpy](https://github.com/icsharpcode/ILSpy) | **反编译导出优先**：`-p -o` 产出可编译工程（BAML 自动转 XAML Page）、`-il` 看 IL、`--resource` 提资源 |
| .NET / C# | **dnSpyEx** | 开源 · [dnSpyEx](https://github.com/dnSpyEx/dnSpy) | **修改 IL/源码并直接编译落盘**：配置进 agent；`dnSpy.Console.exe` 无头 |
| .NET / C# | **OldRod（asgitnow 修复版）** | 开源 · [asgitnow/OldRod](https://github.com/asgitnow/OldRod)（GPLv3） | KoiVM（ConfuserEx 虚拟化插件）反虚拟化：读出 Koi 流、恢复 IL 并重编译为 CIL；支持 `--config` 常量映射覆盖、无控制台与类型推断容错 |
| .NET / C# | **Krypton（krypton-devirtualizer）** | 开源 · [dawwinci/krypton-devirtualizer](https://github.com/dawwinci/krypton-devirtualizer) | .NET Reactor 反虚拟化：`Krypton.exe <input> --no-pause`，`Krypton.Runner.exe` 为同目录隔离 net48 沙箱宿主 |
| .NET / C# | **NETReactorSlayer** | 开源 · [SychicBoy/NETReactorSlayer](https://github.com/SychicBoy/NETReactorSlayer) | .NET Reactor necrobit 还原：`NETReactorSlayer.CLI.exe <dll> --dont-rename true --no-pause true` |
| .NET / C# | **Harmony（0Harmony）** | 开源 · [pardeike/Harmony](https://github.com/pardeike/Harmony) | 托管运行时 prefix/postfix 补丁；与 AppDomainManager config 注入配合，无需修改目标 exe |
| .NET / C# | de4dot、dotnet-ildasm | 开源 · [de4dot](https://github.com/de4dot/de4dot)、ILSpy | 脱混淆、IL 反汇编；先 de4dot 再交 ilspycmd |
| **JS / Electron** | **jsc2js（patched d8 按 V8 版本分目录）+ View8** | 开源 · [jsc2js](https://github.com/xqy2006/jsc2js)、[View8](https://github.com/suleram/View8) | Bytenode `.jsc` 静态反汇编 → 近似 JS、等长字节码补丁；见 [02-jsc-bytenode.md](../methods/02-jsc-bytenode.md) |
| JS / Electron | [webcrack](https://github.com/j4k0xb/webcrack)、[@electron/asar](https://github.com/electron/asar) | 开源 | JS 反混淆/打包还原、asar 解包重打包 |
| **Go** | [GoReSym](https://github.com/mandiant/GoReSym)、[redress](https://github.com/goretk/redress)、`go version -m` / `go tool nm` / `go tool buildid` | 开源 / Go 自带 | 剥离符号后从 `runtime.pclntab` 恢复函数名、类型与方法；见 [07-re-cheatsheet.md](../methods/07-re-cheatsheet.md) §7 |
| **Rust** | 字符串/xref + IDA/Ghidra Rust 插件 | 开源/商业 | panic 字符串、`rust_begin_unwind`、crate 路径线索；泛型实例化与异步状态机分析 |
| **Python** | `marshal` / `dis`、[pyinstxtractor](https://github.com/extremecoders-re/pyinstxtractor)、[Pyarmor 1shot](https://github.com/Lil-House/Pyarmor-Static-Unpack-1shot) | 开源 / 内置 | `.pyc` 反汇编与常量提取；PyInstaller 解包；Pyarmor 8/9 静态脱壳（不执行） |
| **Delphi / Borland** | **DelphiHelper** | 开源 · [eset/DelphiHelper](https://github.com/eset/DelphiHelper)（BSD-2-Clause） | IDA 插件：VMT/RTTI 解析、DFM Form Viewer、EP Finder、IDR KB 加载；配置进 IDA |
| Delphi / Borland | **IDR / idr-cli** | 开源 · [crypto2011/IDR](https://github.com/crypto2011/IDR)、[IDR64](https://github.com/crypto2011/IDR64)（MIT） | 19 步分析流水线，导出 `.lst`/`.idc`/`.pas`/`.idp`；依赖 `syskb*.bin` / `kb*.7z` 知识库；上游无预编译，**预编译包见有预编译的 fork [asgitnow/idr-cli](https://github.com/asgitnow/idr-cli)** Releases（含 `syskb*.bin`） |
| **Visual Basic 5/6** | **VBLens** | 开源 · [SoWhatNaniv/VBLens](https://github.com/SoWhatNaniv/VBLens)（MIT） | VB5/6 只读反编译、代码搜索、过程/对象/xref、工程导出；配置进 agent |
| VB6 | **vb6dec** | 开源 · [teepean/vb6decompiler](https://github.com/teepean/vb6decompiler)（GPLv3） | VB6 原生代码反编译为可编译 `.vbp` 工程；依赖 VB6 `VB6.OLB` 等文件 |
| **JVM / Android** | [jadx](https://github.com/skylot/jadx)、[apktool](https://github.com/iBotPeaches/Apktool)、[Frida](https://github.com/frida/frida)、adb/apksigner | 开源 / 官方 | DEX 反编译、资源解码重打包、动态插桩、设备与签名验证 |
| Android (Flutter) | [Blutter](https://github.com/worawit/blutter) | 开源 | Flutter/Dart AOT 快照还原 |
| **HarmonyOS** | [abc-decompiler](https://github.com/ohos-decompiler/abc-decompiler) / jadx CLI | 开源 | `.hap` 内 `.abc` 字节码反编译（`-m simple`） |
| **WASM** | [wasm2c / wabt](https://github.com/WebAssembly/wabt) | 开源 | 转 C 后按本地代码分析；关注线性内存与 trap |
| **LLVM / 跨架构** | `llc`、[Capstone](https://github.com/capstone-engine/capstone)、[Unicorn](https://github.com/unicorn-engine/unicorn)、QEMU user-mode | 开源 | LLVM IR 转汇编、RISC-V/ARM 等跨架构反汇编与模拟 |
| **iOS / macOS** | [Frida](https://github.com/frida/frida)、[Objection](https://github.com/sensepost/objection)、[MobSF](https://github.com/MobSF/Mobile-Security-Framework-MobSF) | 开源 | IPA 动态插桩与自动化分析 |

流程主线：识别语言/运行时 → 语言专用元数据与符号恢复 → 反编译/导出 → 需要修改时用对应修改编译工具落盘。各语言编译器与打包工具见 [04-language-compilers.md](04-language-compilers.md)。
