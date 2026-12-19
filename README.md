# 抽奖乱斗

和 3 名电脑对手打五分钟。去地图四角赚金币，回中央机台抽装备，结算时金币最多的人获胜。

## [下载 v1.1.1 单机最小发行](https://github.com/wydae198/choujiang-luandou-releases/releases/tag/v1.1.1)

选择适合设备的一个包。下载页对外开放，无需 GitHub 账号。安装后可直接离线游玩，无需另开浏览器或启动服务器。旧版 v1.1.0 等包继续保留在下载页。

| 平台 | 下载 | 安装与启动 |
| --- | --- | --- |
| Windows x64 | [ZIP 便携包](https://github.com/wydae198/choujiang-luandou-releases/releases/download/v1.1.1/choujiang-luandou-1.1.1-windows-x64.zip) | 完整解压，双击「抽奖乱斗.exe」 |
| Android 10 及以上 | [APK](https://github.com/wydae198/choujiang-luandou-releases/releases/download/v1.1.1/choujiang-luandou-1.1.1-android.apk) | 安装后点图标，横屏游玩，需支持 WebGL 2 的系统 WebView |
| Ubuntu x64 | [DEB 安装包](https://github.com/wydae198/choujiang-luandou-releases/releases/download/v1.1.1/choujiang-luandou-1.1.1-ubuntu-amd64.deb) · [tar.gz 便携包](https://github.com/wydae198/choujiang-luandou-releases/releases/download/v1.1.1/choujiang-luandou-1.1.1-linux-x64.tar.gz) | 推荐用软件安装器打开 DEB。便携包解压后运行 `lottery-rumble` |
| iPhone / iPad（iOS 16+ 建议） | [iOS 离线 Web/PWA 包](https://github.com/wydae198/choujiang-luandou-releases/releases/download/v1.1.1/choujiang-luandou-1.1.1-ios-web.zip) | **不是签名 IPA**。解压后放到 HTTPS 静态站点，用 Safari 打开 `index.html?solo=1`，再「添加到主屏幕」。原生 App 仍需 Apple 开发者账号与 macOS/Xcode 编译签名 |

[中文操作说明](https://github.com/wydae198/choujiang-luandou-releases/releases/download/v1.1.1/README.txt) · [SHA-256 校验清单](https://github.com/wydae198/choujiang-luandou-releases/releases/download/v1.1.1/SHA256SUMS.txt) · [版本记录](https://github.com/wydae198/choujiang-luandou-releases/releases)

v1.1.1 是当前最小发行：单机 1 名玩家 + 3 名机器人、5 分钟、正式奖池 7 武器 + 14 道具。**不含 41 件扩展练习**，装备练习只提供正式奖池的 21 件。Android 使用既有测试证书签名（versionCode 4），Windows 便携包未做 Windows 代码签名。Linux 便携包已在本机用真实 Electron 启动到对局（受限宿主本次验证使用测试专用 `--no-sandbox`），Windows、Android 尚未在目标设备实跑，iOS 只提供托管 Web/PWA 且未在真机验收。各平台的签名、验证边界与已知限制以随包中文说明为准。本版还修复了 A 图东南金库南侧贴墙时相机进入建筑内壁（仅相机侧房屋留距调整到 0.52m，并为金库 Lock_0/Lock_1 保留不依赖 visible 的静态相机障碍，锁体击破隐藏后仍生效），以及 720×360 触屏离座换枪/补弹后武器数字条偏移；默认 E 与保存 C 在 yaw 0、π、-2.356、-0.785 的金库真实路线，以及 720×360/900×440 与自定义布局均回归复测。未复测的其他房屋立面/极端俯仰不作为全面通过。

## 第一次玩

在风帆港大厅点「装备练习」，可自由试用 7 种武器和 14 种道具。返回大厅后点「开始游戏」进入独立对局。

- **抽奖** 到机台正面，按住「入座」或 F 约 1.6 秒。坐稳后松开，每次再按一下花 10 金币抽一次。移动或按 E 离座。
- **电脑** 用 WASD 移动，左键攻击，右键精瞄，Q 切换武器，R 花 4 金币补一份弹药。首次默认 E 自由跑打，已有保存的镜头选择继续生效；可在设置中切换镜头。
- **手机** 左摇杆移动，滑动右侧空白区域调整视角，使用右侧按键攻击与补弹。
- **装备练习** 本版只列出正式奖池的 21 件；返回大厅再点「开始游戏」不会继承练习装备。

[第三方许可与字体说明](https://github.com/wydae198/choujiang-luandou-releases/blob/main/THIRD-PARTY-NOTICES.txt)

本仓库仅发布游戏包与说明。GitHub 自动生成的 Source code 归档仅含公开说明和第三方许可，请从上表选择游戏包。
