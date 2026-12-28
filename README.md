<p align="center">
  <img src="assets/icon-256.png" width="128" height="128" alt="TickKey 图标">
</p>

<h1 align="center">TickKey</h1>

<p align="center">
  免费的本地 TOTP 两步验证器（类似 Google Authenticator），支持 Mac、iPhone 与 iPad。无账户注册、广告、分析 SDK 或服务端，验证码完全在本机生成。
</p>

<p align="center">
  <a href="https://wangwanjie.github.io/TickKey/">主页</a> ·
  <a href="https://github.com/wangwanjie/TickKey/releases/latest">下载</a> ·
  <a href="https://github.com/wangwanjie/TickKey/issues">反馈</a> ·
  <a href="https://wangwanjie.github.io/TickKey/privacy.html">隐私政策</a>
</p>

<p align="center">
  <img src="assets/screenshots/mac-main.png" alt="TickKey Mac 主界面" width="760">
</p>
<p align="center">
  <img src="assets/screenshots/ios-main.png" alt="TickKey iPhone 主界面" width="300">
</p>

## 下载

Mac 版为 Apple 芯片和 Intel 芯片分别提供安装包：

| 芯片 | 下载最新版 |
| --- | --- |
| Apple 芯片（M1 及更新） | [TickKey-2.0.0-arm64.dmg](https://github.com/wangwanjie/TickKey/releases/download/v2.0.0/TickKey-2.0.0-arm64.dmg) |
| Intel 芯片 | [TickKey-2.0.0-x86_64.dmg](https://github.com/wangwanjie/TickKey/releases/download/v2.0.0/TickKey-2.0.0-x86_64.dmg) |

不确定是哪种芯片时，打开「苹果菜单 › 关于本机」，看「芯片」或「处理器」一栏。历史版本、校验值（`SHA256SUMS`）见 [Releases](https://github.com/wangwanjie/TickKey/releases)。

安装包均经 Developer ID 签名和 Apple 公证。打开 DMG，把 TickKey 拖进「应用程序」文件夹即可。安装后通过 Sparkle 自动获取与本机架构一致的更新，也可在设置中手动检查。

iOS 版暂未上架 App Store。Release 中的 `TickKey-x.y.z-iOS-AdHoc.ipa` 为 Ad Hoc 测试包，只能安装到已加入描述文件的设备。

## 功能

- **查看与拷贝**：点击账户即拷贝验证码；圆饼倒计时，最后 10 秒预告下一个验证码；搜索、置顶、拖动排序或按名称排序。
- **Mac 菜单栏面板**：不打开主窗口即可搜索和拷贝；切换到其他应用时验证码保持显示。
- **添加账户**：iPhone 相机扫码；Mac 扫描屏幕上的二维码（macOS 14+）；两端都支持二维码图片、剪贴板、文件、手动输入，以及打开 `otpauth://` 链接（iOS 需先在系统设置中把验证码应用设为 TickKey）。
- **从其他验证器迁移**：Google Authenticator 迁移二维码（可连续扫描多页）、otpauth 文本、Aegis / 2FAS / Bitwarden 未加密 JSON。无法识别的条目单独列出，不影响其余账户。
- **去重**：发行方、账户、密钥、算法、位数、周期完全一致才视为重复。
- **导出**：密码加密的 `.tickkey` 备份（iOS 与 Mac 通用）、otpauth 文本、逐个二维码、Google Authenticator 迁移二维码。
- **安全**：可选面容 ID / 触控 ID / 密码解锁与自动锁定时间；可隐藏验证码，点击时才显示。
- **批量删除**：全选、反选仅作用于当前搜索结果；超过 5 项或全选时需要确认两次。
- 简体中文、繁體中文、English；浅色与深色外观即时切换；Mac 通过 Sparkle 自动更新。

## 数据与安全

账户整体使用 AES-256-GCM 加密后存入 SQLite；随机设备密钥保存在 Keychain，不同步到 iCloud。账户数据库排除系统文件备份，换设备请主动导出加密备份。软件不会保存备份密码，遗失密码无法恢复。正常系统时钟是正确验证码的前提。

剪贴板验证码 30 秒后清理；Mac 仅在剪贴板没有被其他内容覆盖时清理，并标记为敏感临时内容，遵循约定的剪贴板管理工具不会记录。开启解锁保护后，身份验证由系统完成，应用不保存生物特征或设备密码。iOS 禁止验证码通过通用剪贴板跨设备传播；失去活动状态时遮挡界面。文本和二维码包含真实密钥，应像密码一样保管。

支持标准 TOTP URI（SHA-1 / SHA-256 / SHA-512，6–8 位，1–300 秒）和 Google Authenticator migration 批量二维码；不支持 HOTP。Google 格式仅能导出 30 秒周期的 6 位或 8 位账户，其余账户会单独列出。文本文件中无法识别的行会跳过并报告行号。批量导出始终包含所有账户，搜索不会改变导出范围。目前未经过独立安全审计。

## 系统要求

- Mac：macOS 12 或更高版本，Apple 芯片或 Intel 芯片。
- iPhone / iPad：iOS 15 或更高版本。

## 反馈

问题与建议请提交到 [Issues](https://github.com/wangwanjie/TickKey/issues)，应用设置中的「在 GitHub 反馈问题和建议」也会打开这里。各版本更新内容见 [Releases](https://github.com/wangwanjie/TickKey/releases)。
