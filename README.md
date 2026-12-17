# 大众 ID3001 全屏 CarPlay

**UI3.0 RC7.1.2 + V5** · Full 完整直装包预发布　·　SW 3001 / HCN1.1.153 / skin1

**抖音号**　`zxm_3666`　·　**需要商店版，请联系 NULL 大神。**

CarPlay 以 **1560 × 700** 全屏显示。右挥可调出原车侧栏，左挥或移开手即可收起。地图和音乐分屏保留原有比例。

[版本选择](#版本选择) · [下载安装包](#下载前请确认) · [新版功能](#新版功能) · [界面预览](#界面预览) · [功能与操作](#功能与操作) · [验证范围](#验证范围) · [感谢与支持](#感谢与支持)

> [!WARNING]
> **操作不当可能导致车机无法启动（变砖）。没有车机部署和恢复经验，禁止操作。**
>
> - **专业能力**　操作人员必须能独立核对固件和项目版本、判断命令的影响，并在启动异常时执行回滚。
> - **AI 辅助**　请先评估 AI 的技术能力，确认它了解本项目当前版本的安装条件、文件改动和回滚流程。逐条核实命令，无法判断后果时请停止操作。
> - **回滚准备**　部署前请备份原机文件，校验备份完整性，备好配对恢复盘，并确认如何回到升级前的版本。即使已备份，也无法保证在所有故障下恢复。

## 版本选择

**原厂未改的 3001 车机**可下载 [Mac 完整包](https://github.com/ZXM3666/VW-ID3001-CarPlay/releases/download/v3.0-rc7.1.2-full-rc2/VW-ID3001-RC7.1.2-V5-Full-macOS-Universal.zip) 或 [Windows 完整包](https://github.com/ZXM3666/VW-ID3001-CarPlay/releases/download/v3.0-rc7.1.2-full-rc2/VW-ID3001-RC7.1.2-V5-Full-Windows-x64.zip)。每个平台只需一个 ZIP，已含安装器、数据包、签名和安装回滚指南。无需旧版或另取配对文件。仍需本车已授权的 SSH 管理权限并通过原厂预检。

| 车机当前状态 | 应选版本 | 未保留试装或主动回滚后 |
| --- | --- | --- |
| 出厂未改，且符合上方固件和皮肤要求 | [Full 完整直装包 · 预发布](https://github.com/ZXM3666/VW-ID3001-CarPlay/releases/tag/v3.0-rc7.1.2-full-rc2)，仅通过离线测试 | 尝试恢复原厂启动入口和原厂布局 |
| 已配对并常驻 RC7.1.1，使用原厂底部音量条 | [增量升级工具 · 已实车验证](https://github.com/ZXM3666/VW-ID3001-CarPlay/releases/tag/v3.0-rc7.1.2-tools) | 恢复 RC7.1.1，保留全屏 |
| 已常驻 RC7.1.2 + V5 | 无需重装，继续使用安装时的工具 | 以原安装路径为准 |
| 其他改装、试装中或版本不明 | 先核对安装记录，勿覆盖 | 勿混用恢复盘或脚本 |

Full 沿用 RC7.1.2 + V5 的界面。变化集中在首次安装、备份与回滚。**增量版的实车结果不能证明 Full 已在原厂车机上验证。** [查看 Full 测试范围](docs/full/Tests.md)

## 新版功能

**V5 顶部音量条**　播放音乐时调节音量，顶部显示双音符。导航提示正在播报时调节，图标切换为方格旗。播报结束后再调音乐，图标切回双音符。静音时对应图标带斜线。仅打开地图不会切换音量通道。首次播放前也可显示提示，能否调节及上次音量的恢复仍由原车管理。

![V5 顶部音量条的音频、导航播报及两种静音状态](docs/images/volume-v5.png)

**显示比例自动修正**　开机时先请求 304 × 136 毫米的显示尺寸。参数生效且交接成功后，由车机界面程序的 Java 后台线程继续检查，早期守护进程退出。交接未完成时保留原守护。手机提前连接时，程序会等待合适的空闲时机，减少图标偏大、分屏排列变化的问题。

**先试用，再保留**　Full 在电脑保存并回读校验 5 项原厂文件，车机另存 3 份独立启动脚本副本。试装后需要在本次启动内完成验收并主动保留，未保留时下次正常启动会尝试回退。两种安装路径的恢复目标见[版本选择](#版本选择)。

## 下载前请确认

仅在本人拥有或获准维护的车机上使用。需要已授权的 SSH 连接、核实过的主机指纹和现场恢复条件。全程停车挂 P 挡、保持供电稳定，结束导航与通话、暂停播放并断开投屏。

### Full 完整直装包 · 预发布

[发布页](https://github.com/ZXM3666/VW-ID3001-CarPlay/releases/tag/v3.0-rc7.1.2-full-rc2) · [文件校验表](https://github.com/ZXM3666/VW-ID3001-CarPlay/releases/download/v3.0-rc7.1.2-full-rc2/SHA256SUMS.txt) · [测试范围](docs/full/Tests.md)

| 平台 | 电脑端下载 | 安装与回滚 | 运行环境 |
|---|---|---|---|
| macOS · Apple 芯片及 Intel | [Mac 完整包](https://github.com/ZXM3666/VW-ID3001-CarPlay/releases/download/v3.0-rc7.1.2-full-rc2/VW-ID3001-RC7.1.2-V5-Full-macOS-Universal.zip) | [Mac 指南](docs/full/Mac.md) | Python 3.12+、系统 OpenSSH、en0 直连 |
| Windows x64 | [Windows 完整包](https://github.com/ZXM3666/VW-ID3001-CarPlay/releases/download/v3.0-rc7.1.2-full-rc2/VW-ID3001-RC7.1.2-V5-Full-Windows-x64.zip) | [Windows 指南](docs/full/Windows.md) | 64 位 Python 3.13+、PowerShell、系统 OpenSSH |

1. 对照校验表核对平台 ZIP，解压外层，打开包内 `README.md`。保留程序旁的 `Full712.zip` 和 `Full712.zip.sig` 原样。GitHub 自动生成的 Source code 只含仓库文档和预览。
2. 已下载上一次 Full Tools RC1 的用户也可单独补齐 [Full712.zip](https://github.com/ZXM3666/VW-ID3001-CarPlay/releases/download/v3.0-rc7.1.2-full-rc2/Full712.zip) 和 [Full712.zip.sig](https://github.com/ZXM3666/VW-ID3001-CarPlay/releases/download/v3.0-rc7.1.2-full-rc2/Full712.zip.sig)。两版使用相同的安装器和签名。不要混用增量版。
3. 按平台指南执行 `files` 离线验签。成功后也需通过原厂预检。Full 使用 `install` 启动一次试装，确认效果后才使用 `retain`。不要套用增量版的 `trial` 命令。

### RC7.1.1 增量升级工具

适用于已配对的 RC7.1.1 原厂底部音量条常驻版。该工具另需本车的配对文件，不随 Full 提供。只使用 `RC712.zip` 及其签名和同版电脑工具。[发布页](https://github.com/ZXM3666/VW-ID3001-CarPlay/releases/tag/v3.0-rc7.1.2-tools) · [Mac 指南](https://github.com/ZXM3666/VW-ID3001-CarPlay/releases/download/v3.0-rc7.1.2-tools/Mac.md) · [Windows 指南](https://github.com/ZXM3666/VW-ID3001-CarPlay/releases/download/v3.0-rc7.1.2-tools/Windows.md) · [文件校验表](https://github.com/ZXM3666/VW-ID3001-CarPlay/releases/download/v3.0-rc7.1.2-tools/SHA256SUMS.txt)

## 使用前请阅读

大众 ID3001 全屏 CarPlay 是由一二三亖本人开发和维护的**闭源项目**。Full 随包提供安装、运行和恢复所需的可读脚本，开发工程不公开。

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

下表的实车结果来自已配对设备上的增量版。Full 采用同一外置布局，首次安装及运行仍待实测。

| 功能 | 操作及效果 | 验证状态 |
|---|---|---|
| 全屏显示 | 从 App-Connect 选择 iPhone，地图和应用铺满屏幕，左右边缘可触控 | 验证通过 |
| 图标与分屏 | 自动请求 304 × 136 毫米的显示区域，调整图标大小及地图、音乐卡片排列 | 验证通过 |
| 手势侧栏 | 右挥显示宽 195 像素的原车栏，左挥或移开手后收起 | 验证通过 |
| 手机选择页 | 点击 CarPlay 中的 Volkswagen 返回设备列表，选择 iPhone 可再次进入全屏 | 验证通过 |
| 通知栏 | 隐藏顶部短横条，仍可从屏幕顶部中间下拉 | 验证通过 |
| 原厂主页 | 常规主页一屏四张标准卡片，间隙透出地图。显隐跟随原车状态 | 验证通过 |
| 开机加载 | 正常重启后继续加载全屏布局和显示修正程序 | 验证通过 |
| 原厂导航联动 | 路线引导期间切换原厂地图全屏，结束引导后恢复四卡布局 | 验证通过 |

**CarLife**　保留全屏适配，尚未实车验证。

**已知问题**　上滑收起通知栏时，露出的 CarPlay 画面可能短暂变黑，收起后恢复。若黑屏持续或原车触摸失灵，请停止操作并联系具备原厂恢复能力的维修人员。

### 显示参数

1560 × 700 是投屏分辨率。304 × 136 毫米是车机向 iPhone 请求的显示区域尺寸，用于计算界面比例。原车屏幕和原厂导航的分辨率保持不变。

手机若在开机阶段抢先连入，图标仍可能暂时偏大。启动初期仅在条件允许时尝试一次自动断开与重连。遇到通话、导航或音频占用时，修正可能延后。若图标仍偏大，请在停车、无通话导航及播放时暂时断开投屏，等车机空闲后再连接。避免反复重连。

## 版本说明

两版均使用外置布局 `ui3-rc712.jar`，更新启动入口 `/vw/hmiroot.sh`，保留原厂 `MIBHMI` 和 `viewhandler.jar`。

- **Full** 从匹配的出厂状态建立独立备份和本次恢复盘配对。回滚后正常重启，再用 `verify` 确认 `FACTORY VERIFIED`。原厂文件和界面加载方式恢复后可保留失活的备份。用户设置及手机配对不清除。
- **增量版** 保留旧布局和 RC7.1.1 的回退文件。主动回滚目标为 RC7.1.1。配对 U 盘可能进入原厂恢复流程。

## 验证范围

**Full 完整直装包**已完成模拟安装、中断恢复及回滚检查。在 Apple 芯片 Mac 上验证了完整包的离线验签。Windows 为交叉编译和模拟，Intel Mac 仅核对架构。[完整验证说明](docs/full/Tests.md)

**增量版**在已配对设备上的验证结果如下。

| 项目 | 结果 |
|---|---|
| 单次试装、下次启动回退、原厂底部音量条恢复 | 验证通过 |
| 常驻后再次启动、显示修正与后台守护交接 | 验证通过 |
| V5 音频与导航图标切换、顶部单条显示 | 验证通过 |
| Apple 芯片 Mac 工具离线验签、错误拦截 | 验证通过 |
| Windows x64 工具 | 构建结果一致，启动与安装流程已模拟检查，未在原生 Windows 上联机验证 |
| Intel Mac 工具 | 已检查构建和架构，未在 Intel Mac 上联机验证 |

Windows 的操作设备、系统版本及安全策略不同，实际操作可能有差异。详见 [增量版 Release 说明](https://github.com/ZXM3666/VW-ID3001-CarPlay/releases/tag/v3.0-rc7.1.2-tools)。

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
