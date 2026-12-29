# 失效链接与备份替代入口

## 已确认不可访问的入口

| 原地址 | 本次检查 | 替代与处理 |
|---|---|---|
| kai-wu-cortex/airsim-mu300 | GitHub API 返回 404 | [独立网关归档](https://github.com/hanxi-p/airsim-mu300-archive) |
| 原 MU300 R21 发布页及其下载路径 | 父仓库不可访问 | [R21 原完整源码与签名校验材料](https://github.com/hanxi-p/airsim-mu300-archive/releases/tag/preserved-r21-sources) |
| dikeckaan/mu300-audio | GitHub API 返回 404 | [保留的音频 Fork](https://github.com/hanxi-p/f50-airsim-audio)，按固定 SHA 构建 |
| dikeckaan/mu300-audio 的 kits-main-238a4157/kit-5.4.tar.xz | 原地址不可用 | 使用已记录的完整内核重建流程生成符号表与头文件；源码镜像不等于该 kit 的副本 |
| dikeckaan/mu300-audio-firmware | GitHub API 返回 404 | 原 DSP 固件具有独立许可，当前没有公开替代下载。合法持有副本的设备拥有者按固定哈希核对 |

404 不能单独证明仓库被删除，也可能是私有化或迁移。表格记录可用入口，原作者和来源声明仍保留。

## 仍可访问并已保存副本

| 组件 | 社区来源 |
|---|---|
| AirSIM 客户端、Agent、Relay | [AirSIM Fork](https://github.com/hanxi-p/AirSIM) |
| F50 Agent 原始基线 | [固定提交 cc2ade3](https://github.com/hanxi-p/AirSIM/tree/cc2ade3124ac34bec7d8c441f4b66a57a6dfec62) |
| F50 已校验的 R21 网关源码 | [固定提交 32c3cd1](https://github.com/hanxi-p/airsim-mu300-archive/tree/32c3cd1b6ab5ebcfd8f4c8deeb53b8c0456907c5) |
| 音频源码基线 | [固定提交 53cbe6a](https://github.com/hanxi-p/f50-airsim-audio/tree/53cbe6a7344b7fa175ff87a73630f05e5862f483) |
| 系统配方 | [mu300-linux Fork](https://github.com/hanxi-p/f50-airsim-linux)，原 dikeckaan/mu300-linux 也仍可访问 |

## R21 保存版的内容

完整源码附件的 SHA-256 为 c9a8d3dc7176a4d6d4a743a4805ac7501603b351f034d0dfcbcc3899737f8c14，保留原 LICENSE、NOTICE、第三方声明、Agent vendor 依赖、ALSA、音频和内核配方的源码归档。

[下载原完整源码附件](https://github.com/hanxi-p/airsim-mu300-archive/releases/download/preserved-r21-sources/airsim-mu300-0.1.0-r21-sources.tar.gz)。

保存版还提供原公钥、SHA256SUMS 和签名。清单中原有的 APK、安装器条目属于历史记录，本保存版只分发源码及列出的校验材料。源码包不能作为 OpenWrt APK 安装。

已有合法原 APK 时，可继续按原清单校验。新用户应先补齐固件和构建输入，再构建并审阅候选；当前教程尚未提供一份完全替代原 R21 APK 的新安装发行包。
