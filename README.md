# MUYAN　沐衍

**Your AI is the computer. MUYAN brings the apps.**

把 MUYAN 入口卡发给你常用的 AI，就能在这段对话里打开应用。今晚想接一通明年的来电，去 Arcade。手里有一段字幕要调，用对轴。和 AI 一起做了个好用的工具，交给 Studio 印成卡，送给朋友。

<p align="center">
<a href="https://raw.githubusercontent.com/riseagain1/MUYAN/main/cards/muyan-pass-05-zh.png"><img alt="沐衍入口卡 05 · 万家灯火" width="420" src="cards/muyan-pass-05-zh.png"></a>
</p>

| 语言 · Language | MUYAN | CueShift | 离线包 · Offline |
| --- | --- | --- | --- |
| 简体中文 | [MUYAN 05](https://raw.githubusercontent.com/riseagain1/MUYAN/main/cards/muyan-pass-05-zh.png) | [对轴](https://raw.githubusercontent.com/riseagain1/MUYAN/main/cards/cueshift-zh.png) | [travel.json](zh/travel.json) |
| 繁體中文 | [MUYAN 05](https://raw.githubusercontent.com/riseagain1/MUYAN/main/cards/muyan-pass-05-hk.png) | [對軸](https://raw.githubusercontent.com/riseagain1/MUYAN/main/cards/cueshift-hk.png) | [travel.json](hk/travel.json) |
| English | [MUYAN 05](https://raw.githubusercontent.com/riseagain1/MUYAN/main/cards/muyan-pass-05-en.png) | [CueShift](https://raw.githubusercontent.com/riseagain1/MUYAN/main/cards/cueshift-en.png) | [travel.json](en/travel.json) |

入口卡 05《万家灯火》有简体中文、香港繁體中文和 English 三版。选哪张卡，菜单和应用就用哪种语言和你说话。字幕、信件等原文照旧保留。需要换语言，直接告诉 AI 就行。

保存原图，发到能读图、能访问公开文件的对话里。等首页出现，回复应用名。也可以随图发指令，直接打开应用。 [查看使用说明](docs/entry.md)

| 应用 | 发给 AI 的指令 | 试试这样用 |
| --- | --- | --- |
| [Arcade](https://github.com/riseagain1/MUYAN-ARCADE) | **/Arcade** | 选 **/001** 接听《异时来电》。明年的你发来一条消息，你会回什么？ |
| [Studio](cards/studio-0.6.0.png) | **/Studio** | 回到做项目的对话里，说「把我们做过的项目列出来，我想挑一个做成应用」。 |
| [对轴 · CueShift](cards/cueshift-zh.png) | **/对轴** | 发一段 SRT，说「第 3 到 8 句提前 200 毫秒」。核对改动后，回复「导出 SRT」。 |

**/沐衍** 返回首页，**/继续体验** 回到上次打开的应用。进度取决于当前对话保留的内容。**/应用** 看全部，**/社区** 看大家最近发行的作品。

## 让朋友用自己的材料试一次

你修好了采访的字幕，朋友也想试试。把[对轴启动卡](https://raw.githubusercontent.com/riseagain1/MUYAN/main/cards/cueshift-zh.png)发给他。他把卡发到自己的 AI 对话里，就能直接打开对轴，传自己的字幕。卡上只有启动信息，你的视频、台词和私聊都留在你这里。

这张卡需要联网。MUYAN 按卡片语言从 [CueShift 开源仓库](https://github.com/riseagain1/CueShift)读取对应版本。AI 停在首页时，回复 **/CueShift**。读不到链接时，可以把同语种的离线包和字幕一起发给 AI。长字幕也可以用[网页版对轴](https://muyanlabs.com/products/muyan/#cueshift)在本机处理。附件、计算和联网能力取决于所用的 AI。

## 做一张自己的卡

1. 用 **/Studio** 选项目，**/试玩** 走一遍，**/修改** 调整。用 **/审稿** 检查完整规则，尤其是示例里有没有私人材料。
2. 想公开就发 **/发行**，拿到一个应用文件。到[发行页](https://muyan-studio.entrpy.workers.dev/#publish)点「选择应用文件」，选中它就能预览。无需注册、发行码或重填资料。
3. 核对署名和全文，确认公开发行。页面回读原件，核验通过后自动下载 PNG。可以分享原图或领卡链接。

**公开版可被任何人阅读和保存。** 要日后更新或下架，请用自己的浏览器发行，在关页前保存加密管理文件，单独记住口令。下架无法收回别人已存的副本。

只想发给朋友？用 **/制卡** 取得原件，下载[离线制卡机](https://github.com/riseagain1/MUYAN/raw/refs/heads/main/studio/MUYAN-Issue.html)，在浏览器中打开，导入文件并保存 PNG。文件留在本机，持卡人能读到完整规则。只有支持网页操作的 AI 在你审阅并明确授权后，才可代办公开发行。

[Studio 独立卡](cards/studio-0.6.0.png) · [Studio 应用文件](releases/0.6.0/studio.yan.json) · [制作指南](docs/studio.md) · [发行与管理](docs/publishing.md)

## 更多应用

| 应用 | 试一次 | 文件 |
| --- | --- | --- |
| [明日夜车](cards/night-train.png) | 经过三站，遇见当初做了另一种选择的自己。 | [原件](releases/0.3.0/night-train.yan.json) |
| [两岸之间](cards/two-shores.png) | 试过两种生活，再安排一次明天能做的小实验。 | [原件](releases/0.3.0/two-shores.yan.json) |
| [深空邮局](cards/deep-space-mail-offline.png) | 选一颗星，收一封来自远方的回信。 | [原件](examples/deep-space-mail.yan.json) |
| 五分钟复盘 | 从一次选择里找一个能验证的假设。 | [原件](examples/review.yan.json) |

<details><summary>旧卡、离线使用与开发资料</summary>

[入口卡 01](cards/muyan-pass-01.png)、[02](cards/muyan-pass-02.png)、[03](cards/muyan-pass-03.png) 和 [04](cards/muyan-pass-04.png) 在线都读取[当前菜单](start.json)。已打开的对话可用 **/刷新沐衍** 检查更新。旧票、私人存档和来信继续由 Arcade 处理。

入口卡原图内置离线快照，01 为 0.2.0，02 为 0.6.0，03 和 04 都是 0.6.1。旧版[离线包](travel.json)仍可下载。05 内置与卡片语言一致的离线包。截图可能丢失快照。离线可用对轴、Studio 的本地功能和上面四个应用。Arcade、社区和公开发行需要联网。

原来的[对轴联网启动卡](cards/cueshift.png)仍通过兼容入口打开简体版。更早的[对轴双码卡](cards/archive/cueshift-my1-1.0.0.png)保留在归档中，仍可按 [MY1 离线卡](docs/card-1.md)读取。

底层的衍本格式用于存储应用的身份、开场和规则。[格式草案](docs/yan-0.1.md) · [Schema](schemas/yan-0.1.schema.json) · [作品卡读取](docs/card-1.md) · [文件摘要](SHA256SUMS) · [版本存档](releases/) · [早期制卡机](studio/MUYAN-Studio.html)

### 也可以直接发一张卡

[保存《深空邮局》PNG 原图](cards/deep-space-mail-1.0.0.png)，发给能读二维码、能访问链接的 AI，核对来源后打开。如果它无法读取链接，就直接上传上表中的作品文件。

<a href="cards/deep-space-mail-1.0.0.png"><img alt="深空邮局 · 固定版本入口" width="320" src="cards/deep-space-mail-1.0.0.png"></a>

</details>

## 香港繁體中文

把[沐衍入口卡](cards/muyan-pass-05-hk.png)原圖傳給能讀圖和開啟公開連結的 AI。輸入 **/Arcade** 進入遊戲廳，選 **/001** 接聽《異時來電》。想把對話裏的項目製成應用卡，就選 **/Studio**。輸入 **/應用** 看全部，**/沐衍** 返回首頁，**/繼續體驗** 接着上次的進度。

想調校字幕？傳送[對軸啟動卡](cards/cueshift-hk.png)，MUYAN 會直接開啟 **/對軸**。傳一份 SRT，告訴它「第 3 至 8 句提早半秒」。介面用繁體中文，字幕保留原文。AI 無法讀取連結時，傳送[離線套件](hk/travel.json)，再選 **/對軸**。

## English

Send the [English MUYAN pass](cards/muyan-pass-05-en.png) to an AI that can read images and fetch public files. Open **/Arcade** and choose **/001** to play OTHERLINE in English. Pick **/Studio** to turn a project from this chat into an app card. Use **/Apps** to browse, **/MUYAN** to go back and **/Resume** to pick up where you left off.

The [English CueShift card](cards/cueshift-en.png) opens **/CueShift** directly through MUYAN. Send an SRT and try “Move lines 3 to 8 half a second earlier.” CueShift keeps the subtitle text in its original language. If your AI can’t fetch links, send the [English offline bundle](en/travel.json) and choose **/CueShift**, or use the [browser tool](https://muyanlabs.com/en/products/muyan/#cueshift) on your device. Arcade, community apps and publishing require a connection.

In Studio, ask for the app file to publish. Select it on the [publishing page](https://muyan-studio.entrpy.workers.dev/#publish), review the full text and confirm publication. After verification the browser downloads your card. Anyone can copy a public app. Keep the encrypted management file and password separately for future updates or removal.

[Made by Muyan Labs](https://muyanlabs.com/)
