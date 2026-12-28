# Ga Dance PC Recomp

**Ga Dance PC 是一款《舞力全开》静态重编译（Recomp）工具。它把支持的 Switch 版游戏编译成 Windows x64 原生程序，让你在电脑上用右 Joy-Con 跳舞。**

**Ga Dance PC is a static recompilation (Recomp) tool for Just Dance. It turns supported Nintendo Switch titles into native Windows x64 programs so you can dance on PC with a right Joy-Con.**

**v1.2.1 · Windows x64 · www70**  
[下载 / Download](https://github.com/www70-ctrl/Ga-Dance-PC-Recomp/releases/latest) · [English](#english)

大家好，我是 www70。我自己已经在电脑上跳了好一阵子，想把这套工具也分享给大家。谢谢社区里一直愿意分享经验和反馈问题的朋友！

工具在本机将 ARM64 游戏代码静态重编译为 x64 代码，使用 OpenGL 渲染画面。部分系统服务仍由运行时模拟。工具不附带游戏或密钥。更新时选回原输出目录即可检查变动，也可以回退到上一版。

### 怎么用

1. 在 Releases 下载 `Ga-Dance-PC-v1.2.1-win-x64.zip`，解压后打开 `Ga Dance PC.exe`。右上角可以切换中英文。
2. 选择你有权使用的 NSP、自备的本机密钥文件和输出目录，点「检查文件」。如果选择的是单独的更新包，还需要配套的完整基础包。
3. 确认磁盘空间后开始转换。第一次编译需要 MinGW-w64 GCC，可以选择本机编译器，或确认后由工具下载。完成后点「启动游戏」。

![Ga Dance PC 中文界面](images/zh.png)

目前仅适配标题 ID `0100EE2188AA8000` 系列。需要 Windows x64、.NET Framework 4.8 和 OpenGL 4.3 或更高版本。更新前请先备份存档。v1.2.1 修复了部分电脑上按 HOME 后菜单无法打开的问题。该修复适用于使用新版工具新生成的游戏，已有安装请先备份存档。

想改工具的朋友可以点「导出源码」，也可以下载同版本源码包。欢迎提建议、提交修改。反馈问题时请附上系统版本、手柄型号和复现步骤，记得隐藏私人路径。

## English

Hi, I’m www70. I’ve been playing on my PC for a while and wanted to share the tool I use. Thanks to everyone in the community who shared what they learned and helped track down issues!

The tool statically recompiles ARM64 game code to x64 on your PC and renders graphics with OpenGL. The runtime emulates some system services. No games or keys are included. Select the same output folder to check for updates or roll back to the previous version.

### Getting started

1. Download `Ga-Dance-PC-v1.2.1-win-x64.zip` from Releases, extract it and run `Ga Dance PC.exe`. The language switch is in the top right.
2. Select an NSP you’re authorized to use, your own local key file and an output folder. Click **Check files**. A standalone update also needs the matching full base package.
3. Review the disk space and select **Convert**. The first build requires MinGW-w64 GCC. You can select a local compiler or approve a download. When the build finishes, select **Launch**.

![Ga Dance PC English interface](images/en.png)

Only the `0100EE2188AA8000` title family is supported. Requires Windows x64, .NET Framework 4.8 and OpenGL 4.3 or later. Back up saves before updating. Version 1.2.1 addresses a HOME menu window creation failure on some PCs. The fix is included in fresh builds. Updating game data alone may leave an older runtime in place.

To make changes, click **Export source** or download the matching source archive. Contributions are welcome. For bug reports, include your Windows version, controller model and steps to reproduce. Remove private paths from logs first.

## 许可与致谢 / License and credits

**SwitchRecomp by MZ Labs**

非官方社区工具，与 Nintendo 或 Ubisoft 无隶属关系。不附带游戏、密钥、固件或存档，请勿上传这些内容或转换后的游戏文件。工具未签名，请保持系统安全功能开启。

Unofficial community project, unaffiliated with Nintendo or Ubisoft. No games, keys, firmware or saves are included. Please don’t upload these files or converted game builds. The tool is unsigned. Keep system security enabled.

[GNU AGPL v3](LICENSE.txt) · [附加条款 / Additional terms](NOTICE.txt) · [修改记录 / Changes](CHANGES.txt)

分享修改版请标明改动和日期，保留原启动画面、署名和许可，并提供对应源码。第三方组件沿用各自许可。

When redistributing modified versions, document your changes and dates, retain the original startup screens, credits and notices, and provide corresponding source. Third-party components retain their own licenses. Provided without warranty.
