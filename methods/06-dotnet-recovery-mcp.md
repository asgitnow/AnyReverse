# 06 · .NET 反编译还原（ilspycmd 优先 / dnSpy 修改编译）

> 读码与批量导出优先 `ilspycmd`（`-p -o` 产出可编译工程，BAML 自动转 XAML Page）；`dnSpy`（配置进 agent）专用于修改 IL/源码并直接编译落盘。本机配置见 `../installed/paths.md`、`../installed/mcp-config.md`。

## 脱混淆与初始化顺序

- **`<module>.cctor` 优先于 `Program.Main`**：混淆器把 anti-tamper/解密初始化放在 `<module>` 静态构造；anti-tamper 生效时先用 IL 把校验方法体改成 `ret`，保存后再喂 de4dot。
- **de4dot 精确参数**：`de4dot --detect` → `--type cfze|sa|babel|eaz|reactor|agile`；只解字符串不动控制流用 `de4dot --strtyp delegate --strtok 0x06000012 <target.exe> -o clean.exe`（解密器特征：大量调用、数字常量参数、返回 string）。
- **Reactor 4.x+ necrobit**：真方法体加密入资源、原方法体为空壳 → de4dot 失败后运行程序，用 MegaDumper/ExtremeDumper dump 内存已解密 assembly，再 de4dot 清理，metadata 损坏用 dnlib 重建。
- **IL 编辑 > C# 编辑器**：dnSpyEx C# 反编译+重编译对 async/await 状态机、闭包、`yield` 极易失真；关键判断改 IL `ldc.i4.1; ret` / `ldc.i4.0; ret`；异常驱动控制流（`try{throw new CustomException(0x42)} catch{switch(e.Code)}`）下断异常跟踪 Code 值。

## 工程重建（WPF net48 必改项）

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

`global.json` 锁 SDK 版本；`AppConfig`/`ApplicationManifest` 指回原文件；`<Nullable>annotations</Nullable>` 保留注解但不启用流分析。依赖 dll 从原程序目录全套拷贝，版本与原机一致。

**Roslyn 卡死 → 存根策略**：`VBCSCompiler` 吃满 CPU 无输出源于 VM/控制流混淆巨型方法（数千行 goto/switch）。排除重文件 → 为排除类提供最小存根（保留类名/方法签名，方法体 `return null/true/default`）→ 调用点无需改 → 按需逐方法还原；VM/解释器类先做调用分流统计再决定删 VM 或只修一处强转。

补丁双轨：源码级 patch + 重编译（`test/` = 新 exe + 原全套依赖）或 IL/字节等长 patch；UI 文案在 BAML 里走 XAML 层覆盖；回滚标准件 `ORIGINAL_FILE.exe` + `MODIFIED_FILE.exe` + `DIFF_FILE.patch` + `ROLLBACK.sh`。

## 容器与资源格式

- **single-file bundle**：apphost 标记在 PE/ELF/thin Mach-O；头布局 1.0/2.0/6.0（v6 加 raw DEFLATE）；config offset 与 size 同为 `0` = 位置未指定，否则须指向 file type `3`（依赖）或 `4`（运行时配置）的未压缩成员；已签名 apphost 的 post-manifest 证书表使覆盖范围未知。
- **`.resources`**：魔数 `0xBEEFCACE`；v1 资源集中所有非空值均报 `serialized`（即使类型表写 `System.String`），type index `-1`=null，DateTime 存 UTC 末尾带 `Z`。
- **C# protobuf 描述符**：`<File>Reflection` 静态构造拼接 CIL 加载的 base64 字面量直到 `System.Convert.FromBase64String`，解码为 `FileDescriptorProto`；`FileDescriptorSet` 按依赖先行排列并注入 `google/protobuf/*.proto`。

## dnSpy 修改 + 直接编译落盘

加载目标程序集后通过 agent 接入（端点见 `../installed/mcp-config.md`）：读 IL/源码定位 → `Overwrite_Full_Func_Opcodes`（如 `["Ldc_I4_1","Ret"]`、`["Ret"]`）或 `Update_Method_SourceCode` → `Update_Tabs_View` → **File > Save Module 落盘**。方法定位用 `assemblyName / namespace / className / methodName` 四元组；MCP 只改内存态。示例 `<ORIG>/mcp/dnspy-mcp/examples/`；重建扩展 `dotnet build` 后拷回扩展目录或用 `--extension-directory`。

## 特殊情况：KoiVM 变体（流名/类型全哈希重命名）

**指纹**：Koi 元数据流与 PE 节被改名（原 `#Koi` → 自定义流名 + 4 字节 `fish` magic，值 `0x68736966`）；模块特性带版本水印；`KoiVM.Runtime.VMEntry` 未改名，提供 `Run(RuntimeTypeHandle, uint exportId, object[])` 与 `Run(RuntimeTypeHandle, uint, void*[], void*)` 包装；其余运行时类/方法全为 `<前缀>__<64位hex>`，每个指令处理器类实现 `byte get_Code()` + `void Run(VMContext, out ExecutionStage)`，返回常量类中某个 `public static byte` 字段。VMData 构造校验 `fish` 后解析引用表/字符串表/方法表；指令流读取 `b = *ptr ^ key; key = key*7 + b`。

**常量表半自动导出（破局点）**：常量类仍存在，按 vanilla KoiVM `VMConstants` 生成顺序排列 119 个 `public static byte` 字面量字段：`16 寄存器 + 8 flags + 68 opcode + 17 vmcalls + 1 helper_init + 4 ecalls + 1 flag_instance + 4 ehtypes`。值被打乱且 `flag_instance` 非 2 的幂时，OldRod 的 `ConstantsResolutionStage` 启发式（去重+顺序+2 的幂校验）会报 `unsupported junk constants` 而中止；按声明顺序正则提取这些字面量生成 `--config` JSON（`opcodes/flags/registers/vmcalls/ecalls/ehtypes/misc`）即可跳过启发式校验。

**OldRod（asgitnow 修复版，v0.10.2，GPLv3，[asgitnow/OldRod](https://github.com/asgitnow/OldRod)）**：
1. `Program.cs` 增 `CanUseConsoleCursor()`：stdout/stdin 重定向或 `Console.BufferHeight/CursorTop/CursorLeft` 抛异常时走纯文本 fallback 横幅并跳过 `Console.ReadKey()`，解决无真实控制台时 `IOException: 句柄无效`。
2. `TypeInference.CollectExpectedTypes`：`ldloca` 取地址传给声明为 `System.Object` 的 VM 内部函数参数时，不再因期望类型非 `ByReferenceTypeSignature` 抛 `RecompilerException`，改为作为普通类型提示容错。
3. `FixedAssemblyInfo.cs` 用 `#if MANUAL_BUILD_INFO` 避免与 SDK 自动生成程序集特性冲突；独立 `csc` 编译与运行均为 0 warnings / 0 errors。

```bash
OldRod.exe <target.dll> --config <constants.json> --salvage --dump-il --log-file -o <out>
# 产出：反虚拟化重组装 DLL、Dumps\IL\function_*.koi（VM IL 反汇编）、report.log
ilspycmd <out>\<target.dll> -p -o <decompiled>
```

> 原始推导：`../../reverse-skill/skills/dotnet-reverse/references/common-workflow.md`、`obfuscators.md`、`full-source-recovery.md`；格式常量来源 `morluto/rea` 文档。
