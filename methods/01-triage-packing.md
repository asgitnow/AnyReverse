# 01 · 查壳、脱壳与商业保护

## 熵地图与加密判据

- **64 KiB 滑窗熵图**：定位低熵岛与 6 字节/条代码块映射表（`u32 RVA + u16 flag`）、REX+push/pop 变形 stub、尾部 RVA 区间表。
- **加密三件套**：Shannon ≥ 7.99；可打印 ASCII 占比对比理论值 37.11%；重复 16B 块数。
- **满熵区魔数误报判据**：60 MB 均匀随机数据中任意 2B 魔数期望命中约 960 次、3B `UPX` 必然偶发命中 → 必须加入「期望命中数」对照 + 熵/重复块交叉验证。`rabin2 -I` 的 `cmp.csum` 与 PE 头 checksum 对比可识别壳重建头部；`rabin2 -z` 对满熵节输出全作噪声。
- **PE 解析细节**：PE32+ `ImageBase` 用 `<Q`（误用 `<I` 得 `0x40000000` 而非 `0x140000000`），subsystem 读 2B；`pefile 2024.8.26` 移除 `DIRECTORY_TYPE` → 按 20B `IMAGE_IMPORT_DESCRIPTOR` 手工解析。
- **PE Authenticode**：`IMAGE_DIRECTORY_ENTRY_SECURITY` 是文件偏移而非 RVA；type-2 `WIN_CERTIFICATE.dwLength` 可含 8B 对齐填充，但 CMS 哈希排除该填充，条目四舍五入长度之和须等于安全目录大小。
- **crib-drag 反证**：以 PE 头已知明文 `4D5A9000 03000000 04000000 FFFF0000` 异或反推密钥流后，必须校验「全量解密后熵仍≈8 且 `e_lfanew` 处不是 `PE\0\0`」，否则是把位置相关/多表 XOR 误判为固定周期 XOR。
- **内嵌主程序定位**：把资源节自定义条目体积与目录内文件体积逐一比对。

## 工具非直觉用法

- **Windows 非 ASCII 路径**：`rabin2` 报 `Cannot open file` 且路径乱码 → 复制纯 ASCII 副本并核对 SHA-256；符号化用 `r2.bat -2 -q -e scr.color=0 -c "izz"`，不用 `r2.exe`。
- **Rizin 裸镜像映射**：传 `-n -m 0x08000000`（`base_address`），否则 AVR loader 关 `io.va`（读全 `0xff`）、BIOS loader 重映射；`-b` 是位掩码，ARM 上 `-b 17`/`48` 静默接受并把 Thumb 当 ARM32 解码且退出码 0；被拒命令退出码也为 0，只靠四行 `ERROR:` stderr 判别。ESP32 `0xE9` 多段镜像：`e io.va=true; om-*; om 3 <addr> <len> <data-off> r-x <name>` 逐段映射。
- **IAT 重建**：x86 用 ImportREC，x64 用 Scylla；按 TLS 回调→EP→敏感 API→ExitProcess 四级断点，ExitProcess 触发即 dump 内存；静态 15 分钟无关键路径转动态、动态 200 条指令无线索回静态。

## PyInstaller CArchive

`MEI` cookie `4d 45 49 0c 0b 0a 0b 0e`（常见 24B，v2.1 为 88B）在**末 16 MiB** 搜索以兼容尾部代码签名；`PYZ\0` 17B 头 + marshal 目录；合成 16B `.pyc` 头须所有同级 PYZ magic 与 cookie 版本一致；非空 `pyimod00_crypto_key`（类型 `m`/`M`）标记加密 PYZ。

## Enigma Protector 5.x

**识别**：EP RVA 落在最后一个匿名节；8–9 个零名 RWX (`0xE0000040`) 节，若干节熵 8.00、`RawSize << VSize`；导入表每 DLL 仅 1 函数，真实导入靠运行时 `GetProcAddress`；首次运行创建 `HKCU\Software\Enigma Protector\<id>`；Nag 文案磁盘不存在。

**解包链**（偏移/密钥逐 build 变化，从 stub 动态提取）：
```text
1. loader stub XOR-8/32 自解密（EP 寄存器给 key+length）
2. XOR-32 payload 解密
3. aPLib 变体解压到超大节（可达 40x+）
4. E8/E9/FF25 call-fixup  ← dump 保护；不重放则 dump 不可运行
5. stub 区嵌套第二轮 XOR
6. DIR64 重定位（ImageBase 故意错位，如 0x140000001）
7. LoadLibraryA/GetProcAddress 解析导入
8. 跳 OEP
```

**分析面**：原始 EXE 的 IDB 是压缩数据，搜字符串/常量命中 0 → 分析解压后镜像；做导入表/DLL 劫持规划则读磁盘原文件（Enigma 会清零内存 IAT 再重建）。

**决策边界与补丁**：找导出 API stub 表（连续 `jmp` thunk 指向 `push imm32; jmp vm_dispatcher`，固定 10B `68 <imm32(entry idx XOR const)> E9 <rel32>`）。先找只取决于一个 API 返回值的决策边界，做最小内存补丁验证，再决定是否值得 keygen / 反虚拟化。管理员目标 `OpenProcess` 失败 (err=5) → `CreateProcessW(CREATE_SUSPENDED)`；轮询 stub 首字节等解包完成（~0.05s），原地写 `mov eax,1; ret` + nop（10B 等长）；5.x 不自检 stub。禁止在 VM handler 区下软件断点（会话丢失留下裸 `int3` 杀进程）。

**DLL 劫持持久化**：读磁盘原导入表 → 排除 `KnownDLLs` → 挑导出少且全按名的 DLL（如 `version.dll`）→ 不能用 PE forwarder（会解析到自己并递归），改用绝对路径 `LoadLibraryA` 真模块 + 占位导出 `mov rax,imm64; jmp rax`；编译加 `/OPT:NOICF`（否则相同占位函数折叠到同一 RVA）；占位函数不能是 static。`DllMain` 早于解包，用后台线程 `__try/__except` 保护读轮询补丁时机。

> 原始推导：`../../reverse-skill/skills/field-journal/2026-11-11_windows-pe-packed-entropy-map.md`、`2026-10-04_enigma-5x-unpack-vm-license-patch.md`；格式常量来源 `morluto/rea` 文档。
