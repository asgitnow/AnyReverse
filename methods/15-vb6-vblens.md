# 15 · VB5/6 原生反编译闭环（VBLens / vb6dec）

> 工具：VBLens 1.1.0（[SoWhatNaniv/VBLens](https://github.com/SoWhatNaniv/VBLens)，MIT）、vb6dec（[teepean/vb6decompiler](https://github.com/teepean/vb6decompiler)，GPLv3）；本机路径与 agent 接入见 `../installed/paths.md`、`../installed/mcp-config.md`。

## 只读反编译与工程重建

- **VBLens**：对 `.exe`/`.dll`/`.ocx` 只读分析（不运行目标），识别 VB5/6 native 或 p-code；内置 stdio MCP 引擎 `vblens-mcp.mjs`，配置进 agent 后按 `vb_open_file` → `vb_search_code` / `vb_list_strings` / `vb_search` → `vb_list_procedures` / `vb_get_procedure_info` / `vb_get_xrefs` / `vb_list_objects` → `vb_decompile` / `vb_decompile_object` 取源码级伪代码与调用关系。
- **vb6dec**：`vb6dec <target.exe> --detect` 先判 VB6 与 native/p-code；`vb6dec <target.exe> -o <DIR> --vb6-dir <VB6文件目录> --ocx-dir <OCX目录>` 输出可用 VB6 打开的 `.vbp` 工程（File > Make 重建）。需 VB6 的 `VB6.OLB` 等文件（未安装时可拷贝其目录）；VB5、p-code、加壳样本会被拒绝而非错误反编译；大型目标可达十分钟与数 GB 内存。

## VB6 运行时与字符串编码判据

- 识别 `MSVBVM60.DLL` 导入与 `__vbaStrCmp`、`rtcHexBstrFromVar`、`rtcHexVarFromVar`、`rtcGetPresentDate`(ord546)、`rtcPackDate(1970,1,1)`(ord538，值 25569)、`__vbaVarSub/Mul/CmpLt` 等 thunk；配合 `pefile` / `capstone` 解析 IAT thunk 与 Binary Ninja HLIL 交叉定位调用点。
- **CryptoAPI 输入是 UTF-16LE BSTR 字节，不是 ANSI**：`CryptCreateHash(CALG_MD5=0x8003)` → `CryptHashData(UTF16LE(K))` → `CryptDeriveKey(CALG_RC4=0x6801, hHash, 0, &hKey)` → `CryptEncrypt`/`CryptDecrypt` → `rtcHexVarFromVar(...,16)` 大写十六进制，即 `RC4Hex(P,K) = UPPER_HEX(RC4(UTF16LE(P), MD5(UTF16LE(K))))`。
- `Hex$(BSTR 指针)` 返回的是指针数值的十六进制串，不是字符串内容；对 `App.Path` 取 `Hex$` 得到的 8 位十六进制值常被用作许可派生输入（与安装路径绑定）。
- 日期比较常见 `(rtcGetPresentDate() − 25569) * 86400`；字符串与数值混比在 `On Error Resume Next` 下恒为 True，是状态字判定的关键。

## 多路径授权状态闭环

VB6 窗体对象偏移（如 `+0x34`）常作为单一激活状态字，多条独立路径可能互相覆盖，需按 `Form_Load` 的实际调用顺序确定最终生效路径：
1. 注册表路径：读主许可值与到期值，计算 `RC4Hex(Hex$(App.Path BSTR), key)` 比对；随后调用 `Pause`（vtable `+0x7CC` 指向的方法）读取 `Hash` 并做日期比较，可能把状态字重置为未激活。
2. `<AppPath>\license.*` 路径：读 INI `[License]` 段，同样计算许可值并比较到期值；通过后直接把状态字置为激活。
3. 激活码自校验：去横线后固定长度与前缀，`code[:10] + RC4Hex(子串, key)[:15]` 或 `[-15:]` 拼接出档位对应的码。
4. 在线激活响应：解析令牌字段并落盘，可能覆盖自建本地状态；未收到响应时早退，不触碰本地文件与注册表。

闭环顺序：VBLens 反编译出伪代码 → 提取 `RC4Hex`/`Hex$`/状态字精确式 → 纯 Python 等价实现与 Win32 CryptoAPI 逐字节对照 → 构造产物 → 真实程序界面与正负样本验证。反编译源码为准纠正纯静态汇编对字节序（ANSI/UTF-16LE）的误判。
