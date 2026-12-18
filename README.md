# Director Notes

**AI can edit videos. So why are revisions still such a pain?**

Pause on a frame, circle the backpack and type “Make the backpack red.” Director Notes sends the spot, time range and comment to your Codex chat when you press **Send to Codex**.

### [↓ Download for Mac — Free](https://github.com/JasonWangsolotech/Director-Notes/releases/download/v0.20.4-beta.1/Director-Notes-Mac-0.20.4.zip)

Apple silicon · 40.4 MB · Public beta 0.20.4 · [Install or update](#install-or-update) · [简体中文](#简体中文)

**After downloading, unzip the file and double-click Start Here.html.** Keep the whole folder together. GitHub’s **Code → Download ZIP** contains only this page and its screenshot.

### Watch the demo

https://github.com/user-attachments/assets/989cbf0e-54d6-47a4-a3b9-15d372a92f7b

*In 39 seconds, see how to mark the backpack, request a glance back and compare both cuts. The demo uses the real review panel and a staged Codex conversation.*

> **Already installed?** In a local Codex chat, say **“Open Director Notes so I can choose a video.”** Click **Open file** or drag in a clip. Look for **Add note** beside the player.

<img src="./review.png" alt="A pin on the sailboat at 00:03.125, a selected range ending at 00:05.250 and three notes beside the video." width="960">

Click a note to jump back to its frame. Drag across the timeline with Shift held down to select a range. Compare cuts, mark finished notes as resolved and send the remaining changes together.

## Install or update

You need an Apple silicon Mac and a local Codex workspace that supports plugins. Node.js is bundled. Some formats require FFmpeg. This build has not completed Apple distribution signing or notarization. **If macOS blocks it, stop and keep your security settings on.**

<details>
<summary>Verify the installer</summary>

In Terminal, type `shasum -a 256`, add a space, drag the downloaded ZIP into Terminal and press Return. Stop if the result differs from this SHA-256.

`1640a29728694f05d7a483a59a007660b1eb6f0f36b88247b154895b20d60f18`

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

Pause the eight-second sample at **00:03**. Click the orange square, type “Make this smaller. Just confirm you received the note for now.” Save the note, preview it and press **Send to Codex** once. Check the time in your chat, then reopen the sample to see your saved note.

## Updates and rollback

Use the same installer for first use and upgrades. Keep the old plugin enabled and its catalog accessible. The installer backs up the previous plugin before switching versions. Use GitHub Releases for manual updates during the beta. The in-app update service is offline.

To roll back an upgrade, close the panel and ask Codex to run `/bin/sh ./.install/Install.command rollback` in the newer package’s folder. Quit and reopen ChatGPT. Rollback restores the previous plugin and keeps your current notes.

## Privacy and uninstall

The plugin stores notes, drafts, transcripts and other review data in `~/.director-notes/`. People sharing a macOS account may see each other’s notes for the same clip. Sending feedback can share the filename, checksum, time range, comments, selected text and reference images with your Codex chat.

To uninstall, close the panel and ask Codex to remove only `director-notes@director-notes-local` and its dedicated marketplace. Keep your notes and original media. Restart ChatGPT. Third-party notices are in the plugin folder.

[Report a problem](https://github.com/JasonWangsolotech/Director-Notes/issues) with your Mac chip, macOS version, plugin version and the step that failed. Issues are public. Leave out footage, names, paths, logs and private notes.

By [Jason Wang](https://github.com/JasonWangsolotech) · CardToCut

## 简体中文

**AI 都能剪视频了，为什么改片还这么麻烦？**

暂停画面，圈出背包，写下「把背包改成红色」。按下「发送到 Codex」，画面位置、时间范围和修改意见就一起发到当前对话。点击批注可回看原画面。按住 Shift 拖动时间轴选区间，比较两个版本，把已完成的意见标为已解决。

### [↓ 免费下载 Mac 版](https://github.com/JasonWangsolotech/Director-Notes/releases/download/v0.20.4-beta.1/Director-Notes-Mac-0.20.4.zip)

Apple 芯片 · 40.4 MB · 0.20.4 公开测试版 · [安装或升级](#安装或升级)

**下载后解压，双击 Start Here.html。** 请保留整个文件夹。GitHub 的 **Code → Download ZIP** 只包含介绍和截图。

[观看 39 秒英文演示](#watch-the-demo) · 演示使用真实审片面板，Codex 对话经过编排。

> **已安装？** 在本地 Codex 对话里说「打开 Director Notes，我要自己选片」。点「选择素材」或拖入视频，看到「添加批注」就可以开始。

### 安装或升级

需要支持本地插件的 Codex 工作区。安装包自带 Node.js，部分格式需要 FFmpeg。此版本尚未完成 Apple 分发签名和公证。**遇到系统安全警告请停止，保持系统保护开启。**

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

把 8 秒样片暂停在 **第 3 秒**，点击橙色方块，写下「把这里缩小一点。本次只确认收到批注」。保存并预览后，点一次「发送到 Codex」。核对对话里的时间，再打开样片检查批注。

### 更新与回退

首次安装和升级共用一个包。保留旧版启用状态和原目录，安装器会在切换前备份旧插件。测试期间从 GitHub Releases 手动升级，插件内在线更新尚未启用。

升级后如需回退，关闭面板，在刚安装的新版文件夹里让 Codex 运行 `/bin/sh ./.install/Install.command rollback`，然后完全退出并重开 ChatGPT。回退会恢复旧版插件，保留当前批注。

### 隐私与卸载

批注、草稿、文字稿等审片记录保存在 `~/.director-notes/`。共用同一 macOS 账户的人可能看到相同素材的批注。提交意见时，文件名、校验码、所选时间、批注、选中文字和参考图可能发到 Codex 对话。

卸载时关闭面板，让 Codex 仅移除 `director-notes@director-notes-local` 和它的专属插件市场，保留笔记与原片，然后重启 ChatGPT。第三方许可随插件提供。

[反馈问题](https://github.com/JasonWangsolotech/Director-Notes/issues)时请注明芯片、系统版本、插件版本和出错步骤。反馈公开可见，请勿上传原片、姓名、路径、日志或私人批注。
