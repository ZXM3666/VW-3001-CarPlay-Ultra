# RC7.1.2 + V5 Full · Windows 完整直装包

**一二三亖** · [完整包预发布](https://github.com/ZXM3666/VW-ID3001-CarPlay/releases/tag/v3.0-rc7.1.2-full-rc2) · [下载 Windows ZIP](https://github.com/ZXM3666/VW-ID3001-CarPlay/releases/download/v3.0-rc7.1.2-full-rc2/VW-ID3001-RC7.1.2-V5-Full-Windows-x64.zip) · [SHA-256](https://github.com/ZXM3666/VW-ID3001-CarPlay/releases/download/v3.0-rc7.1.2-full-rc2/SHA256SUMS.txt)

> [!WARNING]
> **Full 仅通过离线测试，未在原厂车机上试装。** 本平台 ZIP 已含程序、安装数据和签名。第 1 步可以离线检查工具，第 2 步起需要连接车机，第 4 步会写入。原厂 HMI 异常可能触发重启。没有部署和现场恢复经验请勿操作。

[验证范围](https://github.com/ZXM3666/VW-ID3001-CarPlay/blob/main/docs/full/Tests.md) · [风险与恢复](https://github.com/ZXM3666/VW-ID3001-CarPlay/blob/main/DISCLAIMER.md) · [来源说明](https://github.com/ZXM3666/VW-ID3001-CarPlay/blob/main/NOTICE.md)

仅用于已有合法 SSH 管理权限、原厂未修改的 SW 3001 / HCN1.1.153 / skin1，预检会核对原厂启动、界面、显示服务和系统环境。现有 RC7.1.2 常驻版、RC7.1.1、R2 或其他改装车机均不支持覆盖。无需旧包、历史备份、旧配对文件或开发用 JDK。

## 1. 准备工具和离线验包

使用 Windows 10/11 x64 和 PowerShell。准备 64 位 Python 3.13 或更新版本，可从 [Python 官网](https://www.python.org/downloads/windows/) 安装。启用 Python Launcher 或将 python 加入 PATH。系统设置的可选功能中应有 OpenSSH 客户端。缺少时在管理员 PowerShell 中执行以下命令。

```powershell
Add-WindowsCapability -Online -Name OpenSSH.Client~~~~0.0.1.0
```

其余命令用普通 PowerShell 执行。把本版完整包 ZIP 放入用户下载目录，按实际情况调整第一行。执行前将 Get-FileHash 输出与随发布提供的 SHA256SUMS.txt 核对。目标文件夹必须尚未存在。

```powershell
Set-Location "$HOME\Downloads"
Get-FileHash -Algorithm SHA256 ".\VW-ID3001-RC7.1.2-V5-Full-Windows-x64.zip"
```

校验一致后解压。

```powershell
if (Test-Path ".\VW-ID3001-RC7.1.2-V5-Full-Windows-x64") { throw "Use a fresh directory" }
Expand-Archive -LiteralPath ".\VW-ID3001-RC7.1.2-V5-Full-Windows-x64.zip" -DestinationPath .
Set-Location ".\VW-ID3001-RC7.1.2-V5-Full-Windows-x64"
py -3 --version
ssh -V
```

若没有 py，可用 python --version。工具使用系统 OpenSSH 客户端和 Windows PowerShell 的 Find-NetRoute 与 Get-NetAdapter。

解压外层 ZIP 后可运行 `.\vw-install.exe --help` 查看命令。此时不会连接车机。

**仅解压外层 ZIP。** 当前目录应有安装器、`Full712.zip` 和 `Full712.zip.sig`。不要解压内层数据包。若缺失文件，重新下载对应平台完整包，勿混用增量版或 GitHub 自动生成的 Source code。以下命令只在电脑验签。

```powershell
.\vw-install.exe files
```

应同时出现 `SIGNATURE OK` 和 `Full712 local checks passed`。安装器用内置公钥验证 Full712.zip 的 Ed25519 签名。此签名不代表 Apple 公证或 Windows 发布者认证。系统拦截、签名错误、文件不完整时停止，不关闭安全设置。后续操作始终在本目录执行。每次只跑当前步骤，失败时不要执行下一步。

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

## 3. 检查原厂状态

```powershell
.\vw-install.exe status
```
```powershell
.\vw-install.exe check
```

原厂状态应显示 `FACTORY VERIFIED`，预检应显示 `FACTORY READY` 和启动编号。检查有无投屏、通话、音源、导航和车辆静止等状态。预检不会写入车机。其他状态请看第 8 节。可选的单独备份命令如下。

```powershell
.\vw-install.exe backup
```

## 4. 从原厂安装，一次试用

再次确认车辆和电源状态。只执行一次。

```powershell
.\vw-install.exe install --parked-confirm
```

安装器自动把本车 hmiroot.sh、runHMI.sh、viewhandler.jar、MIBHMI 主 JAR 和 vw-hmi.service 保存到 `%LOCALAPPDATA%\VW-ID3001-Backups\Full712-随机串`，回读校验，另外生成本轮专用恢复密钥。请记下本次 `Backup verified` 输出的路径，保留整份目录，勿外传。车机端另存三个独立原厂启动副本。原厂两个 JAR 不被替换，外置布局使用 ui3-rc712.jar。

只有出现 `FULL712 ARMED` 才可以继续。超时或断线时先用 status 核实，不能重复安装。单独 backup 的目录没有密钥。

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
- V5 顶部条显示当前音量通道。媒体用双音符，导航播报期间用方格旗，静音加斜线。首次播放、切换和恢复音量需实测。
- CarLife 保留适配，尚未实车验证。另测长时间停车、抢连、唤醒与实体键返回流畅度。原守护在满足其条件时可能尝试一次无线断开与重连。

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

## 7. 一条命令回滚原厂

回滚仅撤销本工具的启动入口和外置布局选择，不清空用户数据、手机配对或车辆设置。满足第 2 步的停车和空闲条件，保留车机网络。

```powershell
.\vw-install.exe rollback --parked-confirm
```

出现 `STOCK NEXT BOOT` 后正常重启一次，等原车主页恢复再连回热点。

```powershell
.\vw-install.exe verify
```

确认 `FACTORY VERIFIED` 并目测原厂界面、音量条和触摸。校验范围是原厂启动文件、原厂程序和 HMI 实际加载路径。当前已建立的投屏会话应在重启前断开。不会强制改写手机或删除显示服务数据。

为了不在运行中移除打开的文件，回滚后可保留未启用的扩展和备份。显示 `inactive Full backup` 时，如需清理外置布局入口或重新试装，在原厂已启动、空闲时再次执行同一条 rollback。出现 `ARCHIVED` 和 `ALREADY STOCK` 后，旧目录已移到车机 /vw/.full712-saved-启动编号，副本继续保留。

## 8. 异常处理

| 现象 | 处理 |
|---|---|
| 校验不符、unknown、unsupported、site attributes、其他改装 | 立即停止，保留完整输出，勿强制覆盖或删除备份。 |
| busy、moving、reconnecting、audio | 先恢复第 2 步条件，使用 status 核实当前状态。 |
| ARMED | 已写入，尚未加载。先核对本轮备份和恢复盘，勿重复安装。 |
| not healthy、handoff 未确认 | 保持停车，等待后重查。仍失败则不常驻，必要时按第 7 步回滚。 |
| 无法 SSH、主页无法正常显示 | 有现场恢复条件时，可在停车状态按下文尝试一次配对恢复。持续异常时停止反复重启和写入。 |

**配对盘应急恢复**依赖本次安装的启动入口和车机识别 USB。只接入本次恢复盘，其他 USB 拔下，正常启动一次。若盘被及时识别，程序会尝试切回原厂。识别较晚可能只标记下一次启动回退。能连接后先用 status 核对。无法确认、反复黑屏或启动入口损坏时交给具备原厂恢复能力的人员处理。配对盘不含原厂固件，不能代替完整救援介质。

## 许可

开发工程不公开，随包提供安装、运行和恢复必需的脚本，仅供个人非商业使用。本文由一二三亖维护，按 CC BY-NC-SA 4.0 共享。详见[项目许可](https://github.com/ZXM3666/VW-ID3001-CarPlay/blob/main/LICENSE)。
