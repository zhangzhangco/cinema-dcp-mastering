# 可核验样例：加密 2K DCP 样包（Mission 2）

本样例由 DCP Mastering Studio v1.0.0（release 构建，CUDA 后端，RTX A6000）
通过正常服务接口制作并发布，供交付链路技术复验。

## 内容

| 路径 | 说明 |
| --- | --- |
| `DCP/` | 加密 DCP 样包：2K Scope（2048×858）、24 fps、48 帧（2 秒）、5.1 PCM；AES 加密；CPL/PKL/ASSETMAP/VOLINDEX 齐全 |
| `DCP/manifest.json` | 产品随包交付清单（逐文件 SHA-256 与大小） |
| `KDM/KDM_*.xml` | 为本样包签发的标准 KDM（SMPTE ST 430-1），有效期 2026-12-01T13:43:10Z 至 2027-12-01T14:43:10Z |
| `KDM/recipient-chain.pem` | 收件证书链（叶 + 中间 CA + 根，**合成测试证书**，10 年有效期） |
| `KDM/recipient-key.TEST-ONLY.pem` | 收件叶证书私钥（**合成测试凭据**，仅供复验 KDM 解密；与任何真实影院无关） |
| `SHA256SUMS` | 本目录全部文件（除本清单自身）的 SHA-256 |
| `VERIFY.md` | 独立验包报告与警告说明 |
| `verify-dcpomatic.txt` / `verify-dcpverify.txt` | 两个独立验包工具的原始输出 |
| `sample-info.json` | 样例元数据（CPL ID/哈希、KDM ID/窗口、素材来源、生成时间） |

## 素材来源

画面与声音来自 **ASC StEM-2（Mission 2）** 授权测试素材（48 帧 2K Scope
DCDM TIFF 序列 + 5.1 WAV，96000 采样/声道）。不含任何客户内容。
StEM-2 素材权利归其权利方所有；本样包仅供技术复验。

MXF 识别元数据（ProductName/Version）使用产品名与公开版本号，不含机构名。

## 自行复验

```sh
sha256sum -c SHA256SUMS     # 全部文件哈希核对
dcpomatic2_verify_cli DCP   # 独立验包，预期退出码 0
dcpverify DCP               # 另一独立验包工具，预期退出码 0
```

如需复验 KDM 解密：用 `KDM/recipient-key.TEST-ONLY.pem` 对 KDM 中
EncryptedKey 密文做 RSA-OAEP（SHA-1）解密，可取出画面/声音内容密钥
（138 字节结构，含 KeyID 与有效期），再用相应密钥解密 MXF 加密本质。
任何支持标准 KDM 的工具均可完成此复验。

## 声明

本样例不构成对任何影片内容的授权；合成测试证书与私钥不得用于任何真实
发行或放映场景。编译产物与软件的使用授权见仓库根目录 LICENSE。