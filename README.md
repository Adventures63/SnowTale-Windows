# 桌面飘雪 SnowTale · Windows 版

让 Windows 桌面下雪：雪落在窗口顶上和任务栏上，越积越厚，还能滚雪球、堆雪人。

这是 macOS 开源程序 [SnowTale](https://github.com/zeyu-snowtale/SnowTale)（作者 Shi Yike，MIT 许可）的**非官方 Windows 移植版**，不是原作者发布的。玩法和画面照原作做，用 C# 和 Direct2D 重写。

An unofficial Windows port of [SnowTale](https://github.com/zeyu-snowtale/SnowTale) (macOS, MIT). Download the zip from [Releases](https://github.com/Adventures63/SnowTale-Windows/releases), unzip, and double-click the exe.

![圣诞老人撒礼物](screenshots/christmas.jpg)

## 功能概览

- **窗口积雪**：雪积在窗口顶上和任务栏上。快速拖动窗口，积雪会被甩下来。
- **雪球雪人**：鼠标横着划过积雪会滚出雪球，三个雪球叠起来自动变成雪人。
- **圣诞元素**：圣诞老人驾雪橇撒礼物、铲雪车、圣诞树、顶部彩灯，还有 7 位走来走去的圣诞伙伴。
- **圣诞八音盒**：内置 5 首圣诞曲，也能加自己的 mp3。
- **圣诞屏保**：壁炉屏保，可以设成电脑空闲一段时间后自动进入。
- **其他功能**：省电模式、开机自启、录屏时临时隐藏桌面图标。

![窗口积雪](screenshots/window-snow.jpg)

<img src="screenshots/panel.png" width="440" alt="控制面板">

## 下载安装

1. 到 [Releases](https://github.com/Adventures63/SnowTale-Windows/releases) 下载 `桌面飘雪SnowTale_Windows版_v1.0.zip`（约 86 MB）。
2. 解压，双击 `桌面飘雪SnowTale.exe`，桌面就开始下雪。不用安装，也不用另装 .NET。
3. exe 没有数字签名，Windows 可能提示"Windows 已保护你的电脑"，点"更多信息"，再点"仍要运行"。
4. 屏幕右下角托盘里的雪花图标：左键打开控制面板，右键暂停或退出。

压缩包里的 `使用说明.txt` 写了全部玩法和卸载方法。

## 运行要求

- Windows 10 或 Windows 11，64 位。
- Microsoft Edge WebView2 运行库（控制面板用）。Windows 11 自带，Windows 10 一般随 Edge 已装好。

## 性能数据

在一台 RTX 3060 笔记本上实测（2560×1600，165 Hz，缩放 150%）：

| 项目 | 实测值 |
|:---|:---|
| 帧率 | 165 帧/秒，跑满屏幕刷新率 |
| CPU | 整机约 3% |
| 内存 | 约 220 MB |
| 每帧画图 | 约 1.5 毫秒 |
| 省电模式 | 用集成显卡，约 55 帧/秒 |

桌面开着很多窗口、窗口上都有积雪时，帧率会低一些。全屏看视频或玩游戏时会自动停下来让路。

## 原作信息

- 原作：[SnowTale](https://github.com/zeyu-snowtale/SnowTale)，macOS 程序，作者 Shi Yike。
- 屏保背景图、程序图标和内置音乐文件来自原作仓库。

## 许可声明

- 程序按 MIT 许可发布，见 [LICENSE](LICENSE)，保留原作者的版权声明。
- 内置音乐由 Kevin MacLeod（incompetech.com）创作，按 CC BY 4.0 许可使用。用到的开源组件见 [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md)。
