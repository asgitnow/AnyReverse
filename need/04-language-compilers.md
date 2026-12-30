# 04 · 各语言编译器与打包工具

> 用途：对照编译结果确认编译器指纹与版本、按相同选项复现目标结构、把还原出的源码重新编译验证。开源附链接，商业软件用户自行下载；本机是否安装见 `../installed/`。

| 语言 / 平台 | 编译器与构建工具 | 性质 | 对照要点 |
|---|---|---|---|
| C / C++ | MSVC（Visual Studio Community / Build Tools 随装可下载）、[Clang/LLVM](https://github.com/llvm/llvm-project)、[MinGW-w64 / GCC](https://github.com/mingw-w64/mingw-w64)、[CMake](https://github.com/Kitware/CMake)、[Ninja](https://github.com/ninja-build/ninja) | 开源 / 免费下载安装 | CRT 启动代码、RTTI/异常表、调用约定、PE/ELF 节布局 |
| Go | [Go toolchain](https://github.com/golang/go)、[Garble](https://github.com/burrowers/garble) | 开源 | `go build -ldflags="-s -w -trimpath"`、`go version -m`、`go tool nm/buildid`；`runtime.pclntab`/`moduledata` 与混淆对照 |
| Rust | [rustc / cargo](https://github.com/rust-lang/rust)、[rustup](https://rustup.rs) | 开源 | panic 字符串、`rust_begin_unwind`、泛型单态化代码膨胀、LLVM IR 对照 |
| .NET / C# | [.NET SDK](https://github.com/dotnet/sdk)（csc / MSBuild / ilasm / ildasm） | 开源 | CIL 重编译、WPF `.baml`/`.resx` 工程重建、single-file bundle 对照 |
| Delphi / Object Pascal | Delphi / RAD Studio、[Free Pascal](https://www.freepascal.org/)、[Lazarus](https://www.lazarus-ide.org/) | 开源 / 商业（Delphi 自行下载） | VMT/RTTI 表布局、DFM 资源、单元初始化顺序 |
| Visual Basic 6 | Visual Basic 6.0（含 `VB6.OLB` 等运行时文件） | 商业历史环境，用户自行安装 | 原生码与 P-Code 对照、`.vbp` 工程重建 |
| Java / Kotlin / JVM | [OpenJDK](https://github.com/openjdk/jdk)（javac / javap）、[Kotlin](https://github.com/JetBrains/kotlin) | 开源 | class 文件版本、常量池、DEX 对照 |
| Python | [CPython](https://github.com/python/cpython)、[PyInstaller](https://github.com/PyInstaller/PyInstaller)、[Nuitka](https://github.com/Nuitka/Nuitka)、[Cython](https://github.com/cython/cython) | 开源 | `.pyc` magic 与头演变、CArchive/PYZ 容器、原生扩展对照 |
| JS / Node / Electron | [Node.js](https://github.com/nodejs/node)、[Electron](https://github.com/electron/electron)、[esbuild](https://github.com/evanw/esbuild)、[webpack](https://github.com/webpack/webpack)、[bytenode](https://github.com/bytenode/bytenode)、[@electron/asar](https://github.com/electron/asar) | 开源 | V8 版本与 `.jsc` 字节码、bundle/asar 结构还原 |
| Swift / Objective-C | [Swift](https://github.com/swiftlang/swift)、Xcode | 开源 / 商业自行下载 | Mach-O、Swift metadata、ObjC 消息与 runtime 结构 |
| Zig | [Zig](https://github.com/ziglang/zig) | 开源 | 自托管编译产物与 ELF/PE 特征 |
| Lua | [Lua](https://github.com/lua/lua)、[LuaJIT](https://github.com/LuaJIT/LuaJIT) | 开源 | `luac` 字节码头、原型块与 ULEB128 编码 |
| WASM / 嵌入式 | [wabt](https://github.com/WebAssembly/wabt)、[Emscripten](https://github.com/emscripten-core/emscripten)、GNU ARM/RISC-V 交叉工具链、[Zephyr SDK](https://github.com/zephyrproject-rtos/sdk-ng) | 开源 | wasm 段与 C/C++ 编译选项、固件镜像与交叉编译产物 |

## 打包 / 归档

| 工具 | 性质 | 用途 |
|---|---|---|
| [NanaZip](https://github.com/M2Team/NanaZip)（含 `NanaZipC` CLI） | 开源 | 7z / ZIP 等归档解包与打包；随包分发、实验包解压、`dist/` 打包 |

配套：语言专用逆向工具与具体判据见 [02-lang-app-re.md](02-lang-app-re.md)，交叉架构操作见 `../methods/07-re-cheatsheet.md`。
