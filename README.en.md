<p align="center"><img src="images/icon.png" width="104" height="104" alt="Ga Dance PC"></p>

<h1 align="center">Ga Dance PC Recomp</h1>

[简体中文](https://github.com/www70-ctrl/Ga-Dance-PC-Recomp#readme) | **English**

**Ga Dance PC is a static recompilation (Recomp) tool for Just Dance. It turns supported Nintendo Switch titles into native Windows x64 programs so you can dance on PC with a right Joy-Con.**

**v1.2.1 · Windows x64 · www70** · [Download Icon Edition](https://github.com/www70-ctrl/Ga-Dance-PC-Recomp/releases/download/v1.2.1/Ga-Dance-PC-v1.2.1-Icon-win-x64.zip)

Hi, I’m www70. I’ve been playing on my PC for a while and wanted to share the tool I use. Thanks to everyone in the community who shared what they learned and helped track down issues!

The tool statically recompiles ARM64 game code to x64 on your PC and renders graphics with OpenGL. The runtime emulates some system services. No games or keys are included. Select the same output folder to check for updates or roll back to the previous version.

### Getting started

1. Download `Ga-Dance-PC-v1.2.1-Icon-win-x64.zip` from Releases, extract it and run `Ga Dance PC.exe`. The language switch is in the top right.
2. Select an NSP you’re authorized to use, your own local key file and an output folder. Click **Check files**. A standalone update also needs the matching full base package.
3. Review the disk space and select **Convert**. The first build requires MinGW-w64 GCC. You can select a local compiler or approve a download. When the build finishes, select **Launch**.

![Ga Dance PC English interface](images/en.png)

Only the `0100EE2188AA8000` title family is supported. Requires Windows x64, .NET Framework 4.8 and OpenGL 4.3 or later. Back up saves before updating. Version 1.2.1 addresses a HOME menu window creation failure on some PCs. The fix is included in fresh builds. Updating game data alone may leave an older runtime in place.

To make changes, click **Export source** or download the matching source archive. Contributions are welcome. For bug reports, include your Windows version, controller model and steps to reproduce. Remove private paths from logs first.

## License and credits

**SwitchRecomp by MZ Labs**

Unofficial community project, unaffiliated with Nintendo or Ubisoft. No games, keys, firmware or saves are included. Please don’t upload these files or converted game builds. The tool is unsigned. Keep system security enabled.

[GNU AGPL v3](LICENSE.txt) · [Additional terms](NOTICE.txt) · [Changes](CHANGES.txt)

When redistributing modified versions, document your changes and dates, retain the original startup screens, credits and notices, and provide corresponding source. Third-party components retain their own licenses. Provided without warranty.

---

## ☕ Buy Me a Coffee

If Ga Dance PC got you dancing to a few more songs at home, you are welcome to buy me a coffee. The tool is free, and tips are entirely optional. Thanks for dancing!

**[☕ Support me on Ko-fi](https://ko-fi.com/www70)**

<details>
<summary><strong>Show QR codes · Alipay / WeChat Pay</strong></summary>

<p align="center">
  <img src="images/Alipay-card.png" alt="Alipay" width="42%" /> &nbsp;
  <img src="images/WeChat-Pay-card.png" alt="WeChat Pay" width="42%" />
</p>

</details>
