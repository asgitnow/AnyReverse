# 06 · .NET 逆向与修改（合并篇）

> 覆盖：反编译/工程重建、dnSpy MCP、KoiVM、.NET Reactor、CLR Profiler、Excel-DNA XLL。工具链见 `../need/02-lang-app-re.md`，本机路径与 agent 接入见 `../installed/`。

## 1. 反编译、去混淆与修改编译

- **读码优先 `ilspycmd`**（`-p -o` 产出可编译工程，BAML 自动转 XAML Page；`-il` 看 IL；`--resource` 提资源）；**`dnSpy` 专用于修改 IL/源码并直接编译落盘**（配置进 agent，`Overwrite_Full_Func_Opcodes` / `Update_Method_SourceCode` → `Update_Tabs_View` → File > Save Module；定位用 `assemblyName/namespace/className/methodName` 四元组）。
- **`<module>.cctor` 优先于 `Program.Main`**：anti-tamper/解密初始化常在此；先用 IL 把校验方法体改成 `ret`、保存后再喂 de4dot。
- **de4dot 精确参数**：`--detect` → `--type cfze|sa|babel|eaz|reactor|agile`；只解字符串不动控制流用 `--strtyp delegate --strtok <token>`（解密器特征：大量调用、数字常量参数、返回 string）。对 .NET Reactor necrobit 无效，见 §5。
- **IL 编辑 > C# 编辑器**：async/await、闭包、`yield` 反编译易失真；关键判断改 IL `ldc.i4.1; ret` / `ldc.i4.0; ret`；异常驱动控制流下断异常码跟踪分支。

## 2. 工程重建

```xml
<Project Sdk="Microsoft.NET.Sdk.WindowsDesktop">
  <PropertyGroup>
    <UseWPF>true</UseWPF><OutputType>WinExe</OutputType>
    <GenerateAssemblyInfo>False</GenerateAssemblyInfo>
    <EnableDefaultPageItems>false</EnableDefaultPageItems>
    <EnableDefaultApplicationDefinition>false</EnableDefaultApplicationDefinition>
    <StartupObject>xxx.Program</StartupObject>
    <LangVersion>8.0</LangVersion><Nullable>disable</Nullable>
    <UseSharedCompilation>false</UseSharedCompilation>
    <RootNamespace />
  </PropertyGroup>
</Project>
```

`global.json` 锁 SDK 版本（如 8.0.425）；`AppConfig`/`ApplicationManifest` 指回原文件；`<Nullable>annotations</Nullable>` 保留注解但不启用流分析；依赖 dll 从原程序目录全套拷贝。

**Roslyn 卡死 → 存根策略**：`LangVersion=latest/10.0 + SDK 11-preview` 下 `VBCSCompiler` 对巨型混淆方法（数千行、大量 goto/switch）语义分析指数级耗时；切 `SDK 8.0.425 + LangVersion=8.0` 排除重文件后秒级编译（约 196 错误）→ 为排除类提供最小存根（保留类/方法签名，方法体 `return null/true`）→ 调用点无需改，再逐方法还原。VM/解释器类先做调用分流统计，决策「删 VM 换直接实现」还是「只修一处强转」。

**批量编译错误**：`CS0177` out 未赋值 → 方法体首行插 `param = default;`；`CS5001` 无入口 → 显式 `StartupObject` + baml 分类修正；`CS7036` 构造缺参 → 默认重载或传 `default`/`""`；`CS0037` null 转值类型 → 显式 `default`。UI 文案在 BAML 里走 XAML 层覆盖。补丁双轨：源码级重编译或 IL/字节等长 patch；回滚标准件 `ORIGINAL_FILE.exe` + `MODIFIED_FILE.exe` + `DIFF_FILE.patch` + `ROLLBACK.sh`。

## 3. 容器与资源格式

- **single-file bundle**：apphost 标记在 PE/ELF/thin Mach-O；头 1.0/2.0/6.0（v6 加 raw DEFLATE）；config offset 与 size 同为 `0` = 未指定，否则须匹配 file type `3`/`4` 的未压缩成员；已签名 apphost 的 post-manifest 证书表使覆盖范围未知。
- **`.resources`**：魔数 `0xBEEFCACE`，v1 非空值均报 serialized（即使类型表写 `System.String`），type index `-1`=null，DateTime 存 UTC 末尾带 `Z`。
- **C# protobuf 描述符**：`<File>Reflection.cctor` 拼接 CIL 加载的 base64 字面量至 `Convert.FromBase64String`，按依赖先行组 `FileDescriptorSet`。

## 4. KoiVM 变体（流名/类型全哈希重命名）

**指纹**：`#Koi` 流与 PE 节被改名（4B `fish` magic `0x68736966`）；模块特性带水印；`KoiVM.Runtime.VMEntry` 常未改名，提供 `Run(RuntimeTypeHandle, uint exportId, object[])`；运行时类全为 `<前缀>__<64位hex>`，每个处理器实现 `byte get_Code()` 返回常量类某个 `public static byte` 字段；指令流 `b = *ptr ^ key; key = key*7 + b`。

**常量表半自动导出**：常量类按 vanilla `VMConstants` 顺序含 119 个 `public static byte`：`16 寄存器 + 8 flags + 68 opcode + 17 vmcalls + 1 helper_init + 4 ecalls + 1 flag_instance + 4 ehtypes`。值被打乱且 `flag_instance` 非 2 的幂时自动启发式失败，正则按声明顺序提取字面量生成 `--config` JSON 跳过启发式。

**OldRod（asgitnow 修复版 v0.10.2，[asgitnow/OldRod](https://github.com/asgitnow/OldRod)，GPLv3）**：修无控制台 `Console.BufferHeight/CursorTop` IOException 与 `TypeInference.CollectExpectedTypes` 对 `ldloca` 非 byref 参数的容错；`FixedAssemblyInfo.cs` 用 `#if MANUAL_BUILD_INFO` 避免 SDK 特性冲突。

```bash
OldRod.exe <target.dll> --config <constants.json> --salvage --dump-il --log-file -o <out>
ilspycmd <out>\<target.dll> -p -o <decompiled>
```

## 5. .NET Reactor（necrobit / 运行时行为补丁）

**判据与还原**：元数据方法体为 4 字节 stub（`nop nop ret`）即 necrobit，真实 IL 运行时解密后交 JIT。`de4dot` 判 Unknown Obfuscator 无效；用 [NETReactorSlayer](https://github.com/SychicBoy/NETReactorSlayer) CLI `NETReactorSlayer.CLI.exe <dll> --dont-rename true --no-pause true` 还原方法与字符串（仍可能出现 `CODE VIRTUALIZATION HAS BEEN DETECTED`，少数全虚拟化方法保持 `return null`）；静态重建用 [Krypton](https://github.com/dawwinci/krypton-devirtualizer) `Krypton.exe <input> --no-pause`（`Krypton.Runner.exe` 同目录作 net48 隔离沙箱）；`ilspycmd` 在 dotnet 11 preview 下设 `DOTNET_ROLL_FORWARD=LatestMajor`。跨版本可行性用 dnlib 统计方法体 ≤6 指令占比、明文 `ldstr` 数、桶分布与存根率；`de4dot --dont-rename` 仅作分析定位，混淆名每版随机不可作锚点。

**Harmony 边界**：necrobit 方法 **prefix 有效**（JIT 后入口跳转、不读原 IL），**postfix 失败**（需读原 IL 做副本）；完全虚拟化方法连 prefix 都失败（`Instruction offset N outside valid range 0-3`），改从上游数据流间接控制。VM 程序集内一律 prefix，仅非 VM 依赖库可用 postfix。

**零文件修改注入**：`*.exe.config` 的 `<runtime>` 加两行 `<appDomainManagerAssembly value="<HookDll>"/>` + `<appDomainManagerType value="<HookDll>.Loader"/>`，CLR 初始化即加载托管 DLL，exe 字节不动；`Loader : AppDomainManager` 起后台线程轮询 `AppDomain.GetAssemblies()`。**两阶段加载**：先 `WindowsBase`/`PresentationFramework` 就位并应用 WPF 框架层条目（早于业务 BAML 解析），再应用业务层条目与靶向元素清洗。

**行为锚点与保数据流**：用 trial/限制字符串、`ini` 键名、WPF `x:Name` 定位靶点；dnlib SOP `scanx → strref → dumpmethod → ctx/fieldref`。跳过方法前先确认调用方是否解引用返回值：返回对象不可变 `null`（否则子进程 NRE），改用 postfix 照常构造对象、仅置空内部开关/禁用渲染。多进程架构需给父子进程 config 同注入，失配条目自然跳过。

**WPF 清洗**：BAML 内联文本走 `Run.set_Text` 与 `DependencyObject.SetValue`，不走 `TextBlock.set_Text`；WPF 对象读写经 `Dispatcher.BeginInvoke`；`x:Name` 非 C# 字段，UI 线程 `FindByName` 单元素单次查找；优先借用应用自身本地化函数滤空而非增加 hook；UIA 全树扫描验证。托管 hook DLL 用系统 `csc.exe`（C#5 + GAC 引用）经 PowerShell 编译（Git Bash 会转译 `/nologo` 等开关）。

## 6. CLR Profiler IL 补丁

原生 `ICorProfilerCallback` DLL 在 JIT 阶段按**元数据 token** 改 IL，不依赖方法名；用 `clang-cl + rust-lld` 编译免 CRT。

| 运行时 | 环境变量 |
|---|---|
| .NET Framework | `COR_ENABLE_PROFILING=1`、`COR_PROFILER={GUID}`、`COR_PROFILER_PATH=<dll>` |
| CoreCLR | `CORECLR_ENABLE_PROFILING=1`、`CORECLR_PROFILER={GUID}`、`CORECLR_PROFILER_PATH=<dll>` |

- 目标方法 token 从目标 DLL 提取缓存（形如 `0600xxxx`）；`DllGetClassObject` 内硬闸门：当前 exe 路径不匹配时返回 `CLASS_E_CLASSNOTAVAILABLE`，方法仅在 JITted 模块路径与 token 同时命中时打补丁，避免污染同用户环境下其他 .NET 进程。
- **持久化部署**：仅写 `HKCU\Environment` 用户级变量（含白名单路径/token/日志路径），安装前备份原值到 `state.json`，支持 `install/refresh/status/verify/uninstall`；环境变量生效需 `WM_SETTINGCHANGE`（已缓存旧环境的 Explorer 需重启）。非持久化测试用 `ProcessStartInfo.EnvironmentVariables` 仅传给单个启动进程。`DOTNET_ReadyToRun`/`DOTNET_TieredCompilation` 无需持久化设置。
- 配置写入：`KeyValueStore.SetValue()` 只更新内存缓存，需后续 `ForceSave()`（正常退出 `WM_CLOSE` 等）才落盘；`taskkill /F` 会丢失刚写入的状态。

## 7. Excel-DNA XLL 专项

`.xll` + `.dna` + `%APPDATA%\<应用名>\UserSetting.xml`（XmlSerializer，UTF-8 BOM 保存）；启动链 `AutoOpen → GetUserSetting() → ValidActivateState() → VerifyAuthorizationCode(code, out info, HardwareIDType, index)`，纯本地不访问服务器。

```text
GetHash(s) = SHA256(UTF8(s)) 大写十六进制串前 32 字符（32 个 ASCII 字节）
AES Key = UTF8(GetHash(key)[0:32])   // AES-256
AES IV  = UTF8(GetHash(key)[8:24])   // 16 字节
Mode = CBC, Padding = PKCS7, 输出 Base64
```

密钥按 `index` 选择（独立密钥域）；硬件哈希 `Base64(user)|SHA256(McInfo.ToString())`。激活码明文 3 段 `Base64(user)|硬件哈希(64 hex)|有效期`，注册码明文 2 段（无有效期，喂给校验器会在取第 3 段时 `IndexOutOfRangeException`）；单字符扰动可泄漏字段位置与文案。防回拨 `GetActiveTime = max(DateTime.Now, Time, HKLM ShutdownTime FILETIME, NetworkList Profiles DateLastConnected, WebTime)`；`WebTime` 对若干固定站点发 `HEAD`（2s 超时、不跟随跳转）取 `Date` 响应头。异步复检失败只改闭包副本与 `PWD`，不影响已赋值的 `Verified`。进程内 C# harness 加载原始 DLL 调校验与 `IsActivated()` 即闭环（不写文件/注册表）。
