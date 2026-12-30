# 13 · 前端调试、VM、补丁与差分专项

## CDP 断点与调用栈

`Debugger.setBreakpointByUrl` 须同时给 `lineNumber` 与 `columnNumber`（`column = idx - src.lastIndexOf('\n', idx + 1)`）；`result.locations.length===0` 表示落在字符串字面量；`Debugger.enable` 必须在 `scriptParsed` 监听器**之后**；XHR 断点对 `fetch` 站点暂停 0 次；`Network.requestWillBeSent.initiator.stack.callFrames` 提供 Playwright 缺失的调用栈。

## JS DSL VM 指令编码

零字节占比 `<1%` 为纯 JS VM，`>20%` 为 WASM 二进制；32 位指令 `opcode=d[7]&31`（bits0–4）、`subop=d[7]>>5&31`（bits5–9）、`operand=d[7]>>10`（bits10–31）；导出经模块注册中心 + `C[9]` 常量表 / `W(C[i],null,...)` 间接调用。

## Flutter AOT 字符串等长补丁

arm64 packed `[0x80|(len<<1)][chars]`、armv7 object `[len*2 u32le][chars]`；长串优先替换 JSON 键/插槽键，**API 路径字符串绝不替换**（404 → 非 JSON → `jsonDecode` `FormatException` 卡启动）；Windows 构建需 `cmd /V:ON` 延迟展开 PATH + `if(CMAKE_CXX_FLAGS)` 守卫。

## iOS FairPlay 离线解密

`fairplay-decrypt` 凭 16B 账号凭据离线解 SUPF v3/v5，SINF `priv` 448B 或 440B（末 8B 全零）；`decrypt.py` 需同目录 `transform` + `transform_const_data.bin`；`make transform` 只需 CommandLineTools，取凭据 `make all` 需完整 Xcode + `ldid`。

## 固件非标提取与二进制差分

- 非标 SquashFS 用 `sasquatch`；`ubireader_extract_files -p 131072 -l 126976` 指定非标 PEB/LEB；vendor 头 `HDR0` / `2A 23 24 5E` / `4D 5A 4F 41` / `27 05 19 56`；U-Boot `tftpboot 0x80000000 firmware.bin` → `save tftp` dump 解密后镜像。
- ghidriff 大文件加 `--max-section-funcs-analyze 8000 --max-section-funcs-full 800 --threaded` 防 OOM；BinDiff `similarity 0.5–0.95` 重点、蓝色新增块重点、`matched < 90%` 判对齐失败停止；`extract-vmlinux` 从 vmlinuz 还原。
- 跨版本符号迁移 YAML 严格 5 类：`found_vcall`（含 `vfunc_offset`）、`found_call`、`found_funcptr`、`found_gv`、`found_struct_offset`；虚拟调用槽禁止出现在 `found_struct_offset`；每次仅比 1 函数，锚点可靠性 导出 > 字符串引用 > 魔数 > 代码模式。

> 来源：`../../reverse-skill/skills/field-journal/`（CDP、Flutter、Go 等案例）、`dsl-vm-reverse/SKILL.md`、`firmware-pentest/references/extraction-methodology.md`、`patch-diff-exploit/references/diff-tools-comparison.md`、`binary-diff/SKILL.md`。
