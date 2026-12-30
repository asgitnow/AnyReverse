# 工作流建议（可选，非强制）

> 只是一条轻量的经验路径，不设门禁、不要求生成工件、不要求按固定顺序执行。参考 `morluto/rea` 与 `zhaoxuya520/reverse-skill` 的实践后简化而来。

```text
1. 先判局面   DIE（diec -j）识别语言/编译器/壳/打包格式；节区名、熵与 EP 特征交叉验证
2. 选工具链   按判定的技术栈查 need/，再用 Pulse MCP 对照 installed/ 确认本机路径与 agent 接入
3. 静态优先   语言专用元数据/符号恢复 → 反编译导出（ilspycmd / jsc2js / IDR / VBLens / DelphiHelper …）→ 读逻辑与常量
4. 必要时动态 x64dbg / Frida / IDA GUI / WinHex 下断、读内存、做 oracle 闭环；大文件 IDA 卡顿可换 Binary Ninja
5. 卡住就换路 静态↔动态、IDA↔BN↔Ghidra、数据层伪造↔运行时 hook↔IL 补丁；不在单一路径上硬磕
6. 效果不佳时 先自行寻找：网络搜索 / GitHub API 搜索新工具、新版本、社区解法；找到有效方案后再按需补进 need/ 与 methods/
```

用时较长的操作请设置超时，不死磕某个较慢方法，灵活切换

**注意**：本项目不可能始终包含所有最佳工具，也不一定会随每个新版本即时更新。遇到识别不出、反编译效果差/看不懂、脱壳失败或工具过时的情况，**先自行搜索（网络搜索 / GitHub API 搜索）**，然后经过实战验证补充回来。

具体命令与稀缺操作见 [methods/README.md](methods/README.md)。
