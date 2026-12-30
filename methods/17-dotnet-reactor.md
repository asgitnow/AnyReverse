# 17 · .NET Reactor 操作方法（静态判定 / 运行时补丁）

> 工具：Krypton（[dawwinci/krypton-devirtualizer](https://github.com/dawwinci/krypton-devirtualizer)）、Harmony（[pardeike/Harmony](https://github.com/pardeike/Harmony)）、de4dot、dnlib；本机路径见 `../installed/paths.md`。

## 1. 结构统计与去混淆边界

- 用 dnlib 统计方法体长度分布（方法体 ≤6 指令占比）、明文 `ldstr` 数、指令数桶分布与存根率（`nop nop ret` 比例）；同一构建管线的跨版本样本这些指标高度一致，可作为「同一保护配置」判据。
- `de4dot --dont-rename <target.exe> -o <分析用.exe>` 只用于**分析定位**（还原字符串与去存根），不直接作为交付产物；混淆名每版随机化，按方法名补丁跨版本失效。

## 2. necrobit 与 Harmony 边界

- **necrobit**：元数据方法体为 4 字节占位 stub（`nop nop ret`），真实 IL 运行时由 Reactor 解密后交给 JIT。
- Harmony **prefix** 补丁只做 JIT 后入口跳转、不读原方法 IL ⇒ 对 necrobit 有效；**postfix 需要读原 IL 做副本**，在 necrobit 上失败。
- **完全虚拟化**方法（VM 解释执行、无原生入口）连 prefix 都失败，典型报错 `Instruction offset N outside valid range 0-3`；此类靶点不可 hook，改为控制其上游数据（如持久化计数器钳制）间接处理。
- 规则：VM 程序集内靶点一律 prefix；只有非 VM 程序集（依赖库）可用 postfix。VM 不必在动态路线里拆除，视为黑盒绕开。

## 3. 零文件修改注入

`*.exe.config` 的 `<runtime>` 节点增加两行：

```xml
<appDomainManagerAssembly value="<HookDllName>" />
<appDomainManagerType value="<HookDllName>.Loader" />
```

CLR 初始化即加载托管 DLL；目标 exe 与其他模块字节不变（Reactor 完整性校验仅覆盖 exe 本体，对 config 无感）；删除两行与注入文件即卸载。`Loader : AppDomainManager` 起后台线程轮询 `AppDomain.GetAssemblies()`，目标程序集出现后应用补丁。

**两阶段加载**：阶段 1 等 `WindowsBase`/`PresentationFramework` 加载后立即应用 WPF 框架层条目（必须早于业务 BAML 解析，否则预置文本抢先落袋）；阶段 2 等业务程序集加载后应用应用层条目与靶向元素清洗。任何条目失配写 `FAIL(...)` 日志并继续其余补丁，不静默半生效。

## 4. 行为锚点与补丁保数据流

- 靶点定位用**行为痕迹**（试用/限制字符串、`ini` 键名、WPF `x:Name`），不用混淆方法名。dnlib 辅助工具 SOP：`scanx`（总体结构统计）→ `strref`（锚点字符串 → 方法）→ `dumpmethod`（完整 IL + 参数名，Harmony 参数绑定必需）→ `ctx` / `fieldref`（调用点上下文与数据流）。
- **保数据流**：跳过一个方法前先确认调用方是否解引用其返回值；若返回对象被下游直接调用，用 postfix 让对象照常构造，仅把内部开关置空/禁用，而不是 prefix `skip` 使其返回 `null`。
- **多进程覆盖**：GUI 只是门面时，计算/转换常在子进程执行，同一份配置需覆盖两个进程的 `.exe.config`；子进程中失配的条目自然跳过。

## 5. WPF 文本精准清洗

- BAML 内联文本（`<TextBlock>` → `Run` 元素）不走 `TextBlock.set_Text`，需挂钩 `Run.set_Text` 与 `DependencyObject.SetValue`；框架层过滤要先于业务 BAML 就位。
- 一切 WPF 对象读写经 `Dispatcher.BeginInvoke` 在 UI 线程执行；`x:Name` 注册在 Namescope 而非 C# 字段，用 UI 线程 `FindByName`（单元素单次）查找，不做后台轮询树遍历。
- 优先「借用应用自身逻辑」：让本地化函数把关键词滤成空串，由应用自己的按名查找逻辑写空文本，减少 hook 数量。UIA 全树扫描（AutomationId + Name）作无截图验证。

## 6. 静态反虚拟化与托管 hook 编译

```bash
Krypton.exe <input-assembly.exe> --no-pause   # Krypton.Runner.exe 须同目录（net48 隔离沙箱）
```

自建托管 hook DLL 用系统 `C:\Windows\Microsoft.NET\Framework64\v4.0.30319\csc.exe`（C#5 语法，无插值/`?.`/`nameof`），引用来自 GAC；csc 调用必须经 PowerShell 脚本（Git Bash 会把 `/nologo` 等开关转译为路径）。
