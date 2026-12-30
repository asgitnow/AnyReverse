# 16 · Excel-DNA XLL 插件授权与本地状态

> 适用：Excel-DNA 构建的 `.xll` + `.dna` 托管插件，授权逻辑位于独立托管 DLL，本地状态存于 `%APPDATA%\<应用名>\UserSetting.xml`（XmlSerializer 读写）。与 KoiVM 反虚拟化正交，见 [06-dotnet-recovery-mcp.md](06-dotnet-recovery-mcp.md)。

## 启动与校验链

`AutoOpen → GetUserSetting() → ValidActivateState() → IsVerifyActivateCode(RegActivateCode, out info) → VerifyAuthorizationCode(code, out info, HardwareIDType, index)`；纯本地校验，启动不访问服务器。写入 `UserSetting.xml` 时以 UTF-8 BOM 保存（PowerShell 5.1 读中文注释需 BOM），保留其他字段（Python/R 路径等）并先备份。

## 密钥与明文格式（反虚拟化后提取）

```text
GetHash(s) = SHA256(UTF8(s)) 大写十六进制串前 32 字符（32 个 ASCII 字节）
AES Key = UTF8(GetHash(key)[0:32])     // AES-256
AES IV  = UTF8(GetHash(key)[8:24])     // 16 字节
Mode = CBC, Padding = PKCS7, 输出 Base64
```

- 密钥按 `index` 选择：`index==0` 用独立固定串，其他 `index` 用「固定前缀 + index 十进制字符串」（不同 index 是独立密钥域，换 index 时所有密文块变化）。
- 硬件哈希：`Base64(user)|SHA256(McInfo.ToString())`，其中 HDD 类型时每项硬盘指纹单独 SHA256；硬件串以 `;` 连接启用项，非空才取 SHA256（64 位大写 hex）。
- **激活码明文 3 段**：`Base64(user)|硬件哈希(64 hex)|有效期字符串`（`yyyy-MM-dd HH:mm:ss`）；**注册码明文 2 段**（无有效期段），把注册码喂给激活码校验器会在取第 3 段时 `IndexOutOfRangeException`。
- 单字符扰动 oracle：破坏用户段或日期段会分别泄漏用户名/有效期字段与「已过有效期」文案；尾部区块损坏时解密返回空串并走干净「未激活」分支。

## 防回拨时间与异步复检

```text
GetActiveTime(Time) = max(DateTime.Now, Time,
    HKLM\SYSTEM\CurrentControlSet\Control\Windows\ShutdownTime (FILETIME),
    HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\NetworkList\Profiles\* 的 DateLastConnected,
    WebTime)
```

`WebTime`：先 `InternetGetConnectedState` 判联网，再对若干固定站点发 `HEAD`（2 秒超时、不跟随跳转），取 `Date` 响应头 `ToLocalTime()`，返回 `max(DateTime.Now, webTime)`。仅在 `valid` 为真时启动 `Task.Factory.StartNew` 异步复检：当网络时间晚于有效期，把闭包副本 `valid=false` 并设置 `PWD` 为错误密钥（导致 `GetPassword` 解出空值），但已赋值的 `Verified` 字段不受影响。

## 闭环验证

纯 Python 复现 `GetHash`/AES 派生并用原始 DLL 导出函数交叉验证；进程内 C# harness 加载原始 DLL 调用 `VerifyAuthorizationCode(code, out info, IDType, index)` 与 `IsActivated()`，只改内存字段、不写文件/注册表即可确认 `info` 文案与结果一致。
