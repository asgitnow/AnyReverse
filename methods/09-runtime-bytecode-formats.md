# 09 · 运行时与字节码容器格式

## Unity / IL2CPP / UnityFS

- **IL2CPP metadata**：magic `0xFAB11BAF`；版本 24/27/29/31/39，`stringLiterals.offset` 分别为 264（v24，另有两版 272B 布局 `24.0`/`24.1`）、256（27/29/31）、380（39）；v39 从 interface-offsets/type-definition 记录推导类型索引宽度，24–31 固定 4B；v108 只给部分头与受限字符串观察。
- **native 方法链接**：PIE 二进制清零多数指针槽 → 从 `R_AARCH64_RELATIVE`/`R_X86_64_RELATIVE` 与 Android APS2 `DT_ANDROID_REL`/`DT_ANDROID_RELA`（APS1 拒绝）恢复；`codeGenModulesCount` 为 4B + 对齐填充，后接 8B 指针；剥离时用唯一 RIP 相对 LEA 或相邻 `adrp`+`add` 回查模块数组；`arm64e` 用 `lipo -info` → `lipo -thin arm64e -output thin-arm64e` 隔离。
- **UnityFS**：`UnityFS\0` 版本 6–8（v9 块表不同）；`0x200` 位随引擎版本含义不同（`flags=0x243` 在 `2019.4.20f1` 表示加密、`0.0.0` 为不支持布局、`2021.3.32f1c1` 为对齐填充）；codec none/LZMA/LZ4/LZ4HC（code 4 不支持）；目录 flag bit0=`directory`，flags `0`/`4` 为空文件。

## Godot PCK

`GDPC` 固定头长 84B(fmt1)/96B(fmt2)/104B(fmt3–4) + 12B EOF trailer 定位内嵌包；fmt3/4 flag bit4=`GDDL` delta 负载、flag2=removal 记录；16 个保留头字须为 0；成员 MD5 全零表示「无完整性声明」；`res://` 前缀在 4.3 导出中存储、4.4.1 起剥离。

## Node SEA / Bun / Deno 单文件运行时

- **Node SEA**：`PT_NOTE` 权威于 `SHT_NOTE`（注入器留陈旧节项）；64B LE 布局 v24.10.0（exec-argv 扩展）与 v25.7.0（main-code-format 字节）；48B 哨兵扫描**含资产区的所有字节**，`LC_ALL=C grep -aobE 'NODE_SEA_FUSE_[0-9a-f]{32}:[01]' app`。
- **Bun standalone**：无版本字段，仅 36B(1.3.3)/52B(1.3.9) 记录形态；`flags` bit13 `HAS_LINKED_BYTECODE_PAYLOAD`(1.4.3+) 让模块字节码指针嵌套到同一共享负载；末尾 16B 窗口含 10–15 个匹配哨兵字节即截断 trailer。
- **Deno compile**：载体为 Mach-O `__SUI` 中的 `d3n0l4nd`、Intel Mach-O `<~sui-data~>` trailer、ELF `SUI` note type `0x53554901` + name `d3n0l4nd`、PE `RT_RCDATA` `D3N0L4ND`；8B 起止标记 `d3n0l4nd`，两处冲突 section 不合并。

## Python / Ren'Py / Lua / wxapkg / SWF / Image4

- **CPython `.pyc`**：magic `3410` 在 3.8.0a4 与 3.8.0b1 间歧义（对负 `co_stacksize`/`co_flags` 拒绝处于相反两侧）；3390/3391 用 12B 头；folded slice 常量要求 magic ≥3608；3.14=3627、3.15=3666；PEP 552 `check_source` 仅适用于 hash-based pyc；CPython loader 忽略尾部附加字节。
- **Ren'Py `.rpa`**：`RPA-` v2.0/3.0，v1.0 索引在独立 `.rpi`；v3.0 用 `index_key` 混淆每对 offset/length（只混淆索引，不加密文件）；压缩 pickle 索引按指令数据读取而不 unpickle；每个存储文件前有 `Made with Ren'Py.` 标记。
- **Lua bytecode**：`\x1bLua` `0x51`–`0x54`（头长 12/18/33/31B）vs `\x1bLJ` `0x01`(2.0)/`0x02`(2.1) + `BCDUMP_F_BE=0x01`；5.3/5.4 无字节序标志，从 `LUAC_INT` 校验推断；LuaJIT 原型按自底向上写出（子先于父），ULEB128 ≤5B + `0x00` 结束哨兵；5.2 子源名在子块之后的 debug 块。
- **wxapkg**：明文 18B BE 头以 `0xBE` 起、含 `0xED` + 成员计数；`index_length` 可含或不含 4B 成员计数（故 `18+index_length` 可能跳过首个数据 4B）；加密 PC 包以 `V1MMWX` 起；`/pages/home.js` 与 `pages/home.js` 会碰撞。
- **Flash SWF**：`FWS`(明文)/`CWS`(zlib)/`ZWS`(LZMA，SWF 13+)，17B 头；ZWS 的 4B 压缩长度不含 5B LZMA 属性字节、只计 17B 头之后的字节。
- **Apple Image4 DER**：DER SEQUENCE 首元素为 IA5String `IM4P`/`IMG4`/`IM4M`；IM4P 可选字段按位置排列（keybag → compression SEQUENCE `{INTEGER algorithm, INTEGER size}` → `PAYP` `[0]`）；algorithm `1`=LZFSE（`bvx2`/`bvx1`/`bvxn`/`bvx-`），`complzss` 在偏移 12 存 BE 未压缩尺寸。

> 格式常量来源 `morluto/rea` 文档（`docs/il2cpp-metadata.md`、`unityfs.md`、`godot-pck.md`、`node-sea.md`、`bun-standalone.md`、`deno-standalone.md`、`python-pyc.md`、`guides/artifacts/renpy-archives.md`、`guides/artifacts/lua-bytecode.md`、`wxapkg.md`、`guides/artifacts/swf-artifacts.md`、`guides/apple/image4-containers.md`）。
