# 项目来源与修改说明

## 版本开发者

大众 ID3001 全屏 CarPlay UI3.0 RC7.1 由 **一二三亖**（抖音号 `zxm_3666`）本人在下列社区项目基础上进行二次开发，负责界面适配、功能整合及安装与恢复工具的开发。

## 技术来源

- [pat1011 / vw-carplay-fullscreen](https://github.com/pat1011/vw-carplay-fullscreen) 提供大众 SW 3001 的 CarPlay 全屏适配基础。早期版本沿用了尺寸补丁和 Attach Loader 的实现。
- [jasonchen520520 / IDBOSS](https://github.com/jasonchen520520/IDBOSS/tree/main/plugins/carplay-carlife-fullscreen-v6) 的公开适配记录提供了 CarLife 投屏面名称、App-Connect 选择页偏移等技术参考。
- 早期项目中的代理、运行脚本与工具部分源自 ID.4 CROZZ 社区的 SW 3001 / HCN1.1.153 适配方案。相关权利归原作者所有。

## 主要变更

| 版本 | 变更 |
|---|---|
| R3、P2、D2 系列 | 调整主页四卡、导航联动、投屏过渡和显示参数，增加早连处理 |
| UI1、UI2 系列 | 整合界面布局与手势，改进触摸恢复、App-Connect 页面切换及通知栏显示 |
| UI3.0 RC1–RC6 | 改为加载外置布局，合并显示修正程序，加入启动监护、配对 U 盘识别和回滚 |
| UI3.0 RC7、RC7.1 | 支持从指定试用状态升级至常驻模式，默认请求 304 × 136 毫米，增加逐次启动确认、独立回滚和电脑端管理工具 |

历史方案中的代理和脚本名称仅说明技术来源。RC7.1 的文件组成与适用条件见[版本说明](README.md#版本说明)。

## 署名与许可

适用 [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.zh-hans) 的文档、脚本和改编内容须保留作者署名、原始链接和许可信息，说明修改内容，并遵守非商业性使用和相同方式共享条款。上游作者未为改编版本提供担保。

厂商固件、原厂 JAR、商标及第三方组件的权利归各自权利人。外置布局含基于原厂类生成的内容，仅限配对设备的个人使用，请勿公开分发完整安装包或含该布局的源码包。权利人可通过项目维护渠道提出异议，提供相关文件路径和权属说明，勿附带设备私有资料。

[许可条款](LICENSE) · [免责声明](DISCLAIMER.md) · [返回项目说明](README.md)
