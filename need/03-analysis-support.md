# 03 · 分析 / 自动化支撑

> 开源附链接，商业软件用户自行下载，支持 agent 接入的写「配置进 agent」。本机是否安装见 `../installed/paths.md`。

| 工具 | 性质 | 用途与配合 |
|---|---|---|
| Python 3 + [Capstone](https://github.com/capstone-engine/capstone) + [Unicorn](https://github.com/unicorn-engine/unicorn) | 开源 | 脚本化反汇编、局部函数模拟/解密 |
| [CuPy](https://github.com/cupy/cupy) + NVRTC | 开源 | 免 nvcc/MSVC 编译 CUDA 内核，大数模算术与约束过滤；见 [03-license-crypto.md](../methods/03-license-crypto.md) |
| [Playwright](https://github.com/microsoft/playwright) | 开源 | 浏览器自动化、前端加密行为验证 |
| **Pulse（特别重要，优先安装）** | 开源 · [jimmgreen/pulse](https://github.com/jimmgreen/pulse)（Apache-2.0） | 寻找工具链与配置时刻使用；MCP 需在 Pulse 软件内开启并做一次「始终允许运行调用」授权；配置进 agent |
| everything-cli（备用） | 开源 · [voidtools/ES](https://github.com/voidtools/ES)（MIT，`es.exe`）；Everything 本体为免费软件，用户自行下载 | Pulse 不可用时备用：`es.exe` 解压到 PATH（如 `%LOCALAPPDATA%\Microsoft\WindowsApps`），需 Everything 保持运行 |
| [Reqable](https://reqable.com/) | 商业软件，用户自行下载 | 抓包/HTTP 调试；配置进 agent |
| `checksec`、`objdump`/`readelf`/`nm`/`strings`、`file` | 系统自带 | 基础 ELF/PE 侦察与保护面检查 |
| [pwntools](https://github.com/Gallopsled/pwntools) + [GEF](https://github.com/hugsy/gef) / [pwndbg](https://github.com/pwndbg/pwndbg) | 开源 | Pwn 利用开发、ROP |
| [yara](https://github.com/VirusTotal/yara)、[binwalk](https://github.com/ReFirmLabs/binwalk)、[EMBA](https://github.com/e-m-b-a/emba) | 开源 | 恶意样本规则匹配、固件提取 |
| [nmap](https://github.com/nmap/nmap)、[Nuclei](https://github.com/projectdiscovery/nuclei)、[SQLMap](https://github.com/sqlmapproject/sqlmap)、[FFUF](https://github.com/ffuf/ffuf)、[Hashcat](https://github.com/hashcat/hashcat)、[Hydra](https://github.com/vanhauser-thc/thc-hydra) | 开源 | 授权渗透侦察与验证 |
| [ghidriff](https://github.com/clearbluejar/ghidriff)、[Diaphora](https://github.com/joxeankoret/diaphora)、[bkcrack](https://github.com/kimci86/bkcrack) | 开源 | 补丁差分、符号迁移、ZIP 已知明文攻击 |
| BurpSuite / anything-analyzer / jshookmcp | 商业 / 开源按需 | Web 抓包、CDP、JS hook；配置进 agent |
| Docker 一体化分析环境 | 开源 · [Dockerfile](https://github.com/zhaoxuya520/reverse-skill/blob/main/docker/Dockerfile) | Kali rolling + apt/pipx 工具集执行壳；商业工具宿主自装 |
