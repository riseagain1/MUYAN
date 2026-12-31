# MUYAN

## MUYAN v1.0.0 · 2026-12-31

| 应用 · App | 公开版本 · Release | Build |
| --- | --- | --- |
| MUYAN | 1.0.0 | 0.7.7 |
| Arcade | 1.0.0 | 0.4.9 |
| Studio | 1.0.0 | 0.7.1 |
| OTHERLINE | 1.1.0 | 27.2 |
| CueShift | 2.1.0 | 2.0.3 |

旧卡和存档继续按原编号读取。手动 /检查更新 只查当前应用，单独 /确认升级 才切换。Studio 的游戏和工具可在同一公开版本发布多次修复。

舊卡及存檔仍然有效。手動 /檢查更新 後，單獨傳送 /確認升級 才會切換。

Use /check-update in the active app, then /confirm-upgrade separately. Existing cards and saves retain their pinned builds. Studio apps can ship fixes under the same release label.

**Your AI is the computer. MUYAN brings the apps.**

MUYAN 是 Muyan Labs 做的应用入口。想玩游戏，去 MUYAN Arcade 看看。想让字幕跟上画面，用对轴。和 AI 一起做了个好用的工具，交给 Studio 印成卡，送给朋友。

<p align="center">
<a href="https://raw.githubusercontent.com/riseagain1/MUYAN/main/cards/muyan-pass-08-zh.png"><img alt="MUYAN · 万家灯火" width="300" src="cards/muyan-pass-08-zh.png"></a>
</p>

| 语言 · Language | MUYAN | Arcade | CueShift | Studio | 离线包 · Offline |
| --- | --- | --- | --- | --- | --- |
| 简体中文 | [MUYAN](https://raw.githubusercontent.com/riseagain1/MUYAN/main/cards/muyan-pass-08-zh.png) | [Arcade](https://raw.githubusercontent.com/riseagain1/MUYAN/main/cards/arcade-08-zh.png) | [对轴](https://raw.githubusercontent.com/riseagain1/MUYAN/main/cards/cueshift-07-zh.png) | [Studio](https://raw.githubusercontent.com/riseagain1/MUYAN/main/cards/studio-07-zh.png) | [travel.json](zh/travel.json) |
| 繁體中文 | [MUYAN](https://raw.githubusercontent.com/riseagain1/MUYAN/main/cards/muyan-pass-08-hk.png) | [Arcade](https://raw.githubusercontent.com/riseagain1/MUYAN/main/cards/arcade-08-hk.png) | [對軸](https://raw.githubusercontent.com/riseagain1/MUYAN/main/cards/cueshift-07-hk.png) | [Studio](https://raw.githubusercontent.com/riseagain1/MUYAN/main/cards/studio-07-hk.png) | [travel.json](hk/travel.json) |
| English | [MUYAN](https://raw.githubusercontent.com/riseagain1/MUYAN/main/cards/muyan-pass-08-en.png) | [Arcade](https://raw.githubusercontent.com/riseagain1/MUYAN/main/cards/arcade-08-en.png) | [CueShift](https://raw.githubusercontent.com/riseagain1/MUYAN/main/cards/cueshift-07-en.png) | [Studio](https://raw.githubusercontent.com/riseagain1/MUYAN/main/cards/studio-07-en.png) | [travel.json](en/travel.json) |

**MUYAN v1.0**　在你正用的应用里单发 **/检查更新**。看到名称和新旧版本号后，想升级就发 **/确认升级**。在首页查 MUYAN，在大厅查 Arcade，接通《异时来电》后只查游戏。切换应用后需要重新检查。旧卡照用，旧菜单可先发 **/刷新沐衍**。

**下次直接说「打开 MUYAN」**　首次打开联网首页，按菜单底部的 ☆ 提示发送 `/添加MUYAN`。选 **1 快捷启动** 或 **2 快捷启动＋智能推荐**，核对短句后再确认。也可打开[入口设置](https://muyanlabs.com/play/muyan/)。只玩游戏也能[单独添加 MUYAN Arcade](https://muyanlabs.com/play/arcade/)。能否在新对话唤起，取决于 AI 是否带入了已保存的偏好、自定义指令或已启用的技能。游戏进度要另存。

选 1 只在点名时打开。选 2 或以后用 `/MUYAN推荐` 开启推荐后，说「帮我找个调字幕的应用」就可以从当前菜单找对轴。说「我想玩《异时来电》」则直接交给 Arcade。用 `/MUYAN设置` 查看或更改选择。[三语指令与移除方法](docs/entry.md#shortcuts)

在同一段对话里长期使用时，MUYAN、Studio 和对轴各自检查更新。距上次检查满 72 小时后，下一次使用时尝试查新。没有可靠时间时按每 50 条用户消息检查。联网可用且发现新版才提示。可直接回复「现在更新」「稍后提醒」「跳过此版本」，也可说「关闭更新提醒」。旧指令 `/检查Studio更新` 和 `/检查对轴更新` 仍可用。

新智能推荐偏好会按需读取目录，最多推荐一项。选中后才补齐启动资料。官网可汇总资源读取次数，拒绝统计时直接读取 GitHub 原件。旧偏好仍可用。

联网入口的匿名启动计数默认关闭。另行允许后，支持的 AI 宿主还可报告添加、设置、快捷唤起和推荐操作。只发送固定的动作、协议版本和语言，不附带对话、文件或用户标识。可以告诉 AI「不要发送匿名统计」。离线包不联网。

想先逛逛，选 MUYAN 入口卡 08《万家灯火》。想直接开玩，选 Arcade 08。Studio 和对轴用 07 版。每张卡都有简体中文、香港繁體中文和 English 可选。菜单和对话跟着卡片的语言走，字幕和信件保留原文。

保存 **PNG 原图**，把整张大图发给能读二维码、能访问公开文件的 AI。只收到图片描述？去官网的[入口卡帮助](https://muyanlabs.com/products/muyan/#pass-help)或[应用卡选单](https://muyanlabs.com/products/muyan/#launcher)，复制对应的入口或启动语句，粘贴到同一段对话。也可以直接复制[这里的三语启动语句](docs/entry.md#text)。

| 应用卡 | 在 MUYAN 里发送 | 试试这样用 |
| --- | --- | --- |
| [Arcade 08](cards/arcade-08-zh.png) | **/Arcade** | 看到游戏列表后，单发 **/001** 接听《异时来电》。 |
| [Studio](cards/studio-07-zh.png) | **/Studio** | 回到做项目的对话里，说「把我们做过的项目列出来，我想挑一个做成应用」。 |
| [对轴 · CueShift](cards/cueshift-07-zh.png) | **/对轴** | 优先发 SRT 或 VTT，试试「第八句晚出现六帧，结束不变」。核对时间轴后，导出字幕。 |

**直接打开 MUYAN Arcade**　把 Arcade 08 单独发到新对话。AI 会直接从 [Arcade 的 GitHub](https://github.com/riseagain1/MUYAN-ARCADE) 读取大厅。已经在 MUYAN 里？发 **/Arcade**，MUYAN 会在这时读取同一个大厅。旧卡和发布片里的卡仍然有效。在大厅发送 **/添加Arcade** 添加快捷入口，用 **/检查更新** 检查版本。

AI 读不到卡或链接时，去[Arcade 帮助](https://muyanlabs.com/products/arcade/#lobby-help)点「复制 Arcade 入口」，贴回原对话。也可以提前保存 Arcade 离线大厅卡（[简体中文](https://riseagain1.github.io/MUYAN-ARCADE/assets/pass-zh.png?v=0.4.5) · [English](https://riseagain1.github.io/MUYAN-ARCADE/assets/pass-en.png?v=0.4.5)）。离线能看游戏列表，选 **/001** 加载游戏仍需联网。

在 MUYAN 首页，直接回复表里的指令就能选择应用。**/MUYAN** 返回首页，**/继续体验** 回到上次打开的应用。进度取决于当前对话保留的内容。**/应用** 看全部，**/社区** 看大家最近发行的作品。

## 让朋友用自己的材料试一次

你修好了采访的字幕，朋友也想试试。把[对轴启动卡](https://raw.githubusercontent.com/riseagain1/MUYAN/main/cards/cueshift-07-zh.png)发给他。他在自己的 AI 对话里打开对轴，传自己的 SRT 或 VTT 字幕。AI 能读取视频中的独立文字轨时也可以发视频。对于压在画面里的字幕，请提供原字幕文件。卡上只有启动信息，你的视频、台词和私聊都留在你这里。

这张卡需要联网。MUYAN 按卡片语言从 [CueShift 开源仓库](https://github.com/riseagain1/CueShift)读取对应版本。AI 停在首页时，回复 **/CueShift**。读不到链接时，可以把同语种的离线包和字幕一起发给 AI。

在 AI 对话里打开对轴 2.0，发一份 SRT 或 VTT 字幕。输入 `/select 8` 选中第八句，再发 `/in +6f` 只推迟入点。按帧调整需要已知的固定帧率，也可以用 `/in +250ms`。用 `/undo` 撤销，用 `/export srt` 导出。对话里能否读取媒体、生成预览或附件，取决于所用的 AI。[查看产品演示和启动卡](https://muyanlabs.com/products/muyan/#cueshift)

## 做一张自己的卡

1. 从[官网获取 Studio 直达卡](https://muyanlabs.com/products/studio/)，或在 MUYAN 里用 **/Studio**。直接说想做什么，也可以发 **/导入**，附一份已有的指令或 TXT。用 **/试玩** 走一遍，**/测试** 试异常输入，再用 **/审稿** 核对规则。
2. 首次公开用 **/发行**，将 `.yan.json` 原件交给[发行室](https://muyan-studio.entrpy.workers.dev/#publish)。用自己的浏览器下载加密管理文件，另存口令，重新打开验证，再确认公开。任何人都能复制公开内容。下架无法收回已保存的副本。
3. 已经发过就说 **/更新作品**，提供公开卡或链接。先在[本机检查旧数据](https://muyanlabs.com/products/studio/compat/)，再[解锁原作](https://muyan-studio.entrpy.workers.dev/#update)。只有作者操作管理文件和口令。长期卡跟随推荐版，固定卡留在指定版本。在已发行的应用里也可以用 **/检查更新** 查看作者推荐版，**/确认升级** 只更新这段对话。旧数据另存副本。离线文件无法检查。

只想发给朋友？可以在[网页上做快捷卡](https://muyanlabs.com/products/studio/#maker)，直接分享 PNG，快捷卡不用于公开发行。已有完整应用时，用 **/制卡** 取得原件，下载[离线制卡机](https://github.com/riseagain1/MUYAN/raw/refs/heads/main/studio/MUYAN-Issue.html)，在浏览器中打开，导入文件并保存 PNG。文件留在本机，持卡人能读到完整规则。

[Studio 简体离线卡](cards/studio-0.6.0.png) · [Studio 应用文件](releases/0.7.1/studio.yan.json) · [制作指南](docs/studio.md) · [发行与管理](docs/publishing.md)

## 更多应用

| 应用 | 试一次 | 文件 |
| --- | --- | --- |
| [明日夜车](cards/night-train.png) | 经过三站，遇见当初做了另一种选择的自己。 | [原件](releases/0.3.0/night-train.yan.json) |
| [两岸之间](cards/two-shores.png) | 试过两种生活，再安排一次明天能做的小实验。 | [原件](releases/0.3.0/two-shores.yan.json) |
| [深空邮局](cards/deep-space-mail-offline.png) | 选一颗星，收一封来自远方的回信。 | [原件](examples/deep-space-mail.yan.json) |
| 五分钟复盘 | 从一次选择里找一个能验证的假设。 | [原件](examples/review.yan.json) |

<details><summary>旧卡、离线使用与开发资料</summary>

[入口卡 01](cards/muyan-pass-01.png)、[02](cards/muyan-pass-02.png)、[03](cards/muyan-pass-03.png) 和 [04](cards/muyan-pass-04.png) 在线都读取[当前菜单](start.json)。旧对话可用 **/刷新沐衍** 直接刷新到兼容的新版。旧票、私人存档和来信继续由 Arcade 处理。

Arcade 07 的[简体](cards/arcade-07-zh.png)、[繁體](cards/arcade-07-hk.png)和 [English](cards/arcade-07-en.png) 仍通过 MUYAN 打开 MUYAN Arcade。想从 Arcade 直接读取大厅，可保存上方的 08 版。

入口卡 07 的[简体](cards/muyan-pass-07-zh.png)、[繁體](cards/muyan-pass-07-hk.png)和 [English](cards/muyan-pass-07-en.png) 原图，以及[三款应用卡 06](docs/entry.md#旧卡仍可使用) 都能继续使用。

05 系列原图仍可下载。入口卡有[简体](cards/muyan-pass-05-zh.png)、[繁體](cards/muyan-pass-05-hk.png)和 [English](cards/muyan-pass-05-en.png) 三版，对轴启动卡也保留了[简体](cards/cueshift-zh.png)、[繁體](cards/cueshift-hk.png)和 [English](cards/cueshift-en.png) 三版。

入口卡原图内置离线快照，01 为 0.2.0，02 为 0.6.0，03 和 04 都是 0.6.1。05 和 06 内置同语种的 0.6.1 快照。07 和 08 都内置 0.6.3 离线菜单。上表单独提供 0.7.7 离线包。截图可能丢失快照。离线可用对轴、Studio 的本地功能和上面四个应用。MUYAN 离线包不含 Arcade。加载游戏、使用社区和公开发行需要联网。

原来的[对轴联网启动卡](cards/cueshift.png)仍通过兼容入口打开简体版。更早的[对轴双码卡](cards/archive/cueshift-my1-1.0.0.png)保留在归档中，仍可按 [MY1 离线卡](docs/card-1.md)读取。

底层的衍本格式用于存储应用的身份、开场和规则。[格式草案](docs/yan-0.1.md) · [Schema](schemas/yan-0.1.schema.json) · [作品卡读取](docs/card-1.md) · [文件摘要](SHA256SUMS) · [版本存档](releases/) · [早期制卡机](studio/MUYAN-Studio.html)

### 也可以直接发一张卡

[保存《深空邮局》PNG 原图](cards/deep-space-mail-1.0.0.png)，发给能读二维码、能访问链接的 AI，核对来源后打开。如果它无法读取链接，就直接上传上表中的作品文件。

<a href="cards/deep-space-mail-1.0.0.png"><img alt="深空邮局 · 固定版本入口" width="320" src="cards/deep-space-mail-1.0.0.png"></a>

</details>

## 香港繁體中文

**MUYAN v1.0**　在使用中的程式單獨傳送 **/檢查更新**。看到名稱和新舊版本後，想升級就傳送 **/確認升級**。在首頁查 MUYAN，在大廳查 Arcade，接通《異時來電》後只查遊戲。切換程式後須重新檢查。舊卡照用，舊選單可先傳送 **/刷新沐衍**。

**下次直接說「打開 MUYAN」**　首次開啟網上首頁，按選單底部的 ☆ 提示傳送 `/加入MUYAN`。選 **1 快捷啟動** 或 **2 快捷啟動＋智能推薦**，核對短句後再確認。亦可到[入口設定](https://muyanlabs.com/hk/play/muyan/)。只玩遊戲也可以[單獨加入 MUYAN Arcade](https://muyanlabs.com/hk/play/arcade/)。新對話能否喚起入口，視乎 AI 有否帶入已儲存的偏好、自訂指令或已啟用的技能。遊戲進度須另存。

選 1 只在點名時開啟。選 2 或日後用 `/MUYAN推薦` 啟用推薦後，說「幫我找個調校字幕的程式」便可從目前選單找到對軸。說「我想玩《異時來電》」會直接交給 Arcade。用 `/MUYAN設定` 查看或更改選擇。[三語指令及移除方法](docs/entry.md#shortcuts)

在同一段對話裏長期使用時，MUYAN、Studio 和對軸分別檢查更新。相隔 72 小時後，下次使用時嘗試檢查。沒有可靠時間則每 50 則用戶訊息檢查一次。連線成功並有新版才提示。可回覆「立即更新」「稍後提醒」「略過此版本」，也可以說「關閉更新提醒」。舊指令 `/檢查Studio更新` 及 `/檢查對軸更新` 仍可用。

新的智能推薦偏好會按需查閱目錄，最多推薦一項。選擇後才補齊啟動資料。官網可匯總資源讀取次數，拒絕統計時直接讀取 GitHub 原件。舊偏好仍可用。

網上入口的匿名啟動統計預設關閉。另行允許後，支援的 AI 宿主亦可回報加入、設定、快捷啟動及推薦操作。只傳送固定的動作、通訊協定版本及語言，不附帶對話、檔案或用戶識別碼。可告訴 AI「不要傳送匿名統計」。離線套件不會連線。

把[MUYAN 入口卡 08](cards/muyan-pass-08-hk.png)的 PNG 原圖傳給能讀取二維碼和開啟公開連結的 AI。想把對話裏的項目製成應用卡，選 [Studio](cards/studio-07-hk.png)。用 **/應用** 看全部，**/MUYAN** 返回首頁，**/繼續體驗** 接着上次的進度。

**直接打開 MUYAN Arcade**　把 [Arcade 08 原圖](cards/arcade-08-hk.png)單獨傳到新對話。AI 會直接從 [Arcade 的 GitHub](https://github.com/riseagain1/MUYAN-ARCADE) 讀取香港繁體中文大廳。在大廳傳送 **/加入Arcade** 加入快捷入口，用 **/檢查更新** 檢查版本。已在 MUYAN 裏？傳送 **/Arcade**，MUYAN 會在這時從同一個網址打開 MUYAN Arcade。舊卡和影片中的卡仍可使用。看到遊戲列表後，再單獨傳送 **/001** 接聽《異時來電》。

如要離線查看遊戲列表，可預先儲存 Arcade 離線大廳卡（[簡體中文](https://riseagain1.github.io/MUYAN-ARCADE/assets/pass-zh.png?v=0.4.5) · [English](https://riseagain1.github.io/MUYAN-ARCADE/assets/pass-en.png?v=0.4.5)）。載入遊戲仍需連線。

如果 AI 只描述畫面，到[Arcade 說明](https://muyanlabs.com/hk/products/arcade/#lobby-help)按「複製 Arcade 入口」，貼到同一段對話。其他卡片可在[入口卡說明](https://muyanlabs.com/hk/products/muyan/#pass-help)或[應用程式選單](https://muyanlabs.com/hk/products/muyan/#launcher)複製相應的啟動指令。

傳送[對軸啟動卡](cards/cueshift-07-hk.png)及 SRT 或 VTT 字幕。若 AI 能讀取獨立文字字幕軌，亦可傳送影片。試試「第 8 句入點延後六格，結束時間不變」。已知固定幀率時可逐格微調，亦可用毫秒。介面用繁體中文，字幕保留原文。AI 無法讀取連結時，可傳送[離線套件](hk/travel.json)再選 **/對軸**。影片預覽功能視乎所用的 AI 而定。[查看對軸示範及啟動卡](https://muyanlabs.com/hk/products/muyan/#cueshift)

從[官網取得 Studio 直達卡](https://muyanlabs.com/hk/products/studio/)，或傳送 **/Studio**。用 **/匯入** 加入現有指令或 TXT，**/試玩**、**/測試** 後再 **/審稿**。首次公開請用 **/發行** 取得原檔，在自己的瀏覽器開啟[發行室](https://muyan-studio.entrpy.workers.dev/?lang=hk#publish)。下載加密管理檔案，另存口令，重新開啟驗證，才確認公開。任何人都可複製全文。更新已有作品，請用 **/更新作品**，[在本機檢查舊資料](https://muyanlabs.com/hk/products/studio/compat/)，然後[解鎖原作](https://muyan-studio.entrpy.workers.dev/?lang=hk#update)。切勿將管理檔案或口令交給 AI。長期卡跟隨推薦版，固定卡保留指定版本。在已發行的程式裏也可以用 **/檢查更新** 查看作者推薦版，**/確認升級** 只更新這段對話。舊資料另存副本。離線檔案無法檢查。

## English

**MUYAN v1.0**　Send **/check-update** in the app you’re using. Review the name and both versions, then send **/confirm-upgrade** if you want to switch. Home checks MUYAN, the lobby checks Arcade and an active call checks only OTHERLINE. Check again after switching apps. Keep your card. Older menus still accept **/Refresh**.

Use the same commands in a published Studio app to check its creator’s recommended release. Upgrading affects only this chat. Fixed cards keep their original version. Your old data stays intact. Offline files can’t check for updates.

**Say “Open MUYAN” next time.** Look for ☆ at the bottom of the online home menu and send `/AddMUYAN`. Choose **1 Quick launch** or **2 Quick launch + smart suggestions**. Review the sentence before you confirm. You can also use [MUYAN setup](https://muyanlabs.com/en/play/muyan/). Just want games? [Add MUYAN Arcade separately](https://muyanlabs.com/en/play/arcade/). A fresh chat needs your AI to load the saved preference, custom instruction or enabled skill. Save game progress separately.

Option 1 opens MUYAN only by name. With option 2, try “Find an app for timing subtitles” to find CueShift. You can enable suggestions later with `/MUYANSuggest`. “Play OTHERLINE” sends the game choice directly to Arcade. Use `/MUYANSettings` to review or change your choices. [Commands and removal](docs/entry.md#shortcuts)

In a long chat, MUYAN, Studio and CueShift check independently on the next interaction after 72 hours, or every 50 user messages without a reliable clock. Only a verified newer version triggers an offer. Reply “Update now”, “Remind me later”, “Skip this version” or “Turn off update reminders”. Older commands such as `/CheckStudio` and `/CheckCueShift` still work.

The new suggestion preference checks the catalog as needed, suggests at most one match and loads any missing launch details after you choose. The site can count resource requests. Opting out uses GitHub directly. Older preferences still work.

Anonymous online launch counts are off by default. With separate permission, a compatible host may also report shortcut setup, settings, launches and suggestions. Reports contain a fixed action, protocol version and language without chats, files or user IDs. You can tell your AI to skip anonymous counts. Offline bundles never connect.

Send the [English MUYAN Pass 08](cards/muyan-pass-08-en.png) as a full-size PNG to an AI that can read QR codes and fetch public files. Send the [Studio card](cards/studio-07-en.png) in a project chat to make an app card. Use **/Apps** to browse, **/MUYAN** to go back and **/Resume** to pick up where you left off.

**Open MUYAN Arcade.** Send the [Arcade 08 PNG](cards/arcade-08-en.png) on its own in a new chat. Your AI reads the lobby directly from [Arcade’s GitHub](https://github.com/riseagain1/MUYAN-ARCADE). Already in MUYAN? Send **/Arcade** to load the same file on demand. Older cards, including the one shown in the film, still work. Once the games appear, send **/001** to play OTHERLINE. In the lobby, use **/check-update** to check Arcade.

In the lobby, send **/addarcade** to set up a shortcut. To view the game list offline, save an Arcade offline lobby pass in [English](https://riseagain1.github.io/MUYAN-ARCADE/assets/pass-en.png?v=0.4.5) or [Simplified Chinese](https://riseagain1.github.io/MUYAN-ARCADE/assets/pass-zh.png?v=0.4.5). Loading a game still needs a connection.

If your AI only describes the picture, choose **Copy lobby entry** in [Arcade help](https://muyanlabs.com/en/products/arcade/#lobby-help) and paste it into the same chat. For other cards, use [pass help](https://muyanlabs.com/en/products/muyan/#pass-help) or [choose the matching app](https://muyanlabs.com/en/products/muyan/#launcher) to copy its instructions.

The [English CueShift card](cards/cueshift-07-en.png) opens **/CueShift**. Attach an SRT or VTT file and try “Cue 8 start 6 frames later”. Frame edits require a known constant frame rate. You can also specify milliseconds. If your AI cannot read links, send the [offline bundle](en/travel.json) and choose **/CueShift**. Use a video only if your AI can read a separate text track. For burned-in captions, supply the original subtitle file. Previews and file exports depend on your AI tools. [See the CueShift demo and launch card](https://muyanlabs.com/en/products/muyan/#cueshift). Games, community apps and publishing require a connection.

Get the [Studio card](https://muyanlabs.com/en/products/studio/) or send **/Studio**. Use **/Import** with existing instructions or a TXT file, then **/Try**, **/Test** and **/Review**. For a first release, **/Publish** gives you an app file. Open the [publishing desk](https://muyan-studio.entrpy.workers.dev/?lang=en#publish) in your own browser. Download the encrypted management file, keep its passphrase separately and reopen it to verify your backup before confirming. Anyone can copy a published app. For an existing release use **/UpdateApp**, [test old data locally](https://muyanlabs.com/en/products/studio/compat/) and [unlock the original](https://muyan-studio.entrpy.workers.dev/?lang=en#update). Keep management files and passphrases out of chat. Live cards follow the recommended version. Fixed cards stay pinned. Save migrated data as a separate copy after review.

[Made by Muyan Labs](https://muyanlabs.com/)
