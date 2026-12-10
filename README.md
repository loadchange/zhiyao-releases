# 指遥 ZhiYao Remote · Mac 宿主安装包

指遥让你用 iPhone 或 iPad 操作自己的 Mac。这里只放 Mac 端「指遥宿主」的安装包（DMG），源代码不在这个仓库。

> **状态（2026-12-10）**：1.1（25）已作为预发布版本放在 [Releases](https://github.com/loadchange/zhiyao-releases/releases)，已完成 Developer ID 签名和 Apple 公证。网页登录正在开通，开通前装上后暂时无法登录；开通后它会转为正式版本。

- **系统要求**：macOS 14 或更高，Apple 芯片和 Intel 的 Mac 都支持。
- **配套 App**：iPhone 和 iPad 上的 [ZhiYao Remote](https://apps.apple.com/app/id6843611157)（App Store）。
- **安装**：打开 DMG，把 ZhiYaoHost 拖进「应用程序」并打开。它常驻菜单栏。用和 iPhone 或 iPad 相同的 Apple 账户登录，在这台 Mac 上批准新设备。
- **权限**：「屏幕录制」用于把画面发给你自己的设备；「辅助功能」用于执行你发来的键盘和指针操作。不授予后者时只能观看。
- **由你掌控**：只有同一 Apple 账户下、且在这台 Mac 上批准过的设备才能发起会话。可以选择每次在 Mac 上确认，或对已批准的设备开启无人值守。会话期间 Mac 屏幕上始终有提示和「断开连接」按钮。
- **画面与输入不经过我们的服务器存储**：画面和操作在你的两台设备之间加密传输；无法直连时经中继转发加密数据。服务器只负责账户、设备名录和建立连接。
- **Tailscale**：两端都登录你自己的 Tailscale 网络后，会话可以走这条路径，包括你自建的中继。
- **验证安装包**：每个版本的发布说明里有 SHA-256。安装包由 `Developer ID Application: YANMIN WANG (2CGR266XD2)` 签名并经 Apple 公证，可用 `spctl -a -vv -t exec /Applications/ZhiYaoHost.app` 检查。

产品介绍、帮助与隐私政策见 [官网](https://zhiyao-help.084817.xyz/zhiyao/)。问题反馈请到 [技术支持](https://zhiyao-help.084817.xyz/zhiyao/support)。

---

# ZhiYao Remote · Mac host installer

ZhiYao lets you operate your own Mac from your iPhone or iPad. This repository only hosts the installer (DMG) for the Mac side, ZhiYao Host. The source code is not here.

> **Status (10 December 2026):** 1.1 (25) is available under [Releases](https://github.com/loadchange/zhiyao-releases/releases) as a pre-release, signed with Developer ID and notarized by Apple. Web sign-in is being enabled; until then the app installs but cannot sign in. It becomes the regular release once sign-in is live.

- **Requires** macOS 14 or later, on Apple silicon or Intel.
- **Companion app**: [ZhiYao Remote](https://apps.apple.com/app/id6843611157) for iPhone and iPad, on the App Store.
- **Install**: open the DMG, drag ZhiYaoHost to Applications and open it. It lives in the menu bar. Sign in with the same Apple Account as your iPhone or iPad, and approve the new device on this Mac.
- **Permissions**: Screen Recording sends the picture to your own device. Accessibility carries out the keyboard and pointer input you send. Without it the Mac is view-only.
- **You stay in control**: only devices under the same Apple Account that you approved on this Mac can start a session. Choose between confirming every session on the Mac and unattended access for approved devices. During a session the Mac always shows an indicator with a Disconnect button.
- **Picture and input are not stored on our servers**: they travel encrypted between your two devices, or through a relay that forwards the encrypted data when a direct path is not possible. The server handles accounts, the device directory and connection setup.
- **Tailscale**: when both devices are signed in to your own Tailscale network, a session can travel through it, including a relay you run yourself.
- **Verify the installer**: each release lists its SHA-256. The installer is signed by `Developer ID Application: YANMIN WANG (2CGR266XD2)` and notarized by Apple; check with `spctl -a -vv -t exec /Applications/ZhiYaoHost.app`.

Product information, help and the privacy policy are on the [website](https://zhiyao-help.084817.xyz/zhiyao/). For questions, see [Support](https://zhiyao-help.084817.xyz/zhiyao/support).
