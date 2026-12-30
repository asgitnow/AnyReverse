# 03 · License 验证还原 / Keygen / 自定义密码学与 GPU 搜索

## 算法初始常量指纹

| 算法 | 初始常量 / 结构判据 |
|---|---|
| MD5 | `0x67452301 / 0xEFCDAB89 / 0x98BADCFE / 0x10325476` |
| SHA-256 | `0x6A09E667 / 0xBB67AE85 / 0x3C6EF372` |
| AES | S-box `0x63,0x7C,0x77,0x7B`；GF(2^8) 高斯消元找约化多项式 `0x11b`（反汇编立即数 `0x1b`） |
| Blowfish | `0x243F6A88`；RC5/TEA `0xB7E15163 / 0x9E3779B9` |
| ChaCha / XTEA | ChaCha `0x61707865`("expa")；XTEA `0xC6EF3720`；256B 表+swap=RC4、固定 64 轮=TEA/XTEA、32 轮+delta=XTEA |
| PRNG | Xorshift32 移位 `13,17,5`；Xorshift64 `12,25,27`；魔数 `0x2545f4914f6cdd1d`、`0x9e3779b97f4a7c15`；`.rodata` XOR blob 常见 `0x9E3779B9`/`0x85EBCA6B` + `rol32()` |

## 弱点分型决策树

```text
验证方程里的消息/密钥从哪来？
├─ 消息 = 攻击者可控输入的线性函数且无哈希绑定  → A 代数伪造（先编答案再倒推输入）
├─ 加密/解密对称且密钥 = 公开信息（机器码/用户名/固定串）→ B keygen 平凡
├─ 哈希无密钥且与数据同存                        → C 结构复构造
├─ 消息经哈希绑定、密钥真正私有                  → Patch 公钥 / 运行时 hook / 弱参数评估（光滑阶 → Pohlig-Hellman）
└─ 纯比较字符串/时间                             → 直接改存储
```

| 型 | 精确操作 |
|---|---|
| **A 代数伪造** | `H = U·2²⁴ + F·2¹⁶ + W` 且 `U` 自由；选 `u1,u2` 使 `r=canon(g^u1·Y^u2) mod q`、`s=r·u2⁻¹ mod q`、`H:=u1·s mod q`，反解 `U=(H−F·2¹⁶−W)·2⁻²⁴ mod q`。私钥路线先用 `q ∤ 2^176−1` 判死 Pohlig-Hellman |
| **B 密钥公开** | 对称变换且 key = SMBIOS UUID 等公开标识 → `keygen = encrypt(serial, serial)`；档位差异常为 bundle 内唯一 magic suffix（唯一性检索定位） |
| **C 无密钥自校验** | `Activation` = expiry‖created‖MD5(expiry‖created) 截断；Base32 → data(8B)‖MD5(data)(8B)，任意 data + 自算 MD5 即合法；变体比 `MD5 ⊕ 常量` + 末位掩码 |
| **加密信任边界** | 建 `Encrypt/Decrypt/Sign/Verify` 生产者—消费者矩阵：低权限通用加密接口为无授权解密消费者生成 capability（加密≠来源认证）；`ExecuteReaderAsync` 可跑 `UPDATE ... RETURNING` |

## 具体密文结构还原

- **分块自密钥 ROR/XOR**：文件为 `0x400` 整数倍 + 尾部 7B 周期，`plain[i] = ROR8(cipher[i], (3*i) mod 7) XOR cipher[0]`，旋转相位与掩码每 `0x400` 重置；用 SRAM 栈指针 + Thumb Reset Vector 作 crib，`ROL8` 逆变换全文件 round-trip；元数据串 `firmware_crc32` 不证明尾字段是 CRC32。
- **RC4 变体 KSA**：初值 `i=3, j=5`、步长 `i+=2`、`j=(j+state[i]+1)&0xFF`（教材为 `i=j=0`、`i+=1`、`j+=state[i]`）；按反汇编实际步进重写 keystream，`zlib.decompress()` 到 EOF 并双架构交叉验证。
- **同构循环 XOR 文本布局**：`key=blob[:key_length]`、`encrypted=blob[key_length:key_length+output_length]`、`plain[i]=encrypted[i]^key[i%key_length]`；AArch64 特征 `add x16,x1,#key_len; cmp w16,#output_len; ldrb/eor/strb`。

## 格/约束求解替代 GPU

线性矩阵约束 + 可打印 ASCII → SageMath LLL 约减 + CVP 最近格点（含模 `2^32` 两阶段）；单行布尔电路按分号切分转 Z3；VM 分块校验（3B=`2^24`）用 OpenMP 逐块顺序爆破、前块输出喂后块 key；ZipCrypto 已知明文用 `bkcrack`。

## GPU 搜索（CuPy + NVRTC）

判据：空间在 `10^9 ~ 10^14`、期望命中数 ≥1、每候选常数小步、验证逻辑已规格化。`cp.RawModule(code=KERNEL_SOURCE)` 直接编译 CUDA C 源码串，免 nvcc/MSVC。

- 160 位模算术用 3×uint64 little-endian limbs；`addmod` 必须处理进位：`sum=a+b; if (carry || cmp160(sum,q)>=0) sum=(carry ? sum+neg160(q) : sum)-q;`（裸加在 `2^160 ≤ a+b < 2q` 静默丢答案）。
- 布局 `PREFIX ‖ A自由字节 ‖ B被同余决定`，自由区连续扫描使 `B_next=(B−c) mod q` 每步一次大数减法；吞吐用 1/1000 空间实测外推（RTX 4060 锚点 ~4.5e10 cand/s，6.3e11 候选 ~14s）。
- 期望命中数与实际严重偏离时查失败字节直方图，换自选自由旋钮（如 `K` 由自选 `u1,u2 → H` 决定），而非加时间。

> 原始推导：`../../reverse-skill/skills/reverse-engineering/crypto-decode-tools.md`、`field-notes.md`、`gpu-key-search.md` 及 `field-journal/` 密码案例。
