# DCP Mastering Studio

DCP Mastering Studio 是面向国产数字电影母版制作、打包与发行的服务器系统：把 DCDM 母版素材与多声道声音制作成符合 SMPTE 规范的数字电影包（DCP），支持 AES 内容加密与 KDM 密钥交付、5.1 环绕声与 IAB 沉浸声发行、发布前自动 QC，以及基于角色权限的网页操作与审批交接。

## 验证环境

| 项 | 值 |
| --- | --- |
| 操作系统 | Ubuntu 22.04.5 LTS（内核 6.8.0-111-generic，x86_64） |
| GPU | NVIDIA RTX A6000（sm_86），驱动 580.173.02 |
| CUDA 工具链 | 12.2（V12.2.140）；运行库由部署环境提供 |
| OpenSSL | 3.0.15（系统动态库） |
| libxml2 | 2.9.13（系统动态库） |
| OpenJPEG | 2.5.2（动态库） |
| zlib | 1.2.11（系统动态库） |
| asdcplib | 2.13.2（cinecert/asdcplib，提交 d53aac8，BSD 三条条款；动态链接，由部署环境提供） |

## 支持范围

- CUDA（NVIDIA GPU）/MUSA（摩尔线程）后端：2K/4K、24 fps、SDR/HDR/IAB 的 SMPTE/InterOp DCP 全链路已在 RTX A6000（sm_86）实测——JPEG 2000 编码、MXF 封装、AES 加密、KDM 签发、包元数据（CPL/PKL/AssetMap）、内置 QC。
- 5.1 环绕声（PCM）与 IAB 沉浸声母版交付；发布前自动 QC 覆盖包结构、画面、声音、安全四类必检。
- 浏览器完成全部操作；操作员、发布审批员、KDM 管理员角色分离，审批与交接独立留痕。
- 统一编码接口已为其他后端预留扩展。

## 编码效率
<img width="1135" height="401" alt="image" src="https://github.com/user-attachments/assets/87180ad2-fb39-471e-aa80-31e83cb96053" />

[产品页](https://github.com/zhangzhangco/cinema-dcp-mastering/blob/main/docs/spec-page.pdf) · [用户手册](https://github.com/zhangzhangco/cinema-dcp-mastering/blob/main/docs/user-manual.pdf)

## 样例复验

```sh
cd samples/mission-2k-encrypted
sha256sum -c SHA256SUMS          # 核对全部文件哈希
dcpomatic2_verify_cli DCP        # 独立验包（libdcp），预期退出码 0
dcpverify DCP                    # 另一独立验包工具，预期退出码 0
```
