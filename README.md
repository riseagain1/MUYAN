# MUYAN　沐衍

**我在 AI 里做了个应用，发你一张图，你就能在自己的 AI 里用。**

剪完片子，发现整段字幕都晚了半秒。我用「对轴」把字幕调好。轮到你剪片时，我把这张应用卡发给你。卡里只有这套校时规则。我的片子、字幕和聊天都没放进去。

**[保存「对轴」应用卡](https://raw.githubusercontent.com/riseagain1/MUYAN/main/cards/cueshift.png)**　·　**[用网页调字幕](https://muyanlabs.com/products/muyan/#cueshift)**　·　**[打开 Studio](https://raw.githubusercontent.com/riseagain1/MUYAN/main/cards/studio-0.5.0.png)**　·　**[自助发行](https://muyan-studio.entrpy.workers.dev/#publish)**

<a href="cards/cueshift.png"><img alt="对轴 · CueShift 字幕校时工具" width="30%" src="cards/cueshift.png"></a>　<a href="cards/studio-0.5.0.png"><img alt="沐衍 Studio · 对话创作" width="31%" src="cards/studio-0.5.0.png"></a>　<a href="cards/night-train.png"><img alt="明日夜车 · 三站的选择" width="31%" src="cards/night-train.png"></a>

## 先试「对轴」

把应用卡的 **PNG 原图** 发给能读 MY1 码的 AI。读不全时，发[规则文件](releases/0.5.1/cueshift.yan.json)。已经有沐衍入口卡，直接回复 **/对轴** 即可。

给它一小段 SRT，试试「第 3 到 8 句提前 200 毫秒」，核对时间，再说「导出 SRT」。如果越到片尾偏得越多，告诉它第一句和最后一句实际开口的时间。能否读写附件和精确计算取决于你的 AI。纯文字对话可以粘贴短片段，长字幕也可用[网页工具](https://muyanlabs.com/products/muyan/#cueshift)在本机处理。

## /应用

| 应用 | 能做什么 | 文件 |
| --- | --- | --- |
| [对轴](cards/cueshift.png) | 校正 SRT 的时间，导出 SRT 或 WebVTT。 | [原件](releases/0.5.1/cueshift.yan.json) |
| [明日夜车](cards/night-train.png) | 在三个车站之间，遇见另一个做了相反选择的自己。 | [原件](releases/0.3.0/night-train.yan.json) |
| [两岸之间](cards/two-shores.png) | 试过两种不同的生活，再安排一次明天能做的小实验。 | [原件](releases/0.3.0/two-shores.yan.json) |
| [深空邮局](cards/deep-space-mail-offline.png) | 选一颗星，收一封来自远方的回信。 | [原件](examples/deep-space-mail.yan.json) |
| 五分钟复盘 | 从一次选择里找一个能验证的假设。 | [原件](examples/review.yan.json) |

## 再做一张自己的卡

把 [Studio 作品卡](cards/studio-0.5.0.png) 发到创作时的对话，说「把我们做过的项目列出来」。选一份，用 **/试玩** 走一遍，用 **/修改** 调整。留下操作规则，删掉你自己的材料、答案和闲聊。用别的输入再试一次。

**想让更多人看到**　用 **/发行** 核对全文，确认这一版可以公开。支持操作网页的 AI 可以帮你提交，核验通过后交付原图或领卡链接。也能直接把审好的作品粘贴到[发行室](https://muyan-studio.entrpy.workers.dev/#publish)。首次公开发行无需申请发行码。

**想留给自己或朋友**　用 **/制卡** 导出原件。保存[离线制卡机](https://github.com/riseagain1/MUYAN/raw/refs/heads/main/studio/MUYAN-Issue.html)，在浏览器中打开并导入原件，挑一幅画面，保存 PNG。离线卡不会自动上传或登记。

[使用发行室](docs/publishing.md) · [完整制作流程](docs/studio.md) · [旧版制卡机](studio/MUYAN-Studio.html) · [Studio 原件](releases/0.5.0/studio.yan.json) · [作品卡读码说明](docs/card-1.md)

**分享前审阅全文。** 公开作品可以被任何人保存和复制，离线卡也可被持卡人完整还原。若要日后更新或下架，请在自己的浏览器中完成发行，并在关闭页面前保存管理文件。

## 一张卡打开沐衍

<p align="center">
<a href="https://raw.githubusercontent.com/riseagain1/MUYAN/main/cards/muyan-pass-01.png"><img alt="MUYAN 沐衍 · 入口卡 01，发给 AI 打开" width="440" src="cards/muyan-pass-01.png"></a>
</p>

**[保存入口卡原图](https://raw.githubusercontent.com/riseagain1/MUYAN/main/cards/muyan-pass-01.png)**　·　[取离线包](travel.json)　·　[查看使用说明](docs/entry.md)

| 回复 | 会发生什么 |
| --- | --- |
| **/Arcade** | 进入 [Muyan Arcade](https://github.com/riseagain1/MUYAN-ARCADE)，选 **/001** 《异时来电》或 **/002** [《人生观众席》](https://muyanlabs.com/works/the-audience/)。 |
| **/应用** | 挑一个应用。也能直接发 **/对轴** 或 **/明日夜车**。旧命令 **/衍本** 仍然可用。 |
| **/社区** | 浏览最新公开作品。先看简介，再打开你选中的版本。 |
| **/Studio** | 把对话里做好的应用制成卡片。 |

**/沐衍** 暂停并返回，**/继续体验** 恢复，**/刷新沐衍** 读取新目录。旧入口卡联网会打开新版。原图内置的离线快照保持在 0.2.0。需要新版离线包时，可直接发送 [travel.json](travel.json)，其中包含五个应用和 Studio。Arcade、社区和公开发行需联网。旧游戏、私档和来信照常由 Arcade 处理。

**游戏可以直接选。** 随入口卡发 **/002**，给《人生观众席》讲一件最近发生的小事。想接起未来的自己打来的电话，发 **/001**。换号时先暂停当前游戏，再选同一个编号就能续玩。只有当前对话还保有进度时才能继续。

<details><summary>早期固定版本引用卡</summary>

### 也可以直接发一张卡

[保存《深空邮局》PNG 原图](cards/deep-space-mail-1.0.0.png)，发给能读二维码、能访问链接的 AI，核对来源后打开。如果它无法读取链接，就直接上传上表中的作品文件。

<a href="cards/deep-space-mail-1.0.0.png"><img alt="深空邮局 · 衍本引用卡" width="320" src="cards/deep-space-mail-1.0.0.png"></a>

</details>

## 开放格式与版本

「衍本」是 MUYAN 存放应用规则的一种文件格式（.yan.json）。对轴的时间换算方法、夜车上的对话约定都能写进这样的文件。卡片方便转发，应用在收卡人的 AI 里使用。

[入口说明](docs/entry.md) · [当前菜单](start.json) · [0.5.1 快照](releases/0.5.1/start.json) · [0.5.0 快照](releases/0.5.0/start.json) · [0.4.0 快照](releases/0.4.0/start.json) · [0.3.0 快照](releases/0.3.0/start.json) · [衍本 0.1 草案](docs/yan-0.1.md) · [JSON Schema](schemas/yan-0.1.schema.json) · [文件摘要](SHA256SUMS)

## English

Share an app you made with your AI. With [CueShift](cards/cueshift.png), a friend can fix the timing of their own subtitles without seeing your footage or chat. Send the original PNG to an AI that reads MY1 codes, or give it the [rules file](releases/0.5.1/cueshift.yan.json). Try “Move lines 3 to 8 earlier by 200 ms.” The [web tool](https://muyanlabs.com/en/products/muyan/#cueshift) also handles SRT files locally.

The [MUYAN pass](cards/muyan-pass-01.png) opens a menu. Use **/CueShift** for the subtitle tool or **/Arcade** for games. Enter **/001** for OTHERLINE or **/002** for The Audience. The MUYAN pass uses the Chinese lobby. The [standalone Arcade pass](https://riseagain1.github.io/MUYAN-ARCADE/?lang=en#pass) has an English edition.

Use the Studio card to develop and review an app in conversation. Choose **/发行** for public distribution. After explicit approval, a browser-capable assistant can submit the reviewed text and return a verified card or pickup link. To manage future revisions, publish in [your own browser](https://muyan-studio.entrpy.workers.dev/#publish) and save the management file before closing the tab. Download the [offline card maker](studio/MUYAN-Issue.html), open it in a browser, import the approved Yan file or JSON, and save the resulting PNG. Anyone with the card can recover the text. Saving it does not upload or publish your work.

[Muyan Labs](https://muyanlabs.com/) · [Arcade](https://github.com/riseagain1/MUYAN-ARCADE)
