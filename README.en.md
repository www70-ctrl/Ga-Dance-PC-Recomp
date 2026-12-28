<p align="center"><img src="images/icon.png" width="104" height="104" alt="Ga Dance PC"></p>

<h1 align="center">Ga Dance PC Recomp</h1>

[简体中文](https://github.com/www70-ctrl/Ga-Dance-PC-Recomp#readme) | **English**

**Ga Dance PC is a static recompilation (Recomp) tool for Just Dance. It turns supported Nintendo Switch titles into native Windows x64 programs so you can dance on PC with either Joy-Con or play locally with a friend using one each.**

**v1.3.1 · Windows x64 · www70** · [Download for Windows](https://github.com/www70-ctrl/Ga-Dance-PC-Recomp/releases/download/v1.3.1/Ga-Dance-PC-v1.3.1-win-x64.zip) · [Full source package](https://github.com/www70-ctrl/Ga-Dance-PC-Recomp/releases/download/v1.3.1/Ga-Dance-PC-v1.3.1-source.zip) · [SHA-256](https://github.com/www70-ctrl/Ga-Dance-PC-Recomp/releases/download/v1.3.1/Ga-Dance-PC-v1.3.1-SHA256SUMS.txt)

Hi, I’m www70. I’ve been playing on my PC for a while and wanted to share the tool I use. Thanks to everyone in the community who shared what they learned and helped track down issues!

The tool statically recompiles ARM64 game code to x64 on your PC and renders graphics with OpenGL. The runtime emulates some system services. No games or keys are included. Select the same output folder to check for updates or roll back to the previous version.

### Getting started

1. Download `Ga-Dance-PC-v1.3.1-win-x64.zip` from Releases, extract it and run `Ga Dance PC.exe`. The language switch is in the top right. Click **GitHub repo** in the top right to open the project in your default browser.
2. Select an NSP you’re authorized to use, your own local key file and an output folder. Click **Check files**. A standalone update also needs the matching full base package.
3. Review the disk space and select **Convert**. The first build requires MinGW-w64 GCC. You can select a local compiler or approve a download. When the build finishes, select **Launch**.

![Ga Dance PC English interface](images/en.png)

Only the `0100EE2188AA8000` title family is supported. Requires Windows x64, .NET Framework 4.8 and OpenGL 4.3 or later. Back up saves before updating.

**Upgrading from v1.3.0** only requires closing the converter and replacing `Ga Dance PC.exe`. The runtime is unchanged. You can keep your existing game installation.

### Playing with Joy-Con

Play solo with either Joy-Con or use one per player for local two-player play. Each controller has independent buttons, motion input and rumble. If both are connected at launch, the right Joy-Con starts as Player 1.

To make the left Joy-Con Player 1, press HOME on the right or Capture on the left and select “交换 1P 和 2P” (swap players). On the left Joy-Con, navigate with the stick, press Right to confirm and Down to go back. The menu does not pause the song.

### Upgrading from v1.2.1

**Updating song data alone leaves the old runtime in place.** For an existing installation, follow these steps.

1. Close the game. In your `Ga Dance PC` folder, back up `out/JustDance_data/save` and `out/JustDance.exe`.
2. Click **Export source** in the new converter or download the full source package above. Extract it into a separate folder.
3. Copy `engine/bin/runtime_win64_win32.exe`, rename the copy to `JustDance.exe` and replace only `Ga Dance PC/out/JustDance.exe`. Keep the outer launcher and saves intact.

### Video and crash reports

This version keeps shared video buffers alive during song changes and separates overlapping VP9 streams to reduce black screens. **Some songs may crash at the start in two-player mode. A fix has yet to be confirmed.** The runtime keeps logs for the last three sessions. After restarting, check `out/JustDance.log.prev1` for the previous session. Include the tool version, player count and steps to reproduce. Share only relevant excerpts with personal information removed.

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
