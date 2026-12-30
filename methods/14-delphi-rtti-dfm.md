# 14 · Delphi RTTI / VMT / DFM 闭环

> 工具：DelphiHelper（[eset/DelphiHelper](https://github.com/eset/DelphiHelper)）+ IDR / idr-cli（[crypto2011/IDR](https://github.com/crypto2011/IDR)、[IDR64](https://github.com/crypto2011/IDR64)）；本机路径见 `../installed/paths.md`。

## IDA 侧结构恢复（DelphiHelper 1.26）

IDA 打开目标时勾选 **Load resources**（或命令行 `-R`），等待 autoanalysis 完成后使用：

| 快捷键 | 操作 | 具体产出 |
|---|---|---|
| `<Alt-Shift-E>` | EP Finder：搜 `CreateForm` / `InitExe` / `InitLib` 引用 | 输出窗口列出候选入口函数 |
| `<Alt-Shift-R>` | VMT Parser：光标置于 VMT 起始地址再按；VMT 由 `mov <reg>, <VMTStructureOffset>; call CreateForm/CreateObject` 的最后参数定位 | `%ObjectName%_Fields` 枚举（`%ObjectName%_%FieldType%_%FieldName%`）、`%ObjectName%_Self` 结构（含全部继承字段）、`%ObjectName%_VMT` 结构（`%MethodName%_%MethodOffset%`）、Method Table（含事件 handler）；IDA `<M>` 命名枚举常量、`<T>` 映射结构偏移 |
| `<Alt-Shift-F>` | DFM Finder：扫资源段所有 DFM，并对关联 VMT 自动跑 VMT Parser | Delphi Form Viewer 树：粗体节点=定义了事件（点蓝色 Event 直达 handler），绿色节点=内嵌二进制，dump 至 `%IDAWorkingDirectory%\_extracted_<BinaryFileName>\`；点根 Form 节点跳其 VMT |
| `<Alt-Shift-S>` / `<Alt-Shift-A>` | IDR KB Loader：仅 `SysInit`/`System` 或选中单元 | 加载 `%APPDATA%\Hex-Rays\IDA Pro\plugins\DelphiHelper\IDR_KB\` 下 KB 签名（需 `py7zr`；`IDR` 的 `kb2005..kb2014.7z`、`IDR64` 的 `syskb2012/2013/2014.bin`） |

## IDR 侧整体还原（idr-cli modern）

```bash
idr-cli analyze <file> --version 7 --kb-dir <KB目录>        # 19 步流水线；stdout JSON: status/delphi_version/units/classes/forms
idr-cli info <file> --quick --kb-dir <KB目录>               # 仅 PE 元数据
idr-cli export <file> --format lst,idc,pas,idp --out <DIR> --version 7 --kb-dir <KB目录>
idr-cli export <project.idp> --format lst --out <DIR> --kb-dir <KB目录>   # .idp 输入跳过重分析
```

- stdout 为 JSON 摘要，stderr 为 `INFO:` / `ERROR:` 进度，退出码 0 成功；`--verbose` / `--log-file` 提供全局日志。
- 反汇编默认 Zydis 后端（`-DIDR_DISASM_BACKEND=zydis|win32`），无需 `dis.dll`；`.lst` 为符号反汇编列表、`.idc` 回填 IDA、`.pas`+`.dfm` 为工程骨架、`.idp` 保存项目（含 ClassTree 继承树与 RTTI/VMT 类型）。
- Legacy `Idr.exe --cli` 需要 C++Builder 重编译才生效，仓库内 `bin\Idr.exe` 仅为旧 GUI 版。

闭环顺序：`idr-cli analyze` 获取单元/类/表单全貌 → `export --format idc` 回填 IDA → DelphiHelper 在 IDA 中按 DFM 事件直达 handler 并解析字段/虚方法偏移 → `export --format pas` 导出工程骨架。
