# Director Notes · 审片

**CardToCut** · 作者 [Jason Wang](https://github.com/JasonWangsolotech) · Mac 版 Codex 插件 · 0.17.0 邀请内测

在画面上点一下帆船，选中 00:03.125 到 00:05.250，写下「放大帆船，保留声音」。这条意见会带上时间和位置。点击批注可以回到原画面，确认后再把意见交给 Codex。

<img src="./review.png" alt="演示片《晨航》中，帆船上的标记 2 对应下方第二条区间批注。" width="620">

**本仓库只提供介绍和演示截图。** 目前没有公开安装包。GitHub 的 Download ZIP 只能下载这两个文件。

## 试用与反馈

- 逐帧看片，在画面上打点、涂抹或圈定时间段。也可以选中字幕中的几个字，写下修改意见。
- 0.17.0 新增「继续审片」。在原对话找回最近打开的视频，必要时重选原片。0.16.0 已支持文字稿选区批注。
- 本轮面向使用 Apple 芯片 Mac、支持本地插件的 ChatGPT 桌面版和 Node.js 22 或更高版本的用户。换机安装仍在验证中。若 macOS 拦截，请停止操作并保留安全设置。

想试用？可以在 [Issues](https://github.com/JasonWangsolotech/Director-Notes/issues) 发布标题为「申请内测」的留言，只写芯片型号和 macOS 版本。受邀后请先阅读试用许可，只使用随包样片。**留言公开可见**，请勿上传原片、日志、账号、邮箱、批注、客户信息或工程路径。涉及敏感信息或安全问题，请通过邀请时的私下联系渠道反馈。

## 更新与回退

目前由受邀者手动更新。此页面的更新不会自动安装或更改电脑上的插件。

1. 等待「已保存至本机」，关闭审片面板。若显示「仅本次保留」，先复制未保存的意见。保留上一版安装包，将要保留的笔记和参考图备份到自己的私密目录。
2. 从原邀请渠道取得新包和校验值。用 Mac 终端输入 `shasum -a 256 `，在末尾留一个空格，把 ZIP 拖进窗口并按回车。逐字比对结果。来源不明或校验值不符时停止安装。
3. 将新版解压到独立目录，按该版本随附指引更新。重启桌面应用，先用样片确认版本、播放和批注恢复。不要把新旧目录混在一起。
4. 出现错片、笔记缺失或重复提交时，停止写入，保留现场数据。按上一版指引重新安装原版本，不要直接覆盖笔记。0.16.0 没有最近审片入口，需重新打开原片。

## 隐私与删除

本机版在 `~/.director-notes/` 保存批注、草稿、参考图、版本关系、最近记录和项目关联。同一原片的批注可跨对话恢复。添加批注不会改动原片。主动提交时，片名、校验码、时间、批注和选定的文字或参考图可能进入当前 Codex 对话。提交前先预览。请求自动转写也可能向对话发送片名和任务信息。

| 想做什么 | 操作 |
| --- | --- |
| 从最近列表移除 | 点击片名旁的 ×，保留原片和笔记。 |
| 删除一条批注 | 在批注列表删除，等待本机保存。已发到对话的内容仍需单独处理。 |
| 解除项目关联 | 卸载前对 Codex 说「解除 Director Notes 对这个项目的关联」，核对项目后再确认。 |
| 只卸载插件 | 关闭面板，对 Codex 说「只卸载 director-notes@director-notes-local，保留原片和笔记。仅在确认本次添加的 director-notes-local 没有其他插件时移除这个来源。」重启后确认插件不再启用。 |
| 同时清理本机记录 | 按下方步骤检查后手动移到废纸篓。 |

<details>
<summary>如何清理本机记录，保留原片和模型</summary>

1. 确认所有对话都不再需要这些记录，退出桌面应用。在访达按 ⇧⌘G，输入 `~/.director-notes/`。找不到时不要删除其他目录。
2. 只将要清理的项目移到废纸篓。笔记、草稿和文字稿在 `notes`，参考图在 `references`，其他记录为 `recent`、`sessions`、`projects` 和 `versions.json`。清理全部这些项目会影响这台 Mac 当前用户的所有审片项目。保留 `models` 和不认识的文件。不要删除原片或整个项目文件夹。
3. 确认前先保留废纸篓内容。误操作时可在重新打开插件前放回原处，遇到同名文件请勿覆盖。需要永久删除时仅处理已核对的项目，并检查自行保留的备份、安装包和解压目录。

上述步骤不清理聊天记录、导出文件、项目中的提帧副本、独立体验页浏览器存储或其他备份。请分别检查，不要批量删除共享目录。

</details>

## English

**Director Notes** by [Jason Wang](https://github.com/JasonWangsolotech) · CardToCut

Review video in Codex on Mac. Mark a frame, select a time range or highlight a phrase in the transcript. Preview your notes before sending them to the conversation. Version 0.17.0 adds the option to resume a review in the same thread.

This repository contains a product overview and a demo screenshot only. To request an invitation, open a public [issue](https://github.com/JasonWangsolotech/Director-Notes/issues) titled “Beta request” with just your Mac chip and macOS version. Keep personal details and footage private.

Updates are manual. Save your notes, back up local data privately, keep the previous package and check the new package’s SHA-256 against the value provided with your invitation. Follow the package instructions and test with the sample. If notes are missing, stop editing and reinstall the previous version without overwriting the data.

Uninstalling the plugin leaves local notes intact. To remove local records across projects, quit the app and move only the intended items under `~/.director-notes/` to Trash. Review `notes`, `references`, `recent`, `sessions`, `projects` and `versions.json`. Keep models and originals. Messages, exports and backups must be managed separately.
