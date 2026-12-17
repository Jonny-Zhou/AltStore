# AltStore

> AltStore 是面向非越狱 iOS 设备的第三方应用商店。

> **Jonny 维护说明**：本仓为 [Jonny-Zhou](https://github.com/Jonny-Zhou) 维护的 AltStore 仓库（已脱离 fork 网络的独立仓）。中文说明由 Jonny-Zhou 整理翻译；项目原作者为 Riley Testut，上游仓库 [altstoreio/AltStore](https://github.com/altstoreio/AltStore)，许可证文件与版权声明保持原样。
> - Jonny's Apps 合并源：`https://raw.githubusercontent.com/Jonny-Zhou/Source/release/apps.json`
> - 分支说明：`marketplace` 为 AltStore PAL 本体，`classic` 为 AltStore Classic（含 Remote AltServer）。

[![Swift Version](https://img.shields.io/badge/swift-5.0-orange.svg)](https://swift.org/)
[![License: AGPL v3](https://img.shields.io/badge/License-AGPL%20v3-blue.svg)](https://www.gnu.org/licenses/agpl-3.0)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square)](http://makeapullrequest.com)

AltStore 是一款 iOS 应用，只用你的 Apple ID 就能把其他应用（.ipa 文件）侧载到 iOS 设备上。AltStore 用你的个人开发者证书重新签名应用，再发送给桌面应用 AltServer，由 AltServer 通过 iTunes WiFi 同步把签名后的应用装回设备。为防止应用过期，当设备与 AltServer 处于同一 WiFi 时，AltStore 还会在后台定期刷新你的应用。

首个版本里，原作者专注于为分发自家应用打下坚实基础——主要是 Delta，[他的 iOS 全能模拟器](https://github.com/rileytestut/Delta)。Delta 发布后，他开始着手支持*任何人*通过 AltStore 上架和分发自己的应用（欢迎贡献！🙂）。

## 功能
- 通过 AltServer 经 WiFi 安装应用
- 用你的 Apple ID 重新签名并安装任意应用
- 在后台定期刷新应用，防止过期（需与 AltServer 同一 WiFi）
- 直接在 AltStore 内处理应用更新

## 最低项目要求
- Xcode 15
- Swift 5.9
- iOS 14.0（AltStore）
- macOS 11.0（AltServer）

## 项目概览

### AltStore
AltStore 只是一个普通的沙盒化 iOS 应用。AltStore 应用 target 包含 AltStore 的绝大部分功能，包括通过 AltStore 下载、更新应用的全部逻辑。AltStore 大量使用多数 iOS 开发者熟悉的标准 iOS 框架与技术，例如：
* Core Data
* Storyboards/Nibs
* Auto Layout
* Background App Refresh
* Network.framework（iOS 12 新增）

### AltServer
AltServer 同样是普通的沙盒化 macOS 应用。AltServer 比 AltStore 简单得多，因此只由少量文件组成。

### AltKit
AltKit 是 AltStore 与 AltServer 之间的共享框架，包含两者共用的代码。

### AltSign
AltSign 是原作者的内部框架，AltStore 与 AltServer 都用它与 Apple 服务器通信并重新签名应用。详情见 [AltSign 仓库](https://github.com/rileytestut/altsign)。

### Roxas
Roxas 是原作者用于其全部 iOS 项目的内部框架，旨在简化 iOS 开发中的各种常见任务。详情见 [Roxas 仓库](https://github.com/rileytestut/roxas)。

## 编译说明
如果你已经是 iOS 或 macOS 开发者，编译并运行 AltStore 与 AltServer 都相当直接。编译 AltStore 和/或 AltServer 的步骤：

1. 克隆仓库
	``` 
	git clone https://github.com/Jonny-Zhou/AltStore.git
	```
2. 更新子模块：
	```
	cd AltStore 
	git submodule update --init --recursive
	```
3. 打开 `AltStore.xcworkspace`，在项目导航器中选择 AltStore 项目。在 `Signing & Capabilities` 标签页，把团队从 `Yvette Testut` 改为你自己的账号。
4. **（仅 AltStore）**把 Info.plist 里的 `ALTDeviceID` 改为你设备的 UDID。正常情况下 AltServer 会在安装时把设备 UDID 写入 AltStore 的 Info.plist；通过 Xcode 运行时需要你自己设置，否则 AltStore 无法为正确的设备签名（甚至无法安装应用）。
5. **（仅 AltStore）**把 Info.plist 里的 `ALTServerID` 改为你的 AltServer 的 serverID。AltServer 安装时会写入该值，帮助 AltStore 区分同一网络上的多个 AltServer；你可以用 Bonjour 浏览工具查看 AltServer 广播的 serverID。这一步不是严格必需的——如果 AltStore 找不到内置 serverID 对应的 AltServer，仍会尝试其他 AltServer。但在有多个 AltServer 时这会有帮助（报错信息也更明确）。
6. 构建 + 运行应用！🎉

## 许可证

由于 AltStore 使用的某些依赖的许可证限制，原作者只能以 **AGPLv3 许可证**分发 AltStore。不过他的目标是让 AltStore 成为任何人都能无限制使用的开源项目，因此他明确许可任何人以任何形式使用、修改和分发他*本人*为本项目编写的全部原创代码，无论是否署名，都无需担心法律后果（依赖项仍遵循其各自的原许可证）。

## 联系方式

本仓问题反馈：https://github.com/Jonny-Zhou/AltStore/issues

原作者 Riley Testut 的联系方式（上游原文保留）：
* Email: riley@altstore.io
* Mastodon（首选）：[@rileytestut@mastodon.social](https://mastodon.social/@rileytestut)
* Twitter（近来较少使用）：[@rileytestut](https://twitter.com/rileytestut)

关于 AltStore 的一般问题，请先阅读 FAQ：https://altstore.io/faq/
