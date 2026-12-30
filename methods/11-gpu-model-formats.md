# 11 · GPU 代码对象与模型文件格式

## CUDA / HIP / CCOB 容器

最小头长 16B（CUDA fatbin）、32B（Clang HIP bundle）、20B（CCOB）；仅认精确 `CCOB` 字节；CCOB v1 不存总长，由完整 zlib/Zstd 流界定范围（压缩数据内出现的 `CCOB` 文本是普通数据）；AMDGPU notes 仅按 ELF `os_abi` 选择：`64=amdhsa`（`amdhsa.kernels` v3+ MessagePack）、`65=amdpal`（`amdpal.pipelines`）、`66=mesa3d`（不支持）；CUDA OS ABI `0x33` + flags `0x41` 使用另一套架构字段布局。

## PTX / CUBIN

PTX 1.0–1.3 在方法体声明入口参数，1.4+ 用 entry parameter list；有效 target 取最高编号的 module 级 `.target`（含 entry 之后的指令，`compute_xx` ≡ `sm_xx`）；指针 `.align` 描述被指向内存；CUBIN kernel 无 `nv.info` 参数区记录即 0 参数/0 字节；独立 PTX 扫描 ≤16 MiB，`.version` 为首模块 token。

## GGUF 量化布局歧义

支持 LE v2/v3 与 BE v3（拒绝 BE v2）；Q8_1（ID 9）存在两种发布尺寸 40B/32 元素（b1500）与 36B（现代），同属 v3/quant version 2；K-quant ID 10–15 有 K64（24/28/38/46/54/76B per 64，补齐到 96/128/160/192/224/320B）与 K256（84/110/144/176/210/292B per 256）；IQ 扩展使 ID 16–25 存在多重含义；alignment 为任意 8 的正 UINT32 倍数；`general.file_type` 不编码 K64 选项或逐张量类型。

> 格式常量来源 `morluto/rea` 文档（`docs/gpu-code-objects.md`、`model-artifacts.md`）。
