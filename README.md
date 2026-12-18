# Director Notes

**Leave video notes for Codex without typing timecodes.**

Pause on a frame, circle the backpack and write “Make the backpack red.” Or select a pause on the timeline and write “Cut this.” Click **Send to Codex** to send your notes with the exact times and marked areas.

[**Install with Codex**](#install-with-codex) · [Watch the 39-second demo](#watch-the-demo) · [Try a sample](#try-your-first-note) · [简体中文](#简体中文)

### Watch the demo

https://github.com/user-attachments/assets/c10111a4-5e52-4776-949e-e4eea5b0b1d6

*The review panel is real. The chat is staged, and the two AI-assisted shots were made separately. Director Notes sends feedback and compares cuts. Editing or generating the next version takes a separate step.*

### Install with Codex

**Free public beta 0.20.5** · Apple silicon Mac · Local Codex plugin support · Node.js 22+

[Download the Mac ZIP (1.47 MB)](https://github.com/JasonWangsolotech/Director-Notes/releases/download/v0.20.5-beta.1/Director-Notes-Mac-0.20.5.zip) · [Manual setup](#install-or-update) · [Privacy and uninstall](#privacy-and-uninstall)

**Requires Node.js 22 or later.** Codex checks your Mac first. If you need Node.js, it will show you where to get it. You decide whether to install it.

Copy the prompt below, paste it into a **local Codex chat in ChatGPT for Mac** and press Return. Before updating, save your work and close any review panels.

```text
Install or update Director Notes 0.20.5 for my Mac account.
Check for an existing Node.js 22+ first. Do not download or install Node.js.
If unavailable, stop and show the official Node.js LTS download link.
Otherwise download this ZIP and verify its SHA-256 before extracting it.
https://github.com/JasonWangsolotech/Director-Notes/releases/download/v0.20.5-beta.1/Director-Notes-Mac-0.20.5.zip
SHA-256 aa559d2e4bda14d772db20ea28e2c0fb41f1596ead96996202dae6476e814413
Extract it into a new folder. Review the installer and verify SHA256SUMS in .install.
Run /bin/sh ./.install/Install.command from the extracted Director-Notes-Mac folder.
Stop on any failed check or security warning. Keep my notes and other plugins intact.
Confirm the installed version and tell me where you saved the sample clip.
```

**After Codex confirms installation**, save your work, press **⌘Q** to quit ChatGPT, then reopen it. In a new local Codex chat, say **“Open Director Notes so I can choose a video.”** Look for **Add note** beside the player.

This beta requires local plugin support and hasn’t been signed for distribution or notarized by Apple. Stop if macOS shows a security warning.

## Review a cut

<img src="./review.png" alt="A pin on the sailboat at 00:03.125, a selected range ending at 00:05.250 and three notes beside the video." width="960">

Click a note to jump back to its frame. Drag across the timeline with Shift held down to select a range. Compare cuts, mark finished notes as resolved and send the remaining changes together.

## Install or update

Use the **Mac ZIP** above if you prefer to download the installer yourself. GitHub’s **Code → Download ZIP** contains only this guide and the screenshot. The installer requires a separate copy of Node.js. If prompted, install the macOS LTS package from the official Node.js website, then retry. Some formats require FFmpeg.

<details>
<summary>Verify the installer</summary>

In Terminal, type `shasum -a 256`, add a space, drag the downloaded ZIP into Terminal and press Return. Stop if the result differs from this SHA-256.

`aa559d2e4bda14d772db20ea28e2c0fb41f1596ead96996202dae6476e814413`

</details>

1. Unzip the download and double-click **Start Here.html** in **Director-Notes-Mac**. Leave the page open. If you’re updating, save your work, close review panels and keep the old installation.
2. In ChatGPT for Mac, open the entire folder in a local Codex chat. On the setup page, click **Copy install request**. Paste it into the chat and press Return. If copying is blocked, expand **Read the request** and copy the text manually.
3. When Codex confirms success, save your work and **press Command–Q to quit ChatGPT completely**. Reopen it and start a new local Codex chat in the same folder. Return to the page, click **Copy sample request** and send it in the new chat. Look for **Add note**.

## Is your video opening in the default player?

Clicking an MP4 in ChatGPT can open the built-in preview first. Your installation may be working fine.

1. Click the **▾** beside **Open** at the top right of the preview.
2. Under **Open in ChatGPT**, choose **Director Notes · Review MP4**. For MOV, choose **Director Notes · Review video**. Skip the **Open in another app** section.
3. If prompted, choose **Allow once** to try it. Choose **Always allow** only if you want ChatGPT to remember this viewer for that file type. You may need to choose again for other formats. To switch back, select **Built-in** in the same menu.

**No Director Notes option?** Save your work, quit ChatGPT with **Command–Q**, then reopen it. In a new local Codex chat, ask “Check that Director Notes is installed and enabled, then open it so I can choose a video.” You can also ask “Open my-cut.mp4 in Director Notes for review only.” Replace the name with your local file. You can leave Finder’s default player unchanged.

## Try your first note

Click **Open file** or drag in a clip. To try the included eight-second sample, ask Codex to open **Review-Test.mp4** from the folder it reported after installation. Pause at **00:03**. Click the orange square, type “Make this smaller. Just confirm you received the note for now.” Save the note, preview it and press **Send to Codex** once. Check the time in your chat, then reopen the sample to see your saved note.

## Updates and rollback

Use the same installer for first use and upgrades. Keep the old plugin enabled and its catalog accessible. The installer backs up the previous plugin before switching versions. To update during the beta, copy the prompt from [Install with Codex](#install-with-codex) again or download the new Mac ZIP. There are no automatic updates.

To roll back an upgrade, close the panel and ask Codex to run `/bin/sh ./.install/Install.command rollback` in the newer package’s folder. Quit and reopen ChatGPT. Rollback restores the previous plugin and keeps your current notes.

## Privacy and uninstall

The plugin stores notes, drafts, transcripts and other review data in `~/.director-notes/`. People sharing a macOS account may see each other’s notes for the same clip. Sending feedback can share the filename, checksum, time range, comments, selected text and reference images with your Codex chat.

To uninstall, close the panel and ask Codex to remove only `director-notes@director-notes-local` and its dedicated marketplace. Keep your notes and original media. Restart ChatGPT. Third-party notices are in the plugin folder.

[Report a problem](https://github.com/JasonWangsolotech/Director-Notes/issues) with your Mac chip, macOS version, plugin version and the step that failed. Issues are public. Leave out footage, names, paths, logs and private notes.

By [Jason Wang](https://github.com/JasonWangsolotech) · CardToCut

## 简体中文

**在画面上给 Codex 留批注，省去手打时间码的步骤。**

暂停视频，圈出背包，写下「把背包改成红色」。也可以在时间轴上选中一段停顿，写上「剪掉这段」。点「发送到 Codex」，批注会带着准确的时间和画面标记进入当前对话。

[观看 39 秒英文演示](#watch-the-demo) · [查看审片界面](#review-a-cut)

演示使用真实审片面板。对话经过编排，前后两版镜头分别借助 AI 制作。插件负责发送批注和对比版本，剪辑或生成新版视频需要另行操作。

### 用 Codex 安装

**免费公测版 0.20.5** · Apple 芯片 Mac · 支持插件的本地 Codex 工作区 · Node.js 22+

[下载 Mac 安装包（1.47 MB）](https://github.com/JasonWangsolotech/Director-Notes/releases/download/v0.20.5-beta.1/Director-Notes-Mac-0.20.5.zip) · [手动安装步骤](#安装或升级)

**需要 Node.js 22 或更高版本。** Codex 会先检查，已有可用版本就不用再装。缺少时只提示官方下载地址，由你决定是否安装。

复制下方指令，粘贴到 **Mac 版 ChatGPT 的本地 Codex 对话**里，按回车发送。升级前请保存工作并关闭审片面板。

```text
请为我的 Mac 账户安装或升级 Director Notes 0.20.5。
先检查本机是否已有 Node.js 22 或更高版本，不要下载或安装 Node.js。
如果不满足条件，请停止并提示 Node.js 官网的 LTS 下载地址。
满足条件后下载以下 ZIP，解压前先核对 SHA-256。
https://github.com/JasonWangsolotech/Director-Notes/releases/download/v0.20.5-beta.1/Director-Notes-Mac-0.20.5.zip
SHA-256 aa559d2e4bda14d772db20ea28e2c0fb41f1596ead96996202dae6476e814413
解压到新文件夹。检查安装程序，在 .install 目录内核对 SHA256SUMS。
从解压后的 Director-Notes-Mac 文件夹运行 /bin/sh ./.install/Install.command
校验失败或遇到安全警告就停止。保留我的批注和其他插件。
完成后请确认已安装的版本，并告诉我样片保存在哪里。
```

**等 Codex 确认安装成功**，保存工作，按 **⌘Q** 完全退出 ChatGPT。重开后，在新的本地 Codex 对话里说**「打开 Director Notes，我要自己选片」**。看到播放器旁的「添加批注」就可以开始。

需要支持本地插件的 Codex。此测试版尚未完成 Apple 分发签名和公证，遇到 macOS 安全警告请停止。

点击批注可以回看原画面。按住 Shift 拖动时间轴选择范围，比较两个版本，把已完成的意见标为已解决。

### 安装或升级

如果 Codex 无法下载，请使用上方的 Mac 安装包链接。GitHub 的 **Code → Download ZIP** 只包含介绍和截图。安装包不含 Node.js。如有需要，可从 Node.js 官网自行安装 macOS 版 LTS 后重试。部分格式需要 FFmpeg。

1. 核对英文部分的 SHA-256，校验失败请停止。解压并双击 **Director-Notes-Mac** 里的 **Start Here.html**，先保留这个页面。升级前请保存工作，关闭审片面板，保留旧版和原目录。
2. 在 Mac 版 ChatGPT 的本地 Codex 对话中打开整个文件夹。回到引导页点「复制安装请求」，粘贴到对话里并发送。如果浏览器限制复制，展开「查看请求内容」手动复制。
3. 等 Codex 确认安装成功，保存工作，**按 ⌘Q 完全退出 ChatGPT**。重开后在同一文件夹新建本地 Codex 对话，回到引导页点「复制样片请求」，在新对话里粘贴并发送。看到「添加批注」即可试用。

### 视频在默认播放器里打开了？

在 ChatGPT 里点击 MP4，第一次可能先打开内置预览。这时可以手动切换。

1. 点视频预览右上角「打开」旁的 **▾**。
2. 在「使用 ChatGPT 打开」这一组里选 **Director Notes · Review MP4**。MOV 选 **Director Notes · Review video**。跳过下方的外部应用列表。
3. 如有提示，选「允许一次」（**Allow once**）试用一次。希望以后沿用同类文件的选择，再选「始终允许」（**Always allow**）。不同格式可能要分别选择。需要切回时，在同一菜单选「内置」（**Built-in**）。

**菜单里找不到？** 保存工作，按 **⌘Q** 完全退出 ChatGPT，重开后新建本地 Codex 对话，发送「请检查 Director Notes 是否已安装并启用，然后打开它让我选片」。也可以说「用 Director Notes 打开 my-cut.mp4，只审片」，把文件名换成你的本地视频。无需更改访达的默认播放器。

### 试试第一条批注

点「选择素材」或拖入视频。想先试用随附的 8 秒样片，可以让 Codex 从安装后提示的目录打开 **Review-Test.mp4**。暂停在 **第 3 秒**，点击橙色方块，写下「把这里缩小一点。本次只确认收到批注」。保存并预览后，点一次「发送到 Codex」。核对对话里的时间，再打开样片检查批注。

### 更新与回退

首次安装和升级共用一个包。保留旧版启用状态和原目录，安装器会在切换前备份旧插件。测试期间可重新复制[用 Codex 安装](#用-codex-安装)中的新版指令，或手动下载新包。插件不会自动更新。

升级后如需回退，关闭面板，在刚安装的新版文件夹里让 Codex 运行 `/bin/sh ./.install/Install.command rollback`，然后完全退出并重开 ChatGPT。回退会恢复旧版插件，保留当前批注。

### 隐私与卸载

批注、草稿、文字稿等审片记录保存在 `~/.director-notes/`。共用同一 macOS 账户的人可能看到相同素材的批注。提交意见时，文件名、校验码、所选时间、批注、选中文字和参考图可能发到 Codex 对话。

卸载时关闭面板，让 Codex 仅移除 `director-notes@director-notes-local` 和它的专属插件市场，保留笔记与原片，然后重启 ChatGPT。第三方许可随插件提供。

[反馈问题](https://github.com/JasonWangsolotech/Director-Notes/issues)时请注明芯片、系统版本、插件版本和出错步骤。反馈公开可见，请勿上传原片、姓名、路径、日志或私人批注。
