# 10 · Windows / ELF / 内核元数据格式

## Windows Prefetch

`SCCA` + 版本 DWORD，或 `MAM` 压缩包装（第 4 字节 `0x04`=8B 头、`0x84`=12B 头，MAM 解码不支持）；84B 公共头先于版本校验；可执行路径哈希在 `0x4c`，运行次数在 `0x90`(v17)/`0x98`(v23)，最后运行 FILETIME 在 `0x78`(v17)/`0x80`(v23)；v26 未压缩，v30/31 为 MAM 包装。

## NTFS `$MFT` / `$UsnJrnl:$J`

`FILE` 魔数 + 42B 记录头；sector fixups 仅在 scratch 副本中还原；`$Attribute_List` 扩展记录链接需同时校验精确 record/sequence 身份、已验证 fixup、匹配基引用、属性类型/名称/ID 与最低 VCN；成对采集须来自同一卷并逐页校验摘要。

## ELF `.eh_frame` unwind ranges

长度字 `0xffffffff` → 64B 扩展长度，但 CIE ID 与指针仍为 4B；`DW_EH_PE_omit`(`0xff`) FDE 计数是 GNU ld 无法构造搜索表时的正常输出；`DW_EH_PE_datarel` 在 `.eh_frame_hdr` 相对头地址，在 `.eh_frame` 相对 `DT_PLTGOT`/`.got.plt`。

## ELF FDO / Android notes

`.note.package` type `0xcafe1a7e` 存 JSON 对象，`.note.dlopen` type `0x407c0c0a` 存 JSON 对象数组，要求 NUL 结尾 UTF-8、仅 NUL 填充、键唯一；旧版 Android API-24 NDK note 用 4B descriptor，完整 pair 为 132B；`PT_NOTE` 与 `SHT_NOTE` 独立检查，同一条 note 可出现两次。

## Linux 内核模块

签名 trailer 以 28B 魔数 `~Module signature appended~\n` 识别；静态读 `.modinfo`、经典/扩展版本 CRC 与原始导出 CRC 表区间，导出符号 CRC 来自 `__versions` 符号表。

> 格式常量来源 `morluto/rea` 文档（`docs/guides/native/windows-prefetch.md`、`ntfs-metadata.md`、`elf-unwind-ranges.md`、`elf-notes.md`、`kernel-modules.md`）。
