# 02 · Bytenode `.jsc` / V8 Code Cache / Electron Fuse

## jsc2js + View8 静态反编译

工具：patched `d8.exe`（内置 `loadjsc()`）+ `View8`，按目标 V8 版本分目录；上游 [xqy2006/jsc2js](https://github.com/xqy2006/jsc2js)、[View8](https://github.com/suleram/View8)。

**工作流经验**：先从宿主 exe 读出精确 V8 版本（第四位 build/patch 必须一致）→ 用 GitHub API 查对应 release tag 确认资产存在 → 按版本号分目录存放（`dist/jsc2js/bin/<V8版本>/`），多版本并存、不互相覆盖；`snapshot_blob.bin` 与 `d8.exe` 同目录。

```bash
# ① 版本从宿主 exe 取，精确到第四位
grep -aoE '[0-9]+\.[0-9]+\.[0-9]+\.[0-9]+-electron\.0' <host>.exe | sort -u
# ② GitHub API 查精确版本对应，下载匹配版本 patched d8
curl -s https://api.github.com/repos/xqy2006/jsc2js/releases/tags/<V8版本>
curl -L -o d8.zip "https://github.com/xqy2006/jsc2js/releases/download/<V8版本>/d8-<V8版本>-windows.zip"
unzip d8.zip -d dist/jsc2js/bin/<V8版本>/
# ③ 反汇编 + 重建
dist/jsc2js/bin/<V8版本>/d8.exe -e "loadjsc('app.compiled.dist.jsc')" > app_dis.txt
python dist/jsc2js/View8/view8.py --disassembled app_dis.txt app_decompiled.js
```

兼容层规范化 Electron 宿主差异、跳过 version/source/flags 三个哈希，但保留 magic/checksum/长度检查；仅适用于 Electron 宿主生成的 `.jsc`。反汇编文本每条指令带原始字节 → 搜索指令头字节在 asar 中定位，做等长替换（如 `DivSmi.ExtraWide 86400000` 10B → `LdaZero`×10 `0c`×10）；记录 jsc 偏移 → asar 偏移映射。明文入口 js 常受原生完整性校验，而 `.jsc` 往往不在校验范围。

## V8 Code Cache 头布局

Magic 高半 `0xc0de`；payload 长度字段随版本迁移：`0x10`（6 词/24B，V8 8.8–11.7）→ `0x14`（7 词/28–32B）→ `0x30`（56/60/64B，32B source 字段）→ `0x04`（16.0.141.27）。同 major.minor 的不同 patch（如 15.6.75.60 与 .113）布局也可能不同。`code_cache_source_hash_sha256` 用对 flags + 字符串头 + 源码的摘要填满 32B source 字段，不是源码文件 SHA-256。

## Electron Fuse 线格式

32B 哨兵，字节 `0x30`=disabled、`0x31`=enabled、`0x72`=removed。wire v1 index 3 为 `EnableNodeCliInspectArguments`，v2 index 3 无名且不参与 Inspector 推导；32 位 universal Mach-O 可在 fat-arch 表后立即藏一条 ARM64 slice；嵌入式 ASAR 完整性仅在 macOS/Windows 执行。

## ABI 容器与动态探针

宿主 Node 加载 `.jsc` 失败时，用样本自带 Electron + `$env:ELECTRON_RUN_AS_NODE='1'`（配 `$env:__COMPAT_LAYER='RunAsInvoker'`）执行探针，绕开 V8/Node ABI 绑定。mock 矩阵：`app.whenReady/on/quit`、`BrowserWindow`、`ipcMain.handle/on`、`shell`、`session`、`webContents`，加 `--run-timeouts` 禁用定时器/看门狗/`process.exit`。

更新链五元组 fixture：`--update-url='http://127.0.0.1:<port>/update.zip'` 驱动 handler，记录 `source URL → downloader → archive path → extractor → spawn 参数`；双签名 DLL 用 `signtool verify /pa /all /v` 逐签名核验。

> 原始推导：`../../reverse-skill/skills/field-journal/2026-07-22_electron-bytenode-privileged-update-chain.md`、`../../reverse-skill/skills/reverse-engineering/references/jsc2js-bytenode.md`；格式常量来源 `morluto/rea` 文档。
