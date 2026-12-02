# 独立验包报告

日期：2026-12-01 · 对象：`DCP/`（加密 2K Scope 样包，48 帧，5.1 PCM）

## 工具与结果

| 工具 | 版本 | 命令 | 退出码 | 结论 |
| --- | --- | --- | --- | --- |
| dcpomatic2_verify_cli | libdcp 1.10.41（Ubuntu 22.04 包） | `dcpomatic2_verify_cli -q DCP` | **0** | 通过 |
| dcpverify | libdcp 开发版（本机构建） | `dcpverify -q DCP` | **0** | 通过 |

两工具均完成：资产哈希核对（PKL）、ASSETMAP/CPL/PKL 结构与签名校验、
JPEG 2000 码流细节检查、声音资产检查。原始输出见 `verify-dcpomatic.txt`
与 `verify-dcpverify.txt`（除下列警告外无其他输出，无错误）。

## 警告说明（据实披露）

两工具各报告 **36 条警告**（48 帧中的 36 帧）：

> Warning: Frame N ... has an instantaneous bit rate that is close to the
> limit of 250Mbit/s.

原因：StEM-2 Mission 2 为高复杂度测试镜头，编码采用 PCRD 码率控制并
以 2K 影院规格上限（每帧 1,302,083 字节 ≈ 250 Mbit/s @24fps）为目标，
复杂帧的瞬时码率接近该上限属预期行为。警告不影响合规结论，两工具
退出码均为 0。

## 产品内置 QC（同一次制作）

发布前自动 QC 共 **108 项必检，全部通过**：

| 规则 | 项数 | 结果 |
| --- | --- | --- |
| J2C_PROFILE（码流规格） | 48 | 全过 |
| J2C_DECODE（独立解码） | 48 | 全过 |
| DCP_HASH（资产哈希） | 3 | 全过 |
| DCP_SIGNATURE（CPL/PKL 签名） | 2 | 全过 |
| MXF_MIC（MXF 完整性校验） | 2 | 全过 |
| MXF_CLEAR_READBACK（受控解密读回） | 2 | 全过 |
| DCP_XML（XSD 校验） | 1 | 全过 |
| PCM_PROFILE（声音规格） | 1 | 全过 |
| DCP_AV（音视频对齐） | 1 | 全过 |

## 关键标识

- CPL ID：`23e96fca-94d7-42b1-99c4-ff978d2725a4`
- CPL SHA-256：`8fcd35df85a30077e25a904ae1a48beceace08ee60254d9eda7ab94b3dcd1a29`
- KDM ID：`b7adf0d9-0a46-4f67-9a31-e25da26113b5`
- KDM 窗口：2026-12-01T13:43:10Z → 2027-12-01T14:43:10Z

读者可用 `sha256sum -c SHA256SUMS` 核对本目录全部文件后，自行重跑上述
两个验包命令复验。