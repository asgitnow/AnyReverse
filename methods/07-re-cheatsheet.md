# 07 · 跨架构 / 语言专用具体操作

## Go：剥离符号与混淆恢复

- **无 GoReSym 的 pclntab 恢复**：Go ≥1.24 `-trimpath -s -w` PE 报 `failed to locate pclntab` → 扫 `.gopclntab` magic `0xFFFFFFF1` 解析 pcHeader；`pclntab+72` 零填充时枚举候选偏移，按 `{entryoff u32, funcoff u32}` 严格递增 + funcoff 解出 `runtime.` 前缀暴力定位 functab，再用 `call rel32` 目标回查 functab 命名（含 `+offset` 内联）。
- **字符串精确配对**：Go 字符串为 `(ptr,len)` → `LEA` 紧跟 `MOV reg, len` 立即数配对（如 `mov [rax+8],0xf` 锁定 `len=15`）；跨节统一走 `pefile.va_to_off`，不用平坦 `VA-0x400000+0x1c00`；pclntab magic `0xFFFFFFF0`(Go1.16+)、`0xFFFFFFFB`(Go1.18+)。
- **Garble 三件套**：`GoReSym -t -d -p binary` → `GoResolver -binary ... -output resolved.json`（CFG 签名恢复标准库名）→ `GoStringUngarbler -i ... -o ...`；AES key 回溯 `crypto/aes.NewCipher` / `crypto/cipher.NewGCM` 第一个 `[]byte` 参数。
- **Go buildinfo 定位**：无命名节时按 program-header 顺序扫可写非执行 `PT_LOAD`（覆盖无节 PIE）；legacy 两词字符串描述符可跨相邻 loader mapping；无模块二进制的空 module 头在零初始化虚内存而非文件字节中。

## Rust：依赖元数据

cargo-auditable：zlib 压缩 JSON 在 `.dep-v0`（ELF/PE/WASM）或 `__DATA,.dep-v0`（Mach-O）；膨胀上限 `min(8 MiB, 64 × consumed_stream)`；0.4 记录含 `features`、0.5 移除；编译器 commit 从 `/rustc/<40-hex>/`（Windows 反斜杠变体）推断；PE `VirtualSize=0` 且 raw size == zlib 长度按 `FileAlignment` 取整时仅剥全零后缀；wasm32-wasip2 组件不支持。

## Ghidra headless postScript

`ExportDecomp.java` 不加 `package`；`getExternalEntryPointIterator()` 返回 `AddressIterator` 而非 `SymbolIterator`（类型错只报 "class could not be found" → 读 headless 日志开头真 javac 错误）；Windows 设 `$env:JAVA_HOME="<ghidra>\jdk-21..."` 与 `$env:KOTIK_GHIDRA_OUT`。

## IDA 接入与补丁计划

- 调试器工具默认隐藏：客户端 URL 加 `?ext=dbg` 且由 **GUI IDA**（非 headless idalib）承载，启用后 `tools/list` 探测版本相关工具名；静态任务不加 `ext=dbg`。
- `idb_open` output schema 校验 BUG（`Structured content does not match the tool's output schema`）→ 走 HTTP 直调；stock `idalib_supervisor` 单线程 `HTTPServer` 被长连接 GET `/mcp` 卡死 → 改 `ThreadingHTTPServer`。
- 补丁计划 JSON（`addr` + `asm`/`bytes`）先离线 `--dry-run`：`apply-asm-patch.py` 仅允许简单指令串/偶数长 hex，`FORBIDDEN_ASM` 拒绝 `[;|&<>$\n\r`]\`|rm\s|shutdown|reboot`；`--apply` 先试短名 `patch_asm`/`patch` 再回退 `idapro_*`；补丁后重反汇编并保存 IDB。

## 架构与驱动细节

- **AArch64**：NOP=`0xD503201F`（非 `0x90`）；PC 相对 `ADRP x0,#page; ADD x0,x0,#off`；返回地址 `x30(lr)`；主要 gadget `LDP x29,x30,[sp],#0x30; RET`；跳转表 `ADR/ADRP x1; LDRB w2,[x1,x0]; ADD x1,x1,w2,SXTB; BR x1`。
- **IOCTL 位域**：`device_type=(code>>16)&0xFFFF; access=(code>>14)&3; function=(code>>2)&0xFFF; method=code&3`（0=BUFFERED,1=IN_DIRECT,2=OUT_DIRECT,3=NEITHER）。
- **6502 递归下降**：Capstone ≥5 `Cs(CS_ARCH_MOS65XX, CS_MODE_MOS65XX_6502)` + 从 RESET/NMI/IRQ 向量出发、基本块去重、跟随 `bcc/bcs/jsr/jmp`、遇 `rts/rti`/间接 `jmp` 停；线性 sweep 在代码数据混排 bank 立即失步。

## 非 PE 格式判据

- AutoIt `EA05`=AutoIt3.00 / `EA06`=AutoIt3.26，EA06 头后 8B 即解密密钥（`autoit-ripper`）。
- `#@~^` = Microsoft Script Encoder（`screnc-decoder`）；VBA Stomping 仅余 P-Code；Excel 4.0 XLM `olevba --xlm` + `XLMMacroDeobfuscator`。
- PDF `pdfid -e` 对比 plain/hex 混淆关键字计数，`peepdf` r5/r6 AES 流。

> 原始推导：`../../reverse-skill/skills/field-journal/`、`go-rust-reverse/`、`ida-reverse/`、`reverse-engineering/references/nonpe-format-cookbook.md`；格式常量来源 `morluto/rea` 文档。
