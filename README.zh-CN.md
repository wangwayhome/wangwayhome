# William Wang · 王伟宏

**软件架构师 · iOS 与智能家居**　厦门　/　[English](https://github.com/wangwayhome)　/　[LinkedIn](https://www.linkedin.com/in/william-wang-895a33210/)

我在厦门立林智能科技有限公司做软件架构，开发 iOS 应用已有十多年。我的工作从手机端延伸到真实设备，涉及家庭配网、门禁和视频对讲。

## [swift-mcp-matter](https://github.com/wangwayhome/swift-mcp-matter/blob/main/README.zh-CN.md) · macOS 原生 Matter 桌面端与 MCP 服务

> 关掉刚才那盏灯，再读一次开关状态。

基于苹果的 `Matter.framework`，我用 Swift 做了一个原生 macOS 桌面应用 **Matter Desk**（v1.3.0）和一套包含 36 个工具的本地 MCP 服务。两者共用同一个本机 Fabric：桌面端提供设备总览、灯光控制、多设备订阅回放与连续归档、稳定性测试，以及按设备细分的桌面与 MCP 权限管理，同时支持 Codex、Cursor 等多个客户端并发接入，界面支持英/中/日三语切换。

真机测试中，Codex 打开再关闭一盏 Matter over Thread 灯，每次操作后都读回了实际开关状态；通过 Multi-Admin 配对到同一盏灯的 Home Assistant 也记录了这两次变化。

GitHub Releases 现已提供可直接下载的 macOS 15.4+（`arm64`、未公证、附 SHA-256 校验）预编译压缩包。

[下载 v1.3.0（macOS arm64）](https://github.com/wangwayhome/swift-mcp-matter/releases/tag/v1.3.0) · [40 秒演示视频](https://youtu.be/FS0GKv1AeFU) · [桌面端截图](https://github.com/wangwayhome/swift-mcp-matter/blob/main/docs/screenshots.zh-CN.md) · [中文使用文档](https://github.com/wangwayhome/swift-mcp-matter/blob/main/README.zh-CN.md) · [真机验收记录](https://github.com/wangwayhome/swift-mcp-matter/blob/main/docs/hardware-verification.md)

## [RoomClimate · 局域网温湿度计](https://github.com/wangwayhome/RoomClimate/blob/main/README.zh-CN.md)

传感器掉线后，屏幕上的温度还能代表现在的室温吗？这个 SwiftUI 示例通过 Bonjour 发现 ESP32-C3，绘制 SHT40 的温湿度曲线。没有开发板也可以试。进入 Demo，点 **Pause**，十秒后读数会变灰并标为过期。

[iOS 应用](https://github.com/wangwayhome/RoomClimate/tree/main/iOS) · [传感器固件](https://github.com/wangwayhome/RoomClimate/tree/main/Firmware/RoomNode) · [协议测试](https://github.com/wangwayhome/RoomClimate/tree/main/Tests)

## 灯换了房间，语音助手还能找对它吗？

用户说“把刚才那盏灯关掉”，而那盏灯已经改名、换了房间，甚至重新配过网。沿用上一次对话里的设备信息，可能会关错灯。

我在[《面向大语言模型的智能家居设备控制闭环方法研究》](https://kns.cnki.net/kcms2/article/abstract?v=AmeFknL5qUNqBoB_3Gz7c_2MzlbpDwx6vajYzSz3mR4rWCfhjM-OsuOmK-6gM_Z8AOq-NpN9ebZxf6QcHA0Ge3j3eplr_qsTYmkev0krM6TBNcHLnvnJZjFZV9EFXM52pgR6UUrQkeDKnk-Xzv2NV5i_rqnp-1-XdFxu-L-6aKjCwqS4C6VRIA==)中讨论了两个检查步骤。下发指令前，重新获取设备列表，核实目标身份。下发后，分次读取设备状态，区分“指令已收到”和“灯确实关了”。论文刊于《中国安防》2026 年第 9 期，第 29–31 页。

## iOS 项目与技术笔记

| 项目 | 可以从这里看什么 |
| --- | --- |
| [WHPocketNotes](https://github.com/wangwayhome/WHPocketNotes) | 离线便签应用，支持本地搜索和[一条笔记保存多张图片](https://github.com/wangwayhome/WHPocketNotes/pull/2)。 |
| [TaggedPointer](https://github.com/wangwayhome/TaggedPointer) | 从一次 Objective-C 崩溃出发，比较启用和关闭 Tagged Pointer 时的对象行为。 |
| [UITextField-Category](https://github.com/wangwayhome/UITextField-Category) | 用 Objective-C 分类封装输入长度限制，减少重复的代理代码。 |
| [3DARKitWDemo](https://github.com/wangwayhome/3DARKitWDemo) | 早期用 ARKit 探索三维内容的实验项目。 |

## 授权发明专利

我参与了三项中国发明专利的研发，其中多通道控制专利由我和楼泽君共同发明。

| 授权日 | 技术问题 | 授权公告号 |
| --- | --- | --- |
| 2026-11-17 | 交房时，如何把预配置的设备交给住户并撤销施工权限？ | [CN121485940B](http://epub.cnipa.gov.cn/patent/CN121485940B) |
| 2026-07-21 | 网络状况变化时，应用如何在多个控制通道间切换？ | [CN121325636B](https://patents.google.com/patent/CN121325636B/zh) |
| 2025-12-19 | 配网时，如何让局域网内的设备错开应答时间？ | [CN119946663B](http://epub.cnipa.gov.cn/patent/CN119946663B) |

我也在用 Home Assistant 和 Apple 家庭做设备联动实验。欢迎在 [LinkedIn](https://www.linkedin.com/in/william-wang-895a33210/) 交流 HomeKit 集成、设备发现和 iOS 真机测试。
