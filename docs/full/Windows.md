# 大众 3001 · Ultra Full 安装与回滚 · Windows

**RC7.1.2 + V6 + A5.2.12 · Ultra Full RC2 · 预发布**

限 SW 3001 / HCN1.1.153 / skin1、已获授权的本车 root SSH。Ultra 是项目代号。此包基于常规 CarPlay，在车机上叠加车况与空调界面，与 Apple 官方 CarPlay Ultra 无关。

> 仅离线验证。整合包未在出厂车机上安装。更改启动入口可能导致黑屏或反复重启。第 1 节可断网完成。第 2 节起需要车机，第 3B 节的恢复、安装、常驻和回滚会写车机。每次只执行一个步骤，出现异常就停下。请勿整篇粘贴进终端。
>
> V6 只改音量显示。停车时逐次短按音量加减，核对每个原车步进亮灭一格，分别检查静音、媒体与导航。

> 原厂机按 1 → 2 → 3A → 4 → 5 → 6 操作。第 7 节为可选回滚。改装机先备份，只有单独改过布局 JAR 才考虑 3B。若已安装其他全屏布局、旧版全量包或增量版，请保留现状，不能叠装。
>
> 包含原厂固件对照文件，仅供有权维护的匹配车辆本地使用。请勿自行转发。勿混用旧版签名、恢复盘或其他车辆的备份。安装无需旧版或旧配对资料。SSH 未授权时请停止，本包不含登录凭据。

[下载 Windows 完整包](https://github.com/ZXM3666/VW-ID3001-CarPlay/releases/download/v3.0-ultra-a5.2.12-full-rc2/VW3001-Ultra-RC712-V6-A5212-Full-RC2-Windows-x64.zip) · [发布校验表](https://github.com/ZXM3666/VW-ID3001-CarPlay/releases/download/v3.0-ultra-a5.2.12-full-rc2/SHA256SUMS.txt) · [实车操作图解](https://github.com/ZXM3666/VW-ID3001-CarPlay/blob/v3.0-ultra-a5.2.12-full-rc2/docs/Guide.md)

本平台 ZIP 的 SHA-256 为 `dc6fef886bc70efad81985f1f0320d9e6903314406a0a11870d3228aabf5a313`。

## 1. 准备工具和离线验包

使用 Windows 10/11 x64 和 PowerShell。准备 64 位 Python 3.13 或更新版本，可从 [Python 官网](https://www.python.org/downloads/windows/) 安装。启用 Python Launcher 或将 python 加入 PATH。系统设置的可选功能中应有 OpenSSH 客户端。缺少时在管理员 PowerShell 中执行以下命令。

```powershell
Add-WindowsCapability -Online -Name OpenSSH.Client~~~~0.0.1.0
```

其余命令用普通 PowerShell 执行。把本版完整包 ZIP 放入用户下载目录，按实际情况调整第一行。执行前将 Get-FileHash 输出与随发布提供的 SHA256SUMS.txt 核对。目标文件夹必须尚未存在。

```powershell
Set-Location "$HOME\Downloads"
Get-FileHash -Algorithm SHA256 ".\VW3001-Ultra-RC712-V6-A5212-Full-RC2-Windows-x64.zip"
```

校验一致后解压。

```powershell
if (Test-Path ".\VW3001-Ultra-RC712-V6-A5212-Full-RC2-Windows-x64") { throw "Use a fresh directory" }
Expand-Archive -LiteralPath ".\VW3001-Ultra-RC712-V6-A5212-Full-RC2-Windows-x64.zip" -DestinationPath .
Set-Location ".\VW3001-Ultra-RC712-V6-A5212-Full-RC2-Windows-x64"
py -3 --version
ssh -V
```

若没有 py，可用 python --version。工具使用系统 OpenSSH 客户端和 Windows PowerShell 的 Find-NetRoute 与 Get-NetAdapter。

解压外层 ZIP 后可运行 `.\vw-install.exe --help` 查看命令。此时不会连接车机。

**仅解压外层 ZIP。** 当前目录应有安装器、`Full712.zip` 和 `Full712.zip.sig`。不要解压内层数据包。若缺失文件，重新下载对应平台完整包，勿混用增量版或 GitHub 自动生成的 Source code。以下命令只在电脑验签。

```powershell
.\vw-install.exe files
```

应同时出现 `SIGNATURE OK` 和 `Full712 local checks passed - Ultra A5.2.12`。安装器用内置公钥验证 Full712.zip 的 Ed25519 签名。此签名不代表 Apple 公证或 Windows 发布者认证。系统拦截、签名错误、文件不完整时停止，不关闭安全设置。后续操作始终在本目录执行。每次只跑当前步骤，失败时不要执行下一步。

## 2. 仅限获准的停车实测环境

车辆停稳挂 P 挡，稳定供电，停在大众原厂主页。停止导航引导、通话、收音机和媒体播放，退出泊车及语音，断开所有手机投屏和蓝牙，防止自动重连。拔下车机 USB 设备。准备一只单分区 FAT32 恢复盘，512 字节逻辑扇区，建议 4–16 GB，和独立的原厂恢复途径。此工具不会开启 SSH、修改授权、重启车机或更改系统服务失败策略。

将电脑 Wi-Fi 直接连接车机热点。核对本车已授权的 SSH 主机指纹，首次连接仅在与独立可信记录完全一致时接受。请勿套用其他车辆指纹。执行以下命令。

```powershell
ssh root@10.173.189.1 id -u
```
```powershell
ssh -o BatchMode=yes -o StrictHostKeyChecking=yes root@10.173.189.1 id -u
```

两次都应返回 `0`，第二次应无需交互。缺少授权、指纹变化、走 VPN 或代理网关时停止。工具不提供密钥。

如果重新打开终端，按实际解压路径重新进入目录。默认路径如下。

```powershell
Set-Location "$HOME\Downloads\VW3001-Ultra-RC712-V6-A5212-Full-RC2-Windows-x64"
```

## 3A. 备份和检查

先将设备当前的五个文件只读下载到电脑，再判断是否可安装。原厂和改过的车机均可先备份。不要删除旧车机上的任何文件。

```powershell
.\vw-install.exe backup
```

应显示 `Backup verified`。每次都新建 `%LOCALAPPDATA%\VW-ID3001-Backups\Full712-随机串`，备份 hmiroot.sh、runHMI.sh、viewhandler.jar、MIBHMI 主程序 JAR 和 vw-hmi.service，以及文件摘要和启动编号。备份只包含这些文件内容，不能代替完整固件。遇到 CHANGED 请记下路径。

```powershell
.\vw-install.exe check
```

| 结果 | 接下来 |
|---|---|
| FACTORY READY 和本次启动编号 | 直接进入第 4 节，跳过 3B |
| MODIFIED JAR，且 3A 只有 viewhandler.jar 为 CHANGED | 工具按预期停止安装。优先使用原改装工具回滚，或按 3B 恢复 |
| 其他关键文件不匹配、旧启动目录、其他外置布局、缓存或权限不匹配 | 保留备份，使用原版本的回滚流程还原，重启后重新做 3A。没有可靠恢复来源时停止 |
| 本版已经在试用或常驻 | 不重复安装，用 status 和 verify 检查，按第 5–7 节选择保留或回滚 |

## 3B. 可选，仅恢复修改过的 viewhandler.jar

**原厂机跳过。** 仅支持 `/vw/hmi/Resources/skin1/viewhandler.jar` 单独改变，而且固件、其余关键文件、权限、属主、SMACK 标签、挂载和当前 HMI 运行状态均匹配。这个命令会移除该 JAR 里的旧改装。即使版本号相同也不能跨固件、皮肤或车型混用。请先确认允许放弃旧改装并具备独立原厂恢复手段。此时还没有本次安装的 USB 恢复功能。

```powershell
.\vw-install.exe restore-jar --parked-confirm
```

独立恢复先重复整套电脑备份，再把改过的布局原样保存两份到车机 `/vw/.jar5212-随机串/` 的 before.jar、spare.jar。电脑备份内的 recovery-slot.txt 指向对应目录。校验无误才在同一文件系统原子替换为签名包内的原厂布局。原厂 SHA-256 为 `781a050ef2315797e9a20a578e368948271566208c743c898a95b0b6a56f391b`。不替换 MIBHMI 主程序。

看到 `JAR RESTORED` 后正常重启一次，保持手机断开，确认原厂主页、触摸正常，重新连接热点。若中断先查状态和备份，不反复执行。只有以下两项分别出现 `FACTORY VERIFIED` 和 `FACTORY READY` 才继续。

```powershell
.\vw-install.exe verify
```

```powershell
.\vw-install.exe check
```

## 4. 安装和制作本次恢复盘

按照第 2 节重新确认停车、供电、空闲和手机断开。执行一次。

```powershell
.\vw-install.exe install --parked-confirm
```

安装时会重新核对实际文件并自动备份。若发现其他改动，保存当前文件后停止。记下**这一次 install** 的 `Backup verified` 路径，检查包含 `UI3SAFE5.KEY`。单独 backup 或恢复产生的备份没有这把密钥。

安装器在车机的 `/vw/ui3clima5212` 另存三份原厂启动文件及一份原厂布局，建立外置 `ui3-clima5212.jar` 和 `ui3-clima-a5212.enabled`，最后切换 /vw/hmiroot.sh。原厂布局匹配时保留原文件。无需手动复制任何 JAR。

**仅当出现 FULL712 ARMED 才继续。** 如果断线或超时，先重连执行以下查询。ARMED 表示待重启，不能重复安装。准备好恢复盘后才进行首次重启。

```powershell
.\vw-install.exe status
```

**首次重启前制作本次恢复盘。** 将准备好的空白 FAT32 盘接在电脑上，输入上述备份路径和正确的 U 盘路径。命令只复制密钥，不格式化磁盘。

```powershell
$B = Read-Host '输入 Backup verified 后的目录路径，不加引号'
$U = Read-Host '输入空白恢复盘根目录，例如 E:\'
$K = Join-Path $U 'UI3SAFE5.KEY'
if (Test-Path $K) { throw 'Do not overwrite a recovery key' }
Copy-Item -LiteralPath (Join-Path $B 'UI3SAFE5.KEY') -Destination $K -ErrorAction Stop
if ((Get-FileHash (Join-Path $B 'UI3SAFE5.KEY')).Hash -ne (Get-FileHash $K).Hash) { throw 'Key mismatch' }
Write-Output 'Recovery key verified'
```

确认 `Recovery key verified`，安全弹出并保留在手边。正常启动期间不要插入车机。该文件只用于标识本次安装，旧密钥无效。若尚未重启就需要取消，保持空闲并执行第 7 节回滚。

## 5. 首次重启与验收

保持停车、手机断开，用电源键正常重启一次，看到开机画面后松开。主页加载后，电脑重新连车机热点，再执行以下命令。

```powershell
.\vw-install.exe status
```
```powershell
.\vw-install.exe verify
```

应显示 `FULL712 TRIAL` 和 `HANDOFF COMMITTED`，请求 304 × 136 毫米、画布 1560 × 700。若守护仍在交接，保持手机断开，等待后再次查看。静态请求不能证明手机本次实际选用了该参数。没有通过检查时不要 retain。

确认后连接手机并逐项试用。

- CarPlay 直接全屏，检查高德分屏、图标、边缘触摸和缩放。右挥显示 195 像素原车栏，左挥或手移开后收回。顶部短横条隐藏，仍可从上沿下拉通知栏。
- Volkswagen 返回 App-Connect 手机选择页，点当前 iPhone 返回全屏。原车导航主页保留四张标准卡片、卡片间透明、跟随原车状态显隐和开始引导后自动全屏。
- V6 顶部音量条按音源步长分段。低音量下短按一次加号、一次减号，应各变化一格并回到原值。媒体用双音符，导航播报期间用方格旗，静音加斜线。首次播放、切换和恢复音量需实测。
- CarLife 保留适配，尚未实车验证。另测长时间停车、抢连、唤醒与实体键返回流畅度。原守护在满足其条件时可能尝试一次无线断开与重连。

### A5.2.12 浮窗验收

- 停车时检查 CarPlay 左侧主页键上方的白色风扇。点开后应保留投屏，看到左侧车况和右侧空调。点车速切换四款仪表，切换电耗统计周期。无数据时允许缺省，不用启动车辆测试速度。
- 核对常用、送风、加热、智能四页以及主副驾分区。隐藏车况后重开应保留选择。右挥 195 时浮窗保持，侧栏收起后点左侧应用应一次切换。点左上角 × 只关浮窗。关闭后应可拖动地图。
- 浮窗按键可改变实际车辆设置。初验只看状态即可。座椅手动按关 → 1 → 2 → 3 → 关循环。自动低中高受总开关及车辆状态限制。若另行测试，核对原车读数并自行恢复。禁止在行驶中操作。车况显示仅供参考。
- 没有风扇、触摸异常、显示缺项或数据明显不符时不执行常驻。先回到原厂界面，再按第 7 节回滚。此版本不含 Siri 控车及家庭自动化。

## 6. 选择是否常驻

**只试一次**时跳过 retain，下一次正常启动会尝试恢复原厂入口。**需要常驻**时，仅在本次试用启动内、上述检查全部正常后，重新满足第 2 步的停车和空闲条件，断开手机，执行以下命令。

```powershell
.\vw-install.exe retain --parked-confirm
```

看到 `FULL712 RETAINED` 后正常重启一次，再连回车机热点。

```powershell
.\vw-install.exe verify
```

应同时显示 `FULL712 RETAINED` 和 `HANDOFF COMMITTED`。确认后再连手机复查。启动监护约 120 秒未确认健康会请求在下次启动时恢复原厂入口。该机制依赖原启动脚本能被执行。

## 7. 一键回滚到原厂启动方式

适用本包试装、已保留或首次启动前取消。满足第 2 节的全部条件，关闭浮窗并退出投屏。下列两种方式任选一种。**不要运行其他版本的回滚工具。**

- 双击本目录 `rollback.cmd`，按 Y 确认，按 N 取消。程序会核对签名、当前版本和备份。
- 或在本目录执行同一个回滚动作。

```powershell
.\vw-install.exe rollback --parked-confirm
```

出现 `STOCK NEXT BOOT` 后正常重启一次，等主页恢复并重新连接热点。回滚不自动重启。然后执行以下命令。

```powershell
.\vw-install.exe verify
```

看到 `FACTORY VERIFIED` 后核对原厂界面、音量条与触摸。回滚恢复原厂启动入口和原厂布局选择，不恢复安装前的第三方改装，不恢复空调、座椅和手机设置，不执行整车重置。校验仅覆盖本包关注的原厂文件及加载状态。

若出现 `inactive Full backup`，表示仍保留未启用的扩展和回滚资料。可留在原处。如需归档或重装，在原厂已启动且空闲时再次执行以下两步。

```powershell
.\vw-install.exe rollback --parked-confirm
```

```powershell
.\vw-install.exe verify
```

出现 `ARCHIVED` 后车机备份在 `/vw/.full5212-saved-启动编号`。原改装布局的两份副本仍在单独目录。若仅显示 `ALREADY STOCK`，无需继续操作。

## 8. 异常处理

| 现象 | 处理 |
|---|---|
| 校验不符、unknown、unsupported、site attributes、其他改装 | 立即停止，保留完整输出，勿强制覆盖或删除备份。 |
| busy、moving、reconnecting、audio | 先恢复第 2 步条件，使用 status 核实当前状态。 |
| ARMED | 已写入，尚未加载。先核对本轮备份和恢复盘，勿重复安装。 |
| not healthy、handoff 未确认 | 保持停车，等待后重查。仍失败则不常驻，必要时按第 7 步回滚。 |
| 无法 SSH、主页无法正常显示 | 有现场恢复条件时，可在停车状态按下文尝试一次配对恢复。持续异常时停止反复重启和写入。 |

**配对盘应急恢复**依赖本次安装的启动入口和车机识别 USB。只接入本次恢复盘，其他 USB 拔下，正常启动一次。若盘被及时识别，程序会尝试切回原厂。识别较晚可能只标记下一次启动回退。能连接后先用 status 核对。无法确认、反复黑屏或启动入口损坏时交给具备原厂恢复能力的人员处理。配对盘不含原厂固件，不能代替完整救援介质。

## 随包资料

查看包内的 `Tests.md`、`DISCLAIMER.md`、`NOTICE.md` 和 `LICENSE`。本项目由一二三亖维护。请参阅[授权与来源](https://github.com/ZXM3666/VW-ID3001-CarPlay/blob/v3.0-ultra-a5.2.12-full-rc2/NOTICE.md)和[本次验证范围](https://github.com/ZXM3666/VW-ID3001-CarPlay/blob/v3.0-ultra-a5.2.12-full-rc2/docs/full/Tests.md)。
