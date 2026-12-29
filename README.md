# CellRelay 网卡端（QDC507）

这是 CellRelay 的网卡端程序。把一块插着 SIM 卡的 QDC507 4G 网卡刷上它，再配合 iPhone 上的 CellRelay App（即将上架 App Store），就能在任何地方用这张卡打电话、接电话、收发短信。网卡留在家里或办公室通电即可，手机在外面通过网络连接它。

安装包里的程序是一个静态链接的 ARMv7 可执行文件，自己经 QMI 访问基带（短信、通话、SIM 状态、eSIM 列表），自己完成通话音频的路由和 PCM 桥接，纯供电时用固件自带的工具拨号上网，不依赖任何第三方网页管理组件。

## 准备

需要一块 QDC507（MDM9607，Linux 3.18.44，ARMv7），已开启 root ADB；一台装有 `adb` 的电脑；一张开通了语音、短信和数据的 SIM 卡；一部装好 CellRelay App 的 iPhone。

**语音驱动。** 通话音频需要两个内核驱动 `qdc507_aprv3.ko` 和 `qdc507_voice.ko`。从 0.9.15 起安装包已经带上，安装时会自动放进配置目录的 `voice/` 并在启动后加载，不用另外准备。旧版安装包不含驱动：装过 module-web 0.3.43 的网卡可以从 `/usrdata/qdc-web/standalone/voice/` 拷贝。没有驱动时短信和来电提醒照常可用，只是 App 里的通话没有声音。

## 刷写

最新版本是 0.9.16（`release/latest.json` 里记着当前版本和校验值）。也可以直接用网页刷写：用 Chrome 或 Edge 打开 [cellrelay.cihsaka.com/board](https://cellrelay.cihsaka.com/board/)，网卡接电脑后点“连接网卡”“安装或更新”。

手动刷写时，下载 [`release/cellrelay-qdc507-0.9.16.tar.gz`](release/) 并核对校验值（见 `release/SHA256SUMS`）：

```sh
(cd release && shasum -a 256 -c SHA256SUMS)
```

网卡用 USB 接电脑，确认 adb 能看到它：

```sh
adb devices -l
```

推送安装包并解压到临时目录，先做检查（不改动任何东西）：

```sh
adb shell 'umask 077 && mkdir -p /usrdata/cellrelay-stage'
adb push release/cellrelay-qdc507-0.9.16.tar.gz /usrdata/cellrelay-stage/kit.tgz
adb shell 'cd /usrdata/cellrelay-stage && tar -xzf kit.tgz && sh install.sh check /usrdata/cellrelay'
```

`check` 会核对每个文件的 SHA-256、CPU 和内核版本，列出可用空间、固件工具（`ql_manager_cli`、`alsaucm_test`、`insmod`）和语音驱动的状态。都正常后安装：

```sh
adb shell 'cd /usrdata/cellrelay-stage && sh install.sh install /usrdata/cellrelay'
```

用 0.9.15 及以后的新安装包时，驱动已经随安装自动放好，可以跳过这一步。只有用旧安装包或者驱动文件不在时，才需要手动放入（以从 module-web 的旧目录复制为例，你的文件在别处就换成对应路径）：

```sh
adb shell 'mkdir -p /usrdata/cellrelay/voice && cp /usrdata/qdc-web/standalone/voice/qdc507_*.ko /usrdata/cellrelay/voice/ && chmod 600 /usrdata/cellrelay/voice/*'
```

如果网卡上装过 module-web，先停用它的自启，避免两边同时操作基带和音频（把文件名改回来即可恢复）：

```sh
adb shell 'mv /usrdata/qdc-web/private/standalone-enabled /usrdata/qdc-web/private/standalone-enabled.off 2>/dev/null; true'
```

加入开机自启。根文件系统平时只读，下面的命令临时改成可写，建好链接后改回：

```sh
adb shell sh -s <<'BOARD'
set -eu
entry=/etc/rc5.d/S99cellrelay-agent
hook=/usrdata/cellrelay/cellrelay.init
if test -L "$entry" && test "$(readlink "$entry")" = "$hook"; then exit 0; fi
mount -o remount,rw /
ln -s "$hook" "$entry"
sync
mount -o remount,ro /
BOARD
```

最后重启网卡，删除临时目录：

```sh
adb shell 'rm -rf /usrdata/cellrelay-stage; sync; reboot'
```

网卡没有硬件随机源，开机后要等内核熵池就绪（约 1 分半）程序才开始工作。可以这样查看运行日志：

```sh
adb shell 'tail -n 30 /usrdata/cellrelay/agent.log'
```

正常时能看到 `local listener on <接口> <地址>:7780 (pairing and local links)`、`voice: drivers loaded and VoLTE calibration sent` 和 `modem watch started`。

## 配对

用数据线把网卡插到 iPhone（需要的话加转接头），打开 CellRelay App 按提示添加网卡。配对只在 USB 直连时进行；之后拔掉数据线，网卡接电源放在有信号的地方即可。每块网卡第一次启动时在板上生成自己的密钥，密钥不离开网卡。

## 升级与卸载

升级时先停止程序，再用新安装包的 `upgrade`，密钥和配对都会保留：

```sh
adb shell 'umask 077 && mkdir -p /usrdata/cellrelay-stage'
adb push cellrelay-qdc507-新版本.tar.gz /usrdata/cellrelay-stage/kit.tgz
adb shell '/usrdata/cellrelay/cellrelay.init stop'
adb shell 'cd /usrdata/cellrelay-stage && tar -xzf kit.tgz && sh install.sh upgrade /usrdata/cellrelay'
adb shell '/usrdata/cellrelay/cellrelay.init start; sleep 3; ps | grep cellrelay-agent'
```

0.9.16 起建议同时把 iPhone 上的 CellRelay App 更新到 1.10.0 (33) 或更新版本，两端配合改善通话回声、削顶与自动模式杂音。

卸载：`cellrelay.init stop`，按上面的方法临时改可写后删除 `/etc/rc5.d/S99cellrelay-agent`，再删除 `/usrdata/cellrelay`。

## 用安卓手机当网卡（测试版）

已 root（KernelSU）、Android 12 或更新的安卓手机也能当网卡用：下载 [`release/cellrelay-android-0.3.7.apk`](release/)，核对校验值（见 `release/SHA256SUMS`）后安装，打开 App 按“权限与授权”逐项授权，再点“启动中继”，然后在 iPhone 上配对。0.3.5 起可在“转发功能”里分别开关来电、去电、短信收发和开机启动（有“全部转发”“只转短信”“只转电话”三个预设），界面改为多彩配色。它不接管系统电话和短信，停止中继后手机照常使用。

## 配置目录里的文件

安装目录（`/usrdata/cellrelay` 或 `/data/cellrelay`）既放程序，也放配置。安装脚本会建立 `cellrelay-modem` 和 `cellrelay-voice` 两个指向主程序的链接，并写入 `modem-watch`（启用内置基带事件监视和纯供电拨号）与 `voice-setup`（启用开机语音准备）。删掉这两个文件即可关闭对应功能。

其他可选文件：`data-policy` 写 `0` 时不自动拨号；`audio-playback-device`、`audio-capture-device`、`audio-period`、`audio-periods` 可调整通话音频的设备和缓冲；`voice-driver-dir` 指定语音驱动目录；`esim-helper` 指定外部 LPA 程序（本程序能读出 eSIM 卡里的号码列表，下载、切换号码等写卡操作需要单独的 LPA）。

## 版本记录

- 0.9.16：修复 QDC507 通话上行音频的 ALSA XRUN 误报与预填不足：开播前推迟到收到首帧上行数据后再分次预填约 192 ms 静音，XRUN 恢复路径同样处理；需 iPhone App 1.10.0 (33) 起配合修复回声、削顶与自动模式杂音。
- 安卓 0.3.7（测试版）：来电号码在手机上分别为每部已配对的 iPhone 加密，随来电推送送达，中转服务器看不到号码，iPhone App 1.9.0 起系统来电界面一出现就能显示号码；换成与 iPhone 版一致的双听筒图标。
- 安卓 0.3.6（测试版，未单独发布）：高清通话按 16 kHz 传输，对方声音不再发闷（需 iPhone App 1.8.0 起）；修复部分通话里 iPhone 一侧的声音被误删。
- 安卓 0.3.5（测试版）：转发功能开关与多彩界面；待机唤醒锁用完即放；通话延迟降低，通话音频可走 v4 UDP 直连。
- 安卓 0.3.4（测试版）：待机省电改造——去掉常驻唤醒锁，心跳改用 root 唤醒闹钟。
- 安卓 0.3.3（测试版）：修复锁屏、退后台后离线；显示运营商与信号。
- 安卓 0.3.2（测试版）：首次公开发布。修复通话时对方听到的声音断断续续，修复转发短信超时。
- 0.9.15：安装包内置通话所需的两个语音驱动，新装和升级时自动放进 `voice/` 并加载，不用再另外准备；网页刷写的“通话声音”会直接检查加载状态。
- 0.9.14：通话缓冲按线路好坏自动调节，线路好时延迟更低，变差时自动加深；丢失的声音顺着前面的音接上，不再是一段空白；网络中断恢复后不再多出一截延迟。通话中网卡地址变化时，会把新地址告诉 iPhone，音频可以当场换路（需 iPhone App 1.10.0 起）。USB 直连的监听异常结束后会自动恢复。
- 0.9.13：来电号码在网卡上分别为每部已配对的 iPhone 加密，随来电推送送达，中转服务器看不到号码；iPhone App 1.9.0 起，系统来电界面一出现就能显示号码，旧版 App 照常使用。运行日志增加通话上行的诊断信息，便于排查对方听不清的问题。包含 0.9.11、0.9.12 的改动。
- 0.9.10：修复通话时对方听到你的声音断断续续。iPhone 每 100 毫秒交一批声音，网卡旧版本在两批之间的空档里补静音，约八分之一的声音被顶掉；现在网卡按自己的节拍均匀送出。

## 许可

安装包可免费使用，见 [LICENSE](LICENSE)。包里用到的 curl、mbedTLS、musl 和 Zig 运行时，各自的许可证在安装包的 `licenses/` 目录。安装包还带着通话用的两个内核驱动 `qdc507_aprv3.ko`、`qdc507_voice.ko`（取自 dadianhua module-web 0.3.43，自带 GPL v2 标记）：来源和校验值见 `licenses/voice-drivers.txt`，GPL v2 全文见 `licenses/GPL-2.0.txt`；它们的对应源码目前没有找到，不属于本项目代码。
