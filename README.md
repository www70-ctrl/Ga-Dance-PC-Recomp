<p align="center"><img src="images/icon.png" width="104" height="104" alt="Ga Dance PC"></p>

<h1 align="center">Ga Dance PC Recomp</h1>

**简体中文** | [English](README.en.md)

**Ga Dance PC 是一款《舞力全开》静态重编译（Recomp）工具。它把支持的 Switch 版游戏编译成 Windows x64 原生程序，让你在电脑上用左或右 Joy-Con 单人跳舞，也可以两人各用一只。**

**v1.3.1 · Windows x64 · www70** · [下载 Windows 版](https://github.com/www70-ctrl/Ga-Dance-PC-Recomp/releases/download/v1.3.1/Ga-Dance-PC-v1.3.1-win-x64.zip) · [完整源码](https://github.com/www70-ctrl/Ga-Dance-PC-Recomp/releases/download/v1.3.1/Ga-Dance-PC-v1.3.1-source.zip) · [SHA-256](https://github.com/www70-ctrl/Ga-Dance-PC-Recomp/releases/download/v1.3.1/Ga-Dance-PC-v1.3.1-SHA256SUMS.txt)

大家好，我是 www70。我自己已经在电脑上跳了好一阵子，想把这套工具也分享给大家。谢谢社区里一直愿意分享经验和反馈问题的朋友！

工具在本机将 ARM64 游戏代码静态重编译为 x64 代码，使用 OpenGL 渲染画面。部分系统服务仍由运行时模拟。工具不附带游戏或密钥。更新时选回原输出目录即可检查变动，也可以回退到上一版。

### 怎么用

1. 在 Releases 下载 `Ga-Dance-PC-v1.3.1-win-x64.zip`，解压后打开 `Ga Dance PC.exe`。右上角可以切换中英文。点击右上角的「GitHub 主页」可以在默认浏览器中打开本项目。
2. 选择你有权使用的 NSP、自备的本机密钥文件和输出目录，点「检查文件」。如果选择的是单独的更新包，还需要配套的完整基础包。
3. 确认磁盘空间后开始转换。第一次编译需要 MinGW-w64 GCC，可以选择本机编译器，或确认后由工具下载。完成后点「启动游戏」。

![Ga Dance PC 中文界面](images/zh.png)

目前仅适配标题 ID `0100EE2188AA8000` 系列。需要 Windows x64、.NET Framework 4.8 和 OpenGL 4.3 或更高版本。更新前请先备份存档。

从 v1.3.0 升级时，只需关闭转换器并替换 `Ga Dance PC.exe`。游戏运行时没有变化，无需重新转换游戏。

### 双人怎么用

单人用左、右 Joy-Con 都可以。双人各拿一只，按键、体感和震动分别处理。两只手柄都连好再启动时，右手柄默认是 1P。

想让左手柄做 1P，按右手柄的 HOME 或左手柄的截屏键打开设置，选择「交换 1P 和 2P」。左手柄用摇杆选择，方向右确认，方向下返回。菜单不会暂停歌曲。

### 从 v1.2.1 升级

**只更新歌曲数据不会更新运行时。** 已有安装可以这样升级。

1. 退出游戏。在 `Ga Dance PC` 文件夹中备份 `out/JustDance_data/save` 和 `out/JustDance.exe`。
2. 用新版转换器「导出源码」，或下载上方的完整源码包，解压到单独的文件夹。
3. 复制 `engine/bin/runtime_win64_win32.exe`，把副本改名为 `JustDance.exe`，只替换 `Ga Dance PC/out/JustDance.exe`。保留外层启动器和存档。

### 视频和闪退

本版调整了切歌时的视频缓冲区释放逻辑，并分开处理同时播放的 VP9 视频流，以减少黑屏。**双人模式下，开始部分曲目时可能闪退。目前还无法确认该问题已修复。** 现在会保留前三次运行的日志。重启后可以在 `out/JustDance.log.prev1` 查看上一局记录。反馈时请注明工具版本、人数和出错环节，只分享已去除个人信息的相关片段。

想改工具的朋友可以点「导出源码」，也可以下载同版本源码包。欢迎提建议、提交修改。反馈问题时请附上系统版本、手柄型号和复现步骤，记得隐藏私人路径。

## 许可与致谢

**SwitchRecomp by MZ Labs**

非官方社区工具，与 Nintendo 或 Ubisoft 无隶属关系。不附带游戏、密钥、固件或存档，请勿上传这些内容或转换后的游戏文件。工具未签名，请保持系统安全功能开启。

[GNU AGPL v3](LICENSE.txt) · [附加条款](NOTICE.txt) · [修改记录](CHANGES.txt)

分享修改版请标明改动和日期，保留原启动画面、署名和许可，并提供对应源码。第三方组件沿用各自许可。

---

## ☕ 请我喝杯咖啡

如果 Ga Dance PC 让你在家多跳了几首歌，欢迎请我喝杯咖啡。工具免费，支持随心。谢谢你来跳舞！

**[☕ 通过 Ko-fi 支持我](https://ko-fi.com/www70)**

<details>
<summary><strong>展开收款码 · Alipay / WeChat Pay</strong></summary>

<p align="center">
  <img src="images/Alipay-card.png" alt="Alipay" width="42%" /> &nbsp;
  <img src="images/WeChat-Pay-card.png" alt="WeChat Pay" width="42%" />
</p>

</details>
