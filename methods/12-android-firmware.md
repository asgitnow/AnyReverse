# 12 · Android 与固件容器格式

## Android OTA payload / APK 签名

- **OTA `CrAU` v2**：24B 头，`minor_version=0` 为全量、`>0` 为增量；重复 `PartitionInfo` 按 protobuf 规则合并（后出现的仅含 size 的消息不抹除先前声明的 hash）；操作码 `REPLACE`/`ZERO`/`REPLACE_BZ`/`REPLACE_XZ`/`REPLACE_ZSTD`/`SOURCE_COPY`/`BSDIFF`/`PUFFDIFF`/`ZUCCHINI`/`LZ4DIFF`，重建限于 REPLACE/ZERO/REPLACE_ZSTD 且新尺寸 ≤32 MiB。
- **APK v1 签名**：`.SF` + `.RSA`/`.DSA`/`.EC` 在 `META-INF/` 下大小写敏感、任意深度；Java UTF-8 解码产生 U+FFFD（与 WHATWG 对 `ED A0..BF` 编码代理项不同）；classic EOCD 16B 计数使 apksig 仅读前 65,535 条目；v1 `subjectKeyIdentifier` SignerInfo 被 apksig 拒绝；`matches_apk: true` 仅表示声明摘要自洽，不是签名验证；verity `0x0421`/`0x0423`/`0x0425` 不读。

## ESP32 镜像与 NVS

`0xE9` app 镜像 24B 头 + 1–16 段（入口偏移 4、首段数据在 `0x20`，每段以 8B addr/len 开头，chip-ID 描述符区分 Xtensa/RISC-V）；`esptool image-info` 的 `File offs` 是段头偏移（数据 +8）。NVS 4096B 页，v1 `0xff`/v2 `0xfe` 格式字节，页状态 `corrupt=0xfffffff0`，头/项/负载均为 `esp_rom_crc32_le(0xFFFFFFFF, …)`，v2 用 `BLOB_IDX`+`BLOB_DATA` 多块 blob。

## MCUboot / UBI / Switch / Intel HEX

- **MCUboot**：头魔数 `0x96f3b83d`（legacy v1 `0x96f3b83c` 拒绝），32B 头；保护 `0x6908` 与未保护 `0x6907` TLV 区；摘要覆盖 `header + payload + protected_tlv`；`SEC_CNT`(`0x50`) 首次出现优先；`ENC_*` `0x30..0x34`；内联 TLV 上限 128 条。
- **UBI**：`UBI#` EC 头要求有效 CRC 与 version 1；PEB 尺寸在 512B 网格上推断，若更小约数也成立或网格外 EC 头暗示跳过 PEB 则判歧义拒绝；布局卷 `vol_id 0x7FFFEFFF` 的 LEB 0/1 存两份卷表，`data_pad = leb_size % alignment`，`LEB = PEB − data_offset`。
- **Switch NSO/NRO**：`NSO0` 在 0、`NRO0` 在 `0x10`，头长 `0x100`/`0x80`；NSO flag bit7 `0x80` 使压缩段从 raw LZ4 切为不可解 ZBIC；`MOD0` 对 NSO 为 `text+4` 相对 text、对 NRO 为文件偏移 `0x4`；`ASET` trailer 偏移相对资产段，系统版本 23.0.0+ 在 `0x3c` 增加第二头。
- **Intel HEX / S-record**：字节 0 必须是完整有效记录（无 BOM/前导空行）；type `04` 扩展线性地址下偏移跨 `0xFFFF` 连续递增、只在 32B 上限回绕，其他 Intel 数据记录 `0xFFFF` 回绕则拒绝。

> 格式常量来源 `morluto/rea` 文档（`docs/guides/firmware/android-ota-payload.md`、`apk-signature.md`、`esp-image.md`、`guides/firmware/esp-nvs.md`、`mcuboot-images.md`、`ubi-images.md`、`switch-executables.md`、`hex-records.md`）。
