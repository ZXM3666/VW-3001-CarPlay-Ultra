# 大众 ID3001 全屏 CarPlay

**UI3.0 RC7.1.2 + V5**　·　SW 3001 / HCN1.1.153 / skin1  
**开发者**　一二三亖　·　**抖音号**　`zxm_3666`

CarPlay 以 **1560 × 700** 全屏显示。右挥可调出原车侧栏，左挥或移开手即可收起。地图和音乐分屏保留原有比例。

[新版功能](#新版功能) · [下载前请确认](#下载前请确认) · [界面预览](#界面预览) · [功能与操作](#功能与操作) · [验证范围](#验证范围) · [感谢与支持](#感谢与支持)

> [!WARNING]
> **部署有风险，操作不当可能导致车机无法启动（变砖）。没有车机部署和恢复经验，禁止操作。** 即使已备份，也无法保证在所有故障下恢复。

> **本版仅供已配对的 RC7.1.1 原厂底部音量条常驻版升级。** 公开下载只有电脑工具和教程。没有匹配的专用升级包和签名，请勿安装。原厂未改车机、RC7.1 和其他试装版均不能直接使用。已常驻 RC7.1.2 的设备无需重装。

## 新版功能

**V5 顶部音量条**　播放音乐时调节音量，顶部显示双音符。导航提示正在播报时调节，图标切换为方格旗。播报结束后再调音乐，图标切回双音符。静音时对应图标带斜线。仅打开地图不会切换音量通道。首次播放前也可显示提示，能否调节及上次音量的恢复仍由原车管理。

![V5 顶部音量条的音频、导航播报及两种静音状态](docs/images/volume-v5.png)

**显示比例自动修正**　开机时先请求 304 × 136 毫米的显示尺寸。参数生效且交接成功后，由车机界面程序的 Java 后台线程继续检查，早期守护进程退出。交接未完成时保留原守护。手机提前连接时，程序会等待合适的空闲时机，减少图标偏大、分屏排列变化的问题。

**先试用，再保留**　试装前在电脑备份并校验，在车机准备两份回退文件。首次启动后确认功能，再决定是否保留。未保留时，下一次正常启动会尝试回到 RC7.1.1 和原厂底部音量条。常驻后仍可主动回滚。

## 下载前请确认

**部署前必须先开启车机 SSH**，并确认电脑已获授权、主机指纹正确。仅限本人拥有或获准维护的设备。第三方项目参考 [vw-id-headunit-lab/icas3-agl-root](https://github.com/vw-id-headunit-lab/icas3-agl-root)。开启 SSH 后仍需满足本版的配对和版本要求。

**需要商店版，请联系 NULL 大神。**

[打开 RC7.1.2 + V5 发布页](https://github.com/hbiszxm/VW-ID3001-CarPlay/releases/tag/v3.0-rc7.1.2-tools) · [文件校验表](https://github.com/hbiszxm/VW-ID3001-CarPlay/releases/download/v3.0-rc7.1.2-tools/SHA256SUMS.txt) · [旧版 RC7.1 工具](https://github.com/hbiszxm/VW-ID3001-CarPlay/releases/tag/v3.0-rc7.1-tools)

| 电脑平台 | 安装工具 | 安装与回滚指南 | 依赖 |
|---|---|---|---|
| Windows x64 | [下载 ZIP](https://github.com/hbiszxm/VW-ID3001-CarPlay/releases/download/v3.0-rc7.1.2-tools/VW-ID3001-RC7.1.2-V5-Windows-x64.zip) | [Windows 指南](https://github.com/hbiszxm/VW-ID3001-CarPlay/releases/download/v3.0-rc7.1.2-tools/Windows.md) | 64 位 Python 3.13+、PowerShell、系统 OpenSSH 客户端 |
| macOS · Apple 芯片与 Intel | [下载 ZIP](https://github.com/hbiszxm/VW-ID3001-CarPlay/releases/download/v3.0-rc7.1.2-tools/VW-ID3001-RC7.1.2-V5-macOS-Universal.zip) | [Mac 指南](https://github.com/hbiszxm/VW-ID3001-CarPlay/releases/download/v3.0-rc7.1.2-tools/Mac.md) | Python 3.12+、系统 OpenSSH、en0 直连 |

1. 按平台下载并核对 SHA-256，只解压工具 ZIP。需要 [Python](https://www.python.org/downloads/) 标准库，无需另装第三方库。
2. 将本车的专用升级包 `RC712.zip` 和对应签名 `RC712.zip.sig` 原样放到工具旁边。两者不在公开下载中。旧版文件改名和 GitHub 自动生成的 Source code 压缩包都不能代替。
3. 在工具目录打开终端，Windows 运行 `.\vw-install.exe files`，Mac 运行 `./vw-install files`。看到 `SIGNATURE OK` 和 `Local checks passed` 后，才可按平台指南核对车机状态。文件验签通过仍需检查设备匹配情况。

开始前请核对原机备份及配对恢复盘。车辆停稳挂 P 挡，保持供电稳定，结束导航和通话，暂停播放并断开投屏。任何校验失败都请停止操作。

## 使用前请阅读

大众 ID3001 全屏 CarPlay 是由一二三亖本人开发和维护的**闭源项目**。

- **程序授权**　仅供个人非商业使用。未经作者事先书面授权，禁止商业销售、付费分发、捆绑销售或用于收费安装、代刷等服务。
- **文档授权**　公开说明和安装指南采用 [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.zh-hans)。该许可不适用于程序。详见[程序与文档授权条款](LICENSE)。
- **设备兼容性**　验证结果仅适用于上面列出的配置。我不保证其他设备兼容，也不承担自行移植或跨设备安装造成的损失。详见[风险与责任说明](DISCLAIMER.md)。
- **操作基础**　使用前需要掌握命令行和 SSH 的基本操作，能独立核对固件版本、验证备份并执行回滚。如果看不懂校验结果，或不清楚启动失败后如何恢复，请先不要安装。
- **AI 辅助部署**　如需 AI 协助，我建议优先选用熟悉 Linux、Shell 和车机调试的国外模型。先让模型解释每条命令会改动哪些文件、失败后如何恢复，再逐条核对。请勿直接执行未经确认的写入命令，也不要上传密钥、配对信息或原车备份。

## 界面预览

| 应用主页 | 地图与音乐分屏 |
| :--- | :--- |
| [![CarPlay 应用主页，左侧为快捷栏，右侧为三行五列应用图标](docs/images/carplay-apps.png)](docs/images/carplay-apps.png) | [![CarPlay 分屏，左侧显示高德地图，右侧显示目的地和音乐控制卡片](docs/images/carplay-dashboard.png)](docs/images/carplay-dashboard.png) |
| **QQ 音乐** | **高德地图车道级导航** |
| [![QQ 音乐首页，显示收藏、播放历史和推荐歌单](docs/images/carplay-music.png)](docs/images/carplay-music.png) | [![高德地图导航画面，显示转向提示、车道指引和剩余里程](docs/images/carplay-navigation.png)](docs/images/carplay-navigation.png) |

## 功能与操作

| 功能 | 操作及效果 | 验证状态 |
|---|---|---|
| 全屏显示 | 从 App-Connect 选择 iPhone，地图和应用铺满屏幕，左右边缘可触控 | 验证通过 |
| 图标与分屏 | 自动请求 304 × 136 毫米的显示区域，调整图标大小及地图、音乐卡片排列 | 验证通过 |
| 手势侧栏 | 右挥显示宽 195 像素的原车栏，左挥或移开手后收起 | 验证通过 |
| 手机选择页 | 点击 CarPlay 中的 Volkswagen 返回设备列表，选择 iPhone 可再次进入全屏 | 验证通过 |
| 通知栏 | 隐藏顶部短横条，仍可从屏幕顶部中间下拉 | 验证通过 |
| 原厂主页 | 四张卡片常驻 | 验证通过 |
| 开机加载 | 正常重启后继续加载全屏布局和显示修正程序 | 验证通过 |
| 原厂导航联动 | 路线引导期间切换原厂地图全屏，结束引导后恢复四卡布局 | 验证通过 |

**已知问题**　上滑收起通知栏时，露出的 CarPlay 画面可能短暂变黑，收起后恢复。若黑屏持续或原车触摸失灵，请停止操作并联系具备原厂恢复能力的维修人员。

### 显示参数

1560 × 700 是投屏分辨率。304 × 136 毫米是车机向 iPhone 请求的显示区域尺寸，用于计算界面比例。原车屏幕和原厂导航的分辨率保持不变。

手机若在开机阶段抢先连入，图标仍可能暂时偏大。启动初期仅在条件允许时尝试一次自动断开与重连。遇到通话、导航或音频占用时，修正可能延后。若图标仍偏大，请在停车、无通话导航及播放时暂时断开投屏，等车机空闲后再连接。避免反复重连。

## 版本说明

本版更新启动脚本 `/vw/hmiroot.sh`，新增 `/vw/ui3rc712/` 和外置布局 `ui3-rc712.jar`。保留原厂 `MIBHMI`、`viewhandler.jar`、旧版 `ui3-layout.jar` 和 RC7.1.1 回退文件。

启动健康检查异常时会尝试恢复。主动回滚的目标是 RC7.1.1，配对 U 盘可能进入原厂恢复流程，两者用途不同。请保管好电脑备份、恢复盘和本地专用文件。

## 验证范围

| 项目 | 结果 |
|---|---|
| 单次试装、下次启动回退、原厂底部音量条恢复 | 验证通过 |
| 常驻后再次启动、显示修正与后台守护交接 | 验证通过 |
| V5 音频与导航图标切换、顶部单条显示 | 验证通过 |
| Apple 芯片 Mac 工具离线验签、错误拦截 | 验证通过 |
| Windows x64 工具 | 构建结果一致，启动与安装流程已模拟检查，未在原生 Windows 上联机验证 |
| Intel Mac 工具 | 已检查构建和架构，未在 Intel Mac 上联机验证 |

Windows 的操作设备、系统版本及安全策略不同，实际操作可能有差异。详见 [Release 说明](https://github.com/hbiszxm/VW-ID3001-CarPlay/releases/tag/v3.0-rc7.1.2-tools)。

## 免责声明

**没有车机部署和恢复经验，禁止操作。操作不当可能导致车机变砖。**

本项目为非官方二次开发，供获授权的个人非商业研究与维护使用。修改启动入口可能导致黑屏、触摸失灵、投屏中断或反复重启。自动恢复和配对 U 盘均有生效条件，无法保证在所有故障下恢复。请勿在行驶中操作。

[风险与责任说明](DISCLAIMER.md) · [版本开发与许可说明](NOTICE.md) · [程序与文档授权条款](LICENSE)

---

## 感谢与支持

从 CarPlay 全屏到挥手调出原车侧栏，很多改进都来自车友们的反馈。谢谢你们愿意花时间试用，把遇到的问题和使用感受告诉我。

如果这个项目让你用车更顺手，欢迎点一颗 Star，也可以用微信扫码请我喝杯咖啡。赞赏完全自愿。每一份支持，都是我继续开发、测试和维护这个项目的动力。

<p align="center">
  <img src="docs/images/wechat-appreciation.jpg" alt="一二三亖的微信赞赏码" width="320">
</p>
