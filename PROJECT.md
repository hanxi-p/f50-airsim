# 项目定位与维护

## 名称与归属

项目名称为 F50 AirSIM Community，中文为 F50 AirSIM 社区适配与维护，主仓库是 hanxi-p/f50-airsim。客户端、协议、Relay 和驱动各自保留原作者署名与许可证。

| 仓库 | 来源 | 社区角色 |
|---|---|---|
| [f50-airsim](https://github.com/hanxi-p/f50-airsim) | 独立维护的 F50 部署与适配项目 | 安装说明、兼容脚本、部署恢复及实测 |
| [AirSIM](https://github.com/hanxi-p/AirSIM) | Fork 自 kai-wu-cortex/AirSIM | 客户端、Agent 和 Relay 源码保存 |
| [airsim-mu300-archive](https://github.com/hanxi-p/airsim-mu300-archive) | 原 kai-wu-cortex/airsim-mu300 的代码，取自保留的 f50-airsim-gateway Fork | 独立历史归档及原 R21 源码附件 |
| [f50-airsim-gateway](https://github.com/hanxi-p/f50-airsim-gateway) | Fork 自原 kai-wu-cortex/airsim-mu300；GitHub 目前的父 Fork 显示 FaLao2011/airsim-mu300 | 保留 F50 功能分支及历史贡献 |
| [f50-airsim-audio](https://github.com/hanxi-p/f50-airsim-audio) | Fork 自 kai-wu-cortex/mu300-audio | 音频源码、构建工具与修复分支 |
| [f50-airsim-linux](https://github.com/hanxi-p/f50-airsim-linux) | Fork 自 dikeckaan/mu300-linux | 系统来源与 F50 诊断分支 |

AirSIM 原创代码采用 PolyForm Noncommercial 1.0.0，驱动及其他第三方代码保留各自许可证。商业使用需按相应条款处理。来源仓库不可访问不会自动改变已有许可。

## 社区增加的内容

- F50 内核配置与符号 CRC 核对、本机构建和恢复流程。
- 原生 AT 客户端与 Agent 的命令输入兼容层。
- 私有挂载命名空间、服务生命周期和启动就绪检查。
- 受控的 TLS 公网配对适配与端口映射。
- 小数秒等待修复、故障排查及设备验证记录。该修复目前位于待审 PR 分支，主线状态以 PR 合并结果为准。

## 当前能用到什么程度

| 能力 | 当前证据与边界 |
|---|---|
| 内核及音频重建 | 固定输入曾完成本机重建，24 个模块和 978 条导入记录通过核对；适用于已记录的 ABI |
| F50 开机、DSP、LAN 配对 | 有设备部署、重启和空闲 PCM 验证记录 |
| 来电及双向音频 | 有使用者确认的局域网通话记录，长时间与异常场景继续验收 |
| 公网 TLS 直连 | 有 TLS 入口、隧道、身份拒绝及配对接口验证；新版 iOS 的最终路由验证仍在排查 |
| 云端 Relay | 有注册、命令连接和传输测试；锁屏 APNs、长期公网真人通话分别验收 |
| 短信 | 设备侧已恢复只读收件访问，但主仓库旧脚本仍采用隔离策略，待整理测试后同步；不由此声称短信加密已完成协商 |
| 未接历史 | 旧 Agent 待同步历史有内存生命周期限制，断电和重启保留需继续完善 |
| 新用户完整复现 | 源码和构建路线已保存；旧安装包、固件来源及设备条件仍须先准备齐全 |

当前为社区开发预览。App Store 用户无需自行签名，修改或自行编译客户端才需要开发者签名。源代码归档与现成安装包分别核对。

## 谁维护及后续工作

仓库所有者 hanxi-p 管理社区修改、Issue、PR 审阅和发布决定。欢迎以可复现问题、脱敏日志、补丁和测试记录参与。原作者和 Fork 提供者的历史贡献继续保留，不能据此推定他们承诺维护本分支。

维护按具体 Issue 和发布记录推进，不承诺固定更新周期。自动化助手可在维护任务中协助分析、构建和测试，版本合并、设备验收和发布归属仍由维护者记录。

后续顺序：

1. 补齐失效下载的来源表、可校验源码包及干净环境复现流程。
2. 整理已在设备验证的收件恢复、等待精度修复，补齐测试再合并。
3. 解决当前 iOS 路由验证兼容问题，分别验收 LAN、公网直连和 Relay。
4. 改善未接历史持久化、异常退出及重连。
5. 验证云端短信加密协商、锁屏 APNs 和长期稳定性，具备证据后再扩大支持范围。

提交问题请给出设备、内核配置哈希、App 构建号、所用路径和不含凭据的错误现象。短信正文、号码、配对密钥和私钥保存在设备拥有者的私有环境。
