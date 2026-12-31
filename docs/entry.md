# MUYAN · 打开第一个应用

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

想先看菜单，选 MUYAN 入口卡 08《万家灯火》。想直接打开 MUYAN Arcade，选 Arcade 08。调字幕用对轴 07，做应用用 Studio 07。每张卡都有三种语言。

| 语言 | MUYAN 入口卡 08 | MUYAN Arcade 08 | 字幕 | 制卡 | MUYAN 离线包 |
| --- | --- | --- | --- | --- | --- |
| 简体中文 | [万家灯火](https://raw.githubusercontent.com/riseagain1/MUYAN/main/cards/muyan-pass-08-zh.png) | [Arcade](https://raw.githubusercontent.com/riseagain1/MUYAN/main/cards/arcade-08-zh.png) | [对轴](https://raw.githubusercontent.com/riseagain1/MUYAN/main/cards/cueshift-07-zh.png) | [Studio](https://raw.githubusercontent.com/riseagain1/MUYAN/main/cards/studio-07-zh.png) | [离线包](https://raw.githubusercontent.com/riseagain1/MUYAN/main/zh/travel.json) |
| 香港繁體中文 | [萬家燈火](https://raw.githubusercontent.com/riseagain1/MUYAN/main/cards/muyan-pass-08-hk.png) | [Arcade](https://raw.githubusercontent.com/riseagain1/MUYAN/main/cards/arcade-08-hk.png) | [對軸](https://raw.githubusercontent.com/riseagain1/MUYAN/main/cards/cueshift-07-hk.png) | [Studio](https://raw.githubusercontent.com/riseagain1/MUYAN/main/cards/studio-07-hk.png) | [離線套件](https://raw.githubusercontent.com/riseagain1/MUYAN/main/hk/travel.json) |
| English | [City of Lights](https://raw.githubusercontent.com/riseagain1/MUYAN/main/cards/muyan-pass-08-en.png) | [Arcade](https://raw.githubusercontent.com/riseagain1/MUYAN/main/cards/arcade-08-en.png) | [CueShift](https://raw.githubusercontent.com/riseagain1/MUYAN/main/cards/cueshift-07-en.png) | [Studio](https://raw.githubusercontent.com/riseagain1/MUYAN/main/cards/studio-07-en.png) | [Offline bundle](https://raw.githubusercontent.com/riseagain1/MUYAN/main/en/travel.json) |

保存 **PNG 原图**，把完整大图发到能读二维码、能访问公开文件的 AI 对话里。请勿裁掉顶部文字或右下角的二维码。想换语言，告诉 AI 就行。传外语字幕不会改变菜单语言。

**Arcade 08**　新开一段对话，单独发卡。AI 会直接从 [Arcade 的 GitHub](https://github.com/riseagain1/MUYAN-ARCADE) 读取大厅。等游戏列表出现，再发游戏编号。已经在 MUYAN 里？直接用下表的指令。

| 在 MUYAN 里发送 | 可以先试什么 |
| --- | --- |
| **/Arcade** | 打开 MUYAN Arcade。看到大厅里的游戏列表后，再单发 **/001** 接听《异时来电》。只看到卡面上的一句预告，还不能确认游戏已加载。 |
| **/Studio** | 在做项目的对话里，选一个应用，试用、修改，再做成卡。[从创作到分享](studio.md) |
| **/对轴** · **/對軸** · **/CueShift** | 打开视频或字幕，对照时间轴调整入点和出点，检查重叠，再导出 SRT 或 WebVTT。 |

<a id="shortcuts"></a>

## 在新对话里打开 · 在新對話開啟 · Open in a new chat

| 操作 | [简体中文](https://muyanlabs.com/play/muyan/) | [香港繁體中文](https://muyanlabs.com/hk/play/muyan/) | [English](https://muyanlabs.com/en/play/muyan/) |
| --- | --- | --- | --- |
| 查看 · Review | `/MUYAN设置` | `/MUYAN設定` | `/MUYANSettings` |
| 添加 · Add | `/添加MUYAN` | `/加入MUYAN` | `/AddMUYAN` |
| 允许推荐 · Allow suggestions | `/MUYAN推荐` | `/MUYAN推薦` | `/MUYANSuggest` |
| 仅点名 · By name only | `/关闭MUYAN推荐` | `/關閉MUYAN推薦` | `/MUYANQuiet` |
| 移除 · Remove | `/移除MUYAN` | `/移除MUYAN` | `/RemoveMUYAN` |
| 验证 · Try it | 打开 MUYAN | 打開 MUYAN | Open MUYAN |
| 添加 Arcade | `/添加Arcade` | `/加入Arcade` | `/addarcade` |
| 验证 Arcade | 打开 Arcade | 打開 Arcade | Open Arcade |
| 只加 Arcade · Games only | [添加 MUYAN Arcade](https://muyanlabs.com/play/arcade/) | [加入 MUYAN Arcade](https://muyanlabs.com/hk/play/arcade/) | [Add MUYAN Arcade](https://muyanlabs.com/en/play/arcade/) |

**兼容旧卡**　`/添加沐衍`、`/加入沐衍`、`/添加游戏厅`、`/加入遊戲廳` 和原中文指令仍有效。说「打开沐衍」「打开游戏厅」也可以。品牌不分大小写。新对话需由 AI 带入相应偏好。旧卡内置的离线菜单保持原样。

**简体中文**　首次联网打开 MUYAN，在首页底部找到 ☆，发送 `/添加MUYAN`。等两项出现后，回复 **1 快捷启动** 或 **2 快捷启动＋智能推荐** 的编号。也可以从 `/应用` 进入 `/MUYAN设置`。先看 AI 准备保存的短句，确认后才保存。AI 若无法确认保存，请把短句贴到自定义指令，或到上表的设置页选择安装方式。换一段新对话说「打开 MUYAN」验证。AI 若没带入入口或无法联网，请重发卡片或用下方文字。置顶只能方便回到原对话。

选 1 只在你点名时打开。选 2 或以后用 `/MUYAN推荐` 开启推荐，AI 会在你主动找游戏或 AI 应用时查看当前菜单。说「帮我找个调字幕的应用」可得到对轴的建议，等你选择才打开。明确说「我想玩《异时来电》」等同选择 `/001`。两个入口都添加时，游戏交给 Arcade 一次。关闭游戏推荐后，MUYAN 也会遵守。只想关闭推荐可保留入口。移除只清除选中的入口，手动添加的指令或技能须在原处删除或停用。进度和存档另行管理。

**香港繁體中文**　首次上網開啟 MUYAN，在首頁底部找到 ☆，傳送 `/加入MUYAN`。待兩個選項出現後，回覆 **1 快捷啟動** 或 **2 快捷啟動＋智能推薦** 的編號。亦可從 `/應用` 進入 `/MUYAN設定`。先核對短句，確認後才儲存。AI 若無法核實，可貼到自訂指令，或在上表的設定頁選擇安裝方式。另開新對話說「打開 MUYAN」試試。若 AI 未帶入入口或無法連線，可再傳卡片或使用下方文字。置頂只方便返回原對話。

選 1 只在你點名時開啟。選 2 或日後用 `/MUYAN推薦` 啟用推薦，AI 會在你主動找遊戲或 AI 應用程式時查看目前選單。試說「幫我找個調校字幕的程式」，選擇後才會開啟。說「我想玩《異時來電》」等同選擇 `/001`。兩個入口都已加入時，遊戲只交給 Arcade 一次。關閉遊戲推薦後，MUYAN 亦會遵守。移除只影響所選入口。手動加上的指令或技能須在原處刪除或停用。進度及存檔另行管理。

**English**　On your first online visit, look for ☆ at the bottom of the home menu and send `/AddMUYAN`. Once the two options appear, reply with the number for **1 Quick launch** or **2 Quick launch + smart suggestions**. You can also open `/MUYANSettings` via `/Apps`. Review the proposed sentence before confirming. If your AI cannot verify the change, paste it into custom instructions or use the setup link above. Test “Open MUYAN” in a new chat. If your AI lacks the preference or network access, send the pass again or use the text below. Pinning helps you return to the original chat.

Option 1 opens MUYAN only by name. With option 2, your AI can check the current menu when you ask for games or AI apps. You can also enable suggestions later with `/MUYANSuggest`. Try “Find an app for timing subtitles”. You choose whether to open the suggestion. “Play OTHERLINE” selects `/001` directly. With both entries, Arcade handles game requests once. MUYAN respects disabled game suggestions. Removal affects only your chosen entry. Delete manual instructions or disable skills where you added them. Save progress separately.

<a id="text"></a>

## 读不出图片时，改发文字

AI 不支持读图、找不到二维码或只描述了画面时，展开下方对应语言，复制一整组文字和网址，发到同一段对话。想先看菜单，复制 MUYAN 一栏。想直接打开 MUYAN Arcade，复制 Arcade 一栏。

AI 读不到链接，或选了 Arcade 却让你再找文件？到官网[Arcade 帮助](https://muyanlabs.com/products/arcade/#lobby-help)点「复制 Arcade 入口」，把完整厅规贴回原对话。其他卡片可在[入口卡帮助](https://muyanlabs.com/products/muyan/#pass-help)或[应用卡选单](https://muyanlabs.com/products/muyan/#launcher)复制相应的启动语句。

想离线看游戏列表，先保存 Arcade 离线大厅卡（[简体中文](https://riseagain1.github.io/MUYAN-ARCADE/assets/pass-zh.png?v=0.4.5) · [English](https://riseagain1.github.io/MUYAN-ARCADE/assets/pass-en.png?v=0.4.5)）。发 **/001** 加载《异时来电》仍需联网。要离线用 Studio 或对轴，下载上表同语种的 MUYAN 离线包，把文件和 **/Studio** 或 **/CueShift** 一起发给能读附件的 AI。

<details><summary>简体中文 · 复制一组文字和网址</summary>

**MUYAN**

```text
请读取并核对完整 MUYAN 入口。仅当 GitHub 连接失败时，才用第二个网址重试一次。内容不全或校验失败就停止并说明。首条回复只显示简体中文 home 菜单原文，保留版本号和检查更新指令。等我选择后，再按 routes 读取对应应用。
https://raw.githubusercontent.com/riseagain1/MUYAN/main/zh/start.json?v=0.7.7
https://muyanlabs.com/play/muyan/zh.json
```

**Arcade**

```text
https://raw.githubusercontent.com/riseagain1/MUYAN-ARCADE/main/start/zh.json
读取上述 Arcade 入口，用简体中文只显示大厅，等我发 /001。
```

直接打开简体中文大厅。看到游戏列表后，单发 **/001** 联网加载游戏。检查大厅版本可发 **/检查更新**。

**对轴**

```text
请读取下方 MUYAN 入口文件，打开 /CueShift，用简体中文请我提供视频、SRT 或 VTT 字幕。如果无法读取完整文件，请告诉我。
https://raw.githubusercontent.com/riseagain1/MUYAN/main/zh/cue.json?v=0.7.7
```

**Studio**

```text
请读取下方 MUYAN 入口文件，打开 /Studio，用简体中文问我想新建、导入指令还是更新已有作品。如果无法读取完整文件，请告诉我。
https://raw.githubusercontent.com/riseagain1/MUYAN/main/zh/start.json?v=0.7.7
```

</details>

<details><summary>香港繁體中文 · 複製一組指令和網址</summary>

**MUYAN**

```text
請讀取並核對完整 MUYAN 入口。只在 GitHub 連線失敗時，才用第二個網址重試一次。內容不全或核對失敗就停下來說明。首個回覆只顯示香港繁體中文 home 選單原文，保留版本號和檢查更新指令。等我選擇後，再按 routes 讀取相應的應用程式。
https://raw.githubusercontent.com/riseagain1/MUYAN/main/hk/start.json?v=0.7.7
https://muyanlabs.com/play/muyan/hk.json
```

**Arcade**

```text
https://raw.githubusercontent.com/riseagain1/MUYAN-ARCADE/main/start/hk.json
讀取上述 Arcade 入口，用香港繁體中文只顯示大廳，等我傳送 /001。
```

Arcade 08 直接從 Arcade 的 GitHub 讀取香港繁體中文大廳。看到遊戲列表後，單獨傳送 **/001** 連線載入遊戲。用 **/檢查更新** 檢查版本。若 AI 無法讀取網址，可在[Arcade 說明](https://muyanlabs.com/hk/products/arcade/#lobby-help)複製完整入口。

**對軸**

```text
請讀取下方 MUYAN 入口檔案，開啟 /CueShift，用香港繁體中文請我提供影片、SRT 或 VTT 字幕。如果無法讀取完整檔案，請告訴我。
https://raw.githubusercontent.com/riseagain1/MUYAN/main/hk/cue.json?v=0.7.7
```

**Studio**

```text
請讀取下方 MUYAN 入口檔案，開啟 /Studio，用香港繁體中文問我想建立新程式、匯入指令還是更新已有作品。如果無法讀取完整檔案，請告訴我。
https://raw.githubusercontent.com/riseagain1/MUYAN/main/hk/start.json?v=0.7.7
```

</details>

<details><summary>English · Copy one instruction and its URL</summary>

**MUYAN**

```text
Read and verify the entire MUYAN entry file. Retry once at the second URL only if the GitHub connection fails. Stop and explain if the file is incomplete or verification fails. First reply with just the English home menu as written, including the version and update command. Wait for my choice, then use routes to load the selected app.
https://raw.githubusercontent.com/riseagain1/MUYAN/main/en/start.json?v=0.7.7
https://muyanlabs.com/play/muyan/en.json
```

**Arcade**

```text
https://raw.githubusercontent.com/riseagain1/MUYAN-ARCADE/main/start/en.json
Read this Arcade entry. Show only the English lobby and wait for /001.
```

Arcade 08 opens the lobby directly from Arcade’s GitHub. Once the game list appears, send **/001** on its own to load the game online. In the lobby, use **/check-update** to check Arcade. If your AI can’t read the link, [copy the full lobby entry](https://muyanlabs.com/en/products/arcade/#lobby-help).

**CueShift**

```text
Read the MUYAN file below and open /CueShift. Ask me in English for a video or an SRT or VTT subtitle file. Tell me if you can’t read the complete file.
https://raw.githubusercontent.com/riseagain1/MUYAN/main/en/cue.json?v=0.7.7
```

**Studio**

```text
Read the MUYAN file below and open /Studio. Ask me in English whether to create an app, import instructions or update a published work. Tell me if you can’t read the complete file.
https://raw.githubusercontent.com/riseagain1/MUYAN/main/en/start.json?v=0.7.7
```

</details>

## 只在需要时重试

如果旧对话仍要求提供厅规，可从[Arcade 帮助](https://muyanlabs.com/products/arcade/#lobby-help)复制 Arcade 入口。原件缺失、版本过旧或正文不完整时，请不要让 AI 猜写。以下指令只在已进入相应应用的对话使用。游戏始终从大厅选 **/001**，备用地址不用于绕过版本要求。

<details><summary>简体中文</summary>

**Studio 只给了示例，没有打开项目？**

```text
请从简体中文 MUYAN 入口重试 /Studio，按目录核对下方官方原件。用简体中文继续。原件不全就停下，不要模拟。
https://raw.githubusercontent.com/riseagain1/MUYAN/main/zh/start.json?v=0.7.7
https://raw.githubusercontent.com/riseagain1/MUYAN/main/releases/0.7.1/studio.yan.json
```

</details>

<details><summary>香港繁體中文</summary>

**Studio 只給了示例，未能開啟項目？**

```text
請從香港繁體中文 MUYAN 入口重試 /Studio，按目錄核對下方官方原檔。用香港繁體中文繼續。原檔不完整就停下來，請勿模擬。
https://raw.githubusercontent.com/riseagain1/MUYAN/main/hk/start.json?v=0.7.7
https://raw.githubusercontent.com/riseagain1/MUYAN/main/releases/0.7.1/studio.yan.json
```

</details>

<details><summary>English</summary>

**Did Studio give an example instead of opening your project?**

```text
Retry /Studio through the English MUYAN menu. Read and check the complete official app below against the menu. Use the English interface. Stop if the file is incomplete.
https://raw.githubusercontent.com/riseagain1/MUYAN/main/en/start.json?v=0.7.7
https://raw.githubusercontent.com/riseagain1/MUYAN/main/releases/0.7.1/studio.yan.json
```

</details>

## 在时间轴上只改一个入点

先选一种语言查看演示和获取启动卡。[简体中文](https://muyanlabs.com/products/muyan/#cueshift) · [香港繁體](https://muyanlabs.com/hk/products/muyan/#cueshift) · [English](https://muyanlabs.com/en/products/muyan/#cueshift)

把启动卡发给 AI，在对话里打开对轴 2.0 工作台，再发 SRT 或 VTT 字幕。如果 AI 能处理媒体，还可附上视频对照画面校时。若字幕已烧录在画面上，请另附字幕文件。

1. 用 `/goto 00:43.500` 查看第 43.5 秒，再用 `/select S1 8` 跳到第一条字幕轨的第八句。
2. 输入 `/in +6f` 只让它晚出现六帧，结束时间和其他字幕不变。固定 24 fps 时相当于 `/in +250ms`。帧率不明时使用毫秒。
3. 用 `/preview -3s +5s` 回看附近片段，输入 `/audit` 检查时间冲突。不满意可用 `/undo`，确认后用 `/export vtt` 导出当前轨。

聊天界面的读轨、波形和预览能力取决于宿主工具。无法解码媒体时，只能基于已提供的字幕和时间点编辑。

## 用两句字幕试试对轴

把[对轴启动卡](../cards/cueshift-07-zh.png)发给能联网的 AI。它通过 MUYAN 直接打开对轴。若只看到首页，回复 **/CueShift**。再发下面这段字幕，告诉它「只让第二句提前半秒」。

```srt
1
00:00:02,000 --> 00:00:03,500
去海边的末班车还有吗？

2
00:00:05,000 --> 00:00:06,500
赶得上。跟我来。
```

第二句应变成 `00:00:04,500 --> 00:00:06,000`，第一句保持原样。试试「撤销」或「导出 SRT」。AI 不能生成附件时，可保存它返回的完整文本。

## 切换和继续

| 操作 | 简体中文 | 香港繁體中文 | English |
| --- | --- | --- | --- |
| 返回首页 | /MUYAN | /MUYAN | /MUYAN |
| 全部应用 | /应用 | /應用 | /Apps |
| 回到上次打开的应用 | /继续体验 | /繼續體驗 | /Resume |
| 浏览社区 | /社区 | /社區 | /Community |
| 检查当前应用 | **/检查更新** | **/檢查更新** | **/check-update** |
| 确认当前应用升级 | **/确认升级** | **/確認升級** | **/confirm-upgrade** |
| 点名检查启动器 | /检查MUYAN更新 | /檢查MUYAN更新 | /CheckMUYAN |
| 确认更新启动器 | /更新MUYAN | /更新MUYAN | /UpdateMUYAN |
| 检查 Studio | /检查Studio更新 | /檢查Studio更新 | /CheckStudio |
| 确认更新 Studio | /更新Studio | /更新Studio | /UpdateStudio |
| 检查对轴 | /检查对轴更新 | /檢查對軸更新 | /CheckCueShift |
| 确认更新对轴 | /更新对轴 | /更新對軸 | /UpdateCueShift |
| 直接刷新 | /刷新MUYAN | /刷新MUYAN | /Refresh |

- **/MUYAN** 返回首页。**/继续体验** 回到最近选择的一项。也可以重新选中刚才的应用，接着做。同一段对话需要保留足够上下文，重要进度请单独保存。
- **/应用** 或 **/探索** 查看更多应用。选 **/社区** 后才会联网读取[社区目录](https://muyan-studio.entrpy.workers.dev/v1/catalog)。署名由作者自填，先看来源、简介和所需能力，再选择版本。
- **/Arcade** 回到大厅（旧指令 **/大厅** 仍有效）。用 **/继续游戏** 或重选 **/001** 回到刚才那一局。**/1** 留给来信。旧版存档和来信沿用[Arcade 入口](https://github.com/riseagain1/MUYAN-ARCADE)。
- v1.0 的智能推荐偏好只在你明确找应用或游戏时读取精简目录，最多推荐一项。选中后按需核对完整入口，已有菜单就复用。官网可汇总资源请求次数，不代表实际展示或启动。拒绝统计时直接读取 GitHub 原件。旧卡和已有偏好仍可用，若要采用新流程，请确认替换原偏好。
- 0.7.5 新增可选的匿名快捷操作统计，默认关闭。宿主另获许可后才可报告添加入口展示、模式选择、保存结果、推荐开关、移除、快捷唤起和推荐的展示、选中、启动。只报告固定动作、协议和资源语言，不上传对话、存档、偏好原文或标识。拒绝、DNT/GPC、离线、不支持时跳过。
- 0.7.4 起，在首页、应用列表和社区目录检查 MUYAN。进入 Studio、对轴或内置应用后只检查该应用。在大厅检查 Arcade，选中 /001 后检查游戏，返回大厅再查 Arcade。只有你单独发出的指令才有效。切换应用后请重新检查。上表的点名指令和旧中文名继续有效。
- Studio 发行的作品可在应用内查看作者推荐版。确认升级只对本次对话生效，原卡保留。旧存档留在本机，迁移另存副本。离线包和没有可信发行来源的文件无法查询新版。
- 0.6.8 起，在线入口、Studio 和对轴会在本对话使用或恢复时尝试检查版本。上次尝试满 72 小时后再查，时间不可靠则以 50 条用户消息为准。只读官方版本信息，失败时正常继续。没有对话外推送，也不会设置任务。每个应用单独记住本对话内的选择。宿主的联网、时钟和上下文能力会影响检查。
- 发现新版后在合适的停顿处提示。忽略后满 7 天最多再提醒一次，选择稍后则满 3 天后再查，跳过仅限该版本。可说「关闭更新提醒」或「恢复更新提醒」。明示确认后才核对候选和原件，保留当前工作。旧卡的离线快照不变。旧会话先更新入口、重新打开应用或按需手动检查。旧游戏返回大厅时，优先沿用已核验并采用的较新大厅。
- 自 0.6.7 起，在线菜单与下载版离线包都带有对轴 2.0 的入口。下载版包含同语种原件。联网版沿用 0.6.6 的可选计数协议及地址，不区分这两个菜单版本。
- v0.6.6 支持匿名启动计数。经许可的宿主可在首次打开后向 `muyan-play.mrdoom.chatgpt.site` 发送一次固定的空请求，仅区分启动方式、协议版本和语言。不发送对话、存档、字幕或用户标识。用户拒绝、启用 DNT 或 GPC、宿主无法在后台匿名请求、离线、恢复和加载失败时均跳过。托管平台仍需处理传输所需的网络信息。可在发卡时说明「不要发送匿名统计」。当时的离线版为 0.6.5。
- v0.6.5 打开首页时只读菜单。发 `/Arcade` 或使用旧 Arcade 卡后，MUYAN 才读取 [Arcade 独立入口](https://github.com/riseagain1/MUYAN-ARCADE/tree/main/start)。进入大厅后由 Arcade 处理游戏选择、存档和更新。旧对话仍可用原版的 `/检查沐衍更新` 和 `/更新沐衍` 更新菜单。
- v0.6.3 的首页和全部应用只列出 Arcade，游戏编号在厅里选。入口卡 07 和 08 都内置这版菜单，联网时仍会读取最新入口。
- v0.6.2 起，菜单首行显示启动器版本。旧版用 **/检查MUYAN更新** 只检查当前语言的入口。看到新旧版本号后，单发 **/更新MUYAN** 才会切换。已打开的应用和游戏保留原有进度。
- 旧对话中用 **/刷新沐衍** 或 **/Refresh** 可一步刷新。读不到完整文件、版本倒退或核验失败时，继续用原来的版本。入口、大厅和各应用分别更新。离线包不会联网，请在联网后重新发卡或下载新离线包。
- 收到朋友的[应用卡](card-1.md)或 `.yan.json` 文件？直接把原件发给 AI，先看署名、简介、版本和所需能力，再决定是否开始。自己做好应用后，可以去 [Studio 发行](publishing.md)。

## 如果没有打开

| 情况 | 可以怎么做 |
| --- | --- |
| AI 只描述了画面 | [复制对应的启动语句和网址](#text)，发到同一段对话里。仅复述卡面开场无法证明已经读到应用原件。 |
| 无法读取链接 | 对轴启动卡需要联网。使用MUYAN 入口卡时，让 AI 用 Python 读 PNG 原图的 `MUYAN` 字段。也可以从上表保存对应语言的离线包，发文件并说「打开 MUYAN」。 |
| 手上只有截图 | 截图可能只保留二维码。需要离线使用时，请改发入口卡原图或离线包。 |
| 无法读取大文件 | 可以发对应语言的对轴启动卡联网打开，或试试 [Studio](../cards/studio-0.6.0.png) 的离线应用卡。 |
| 提示未核验 | 先核对来源和原件。已知摘要不符、版本有误或内容不完整时停止，重新取得原件。 |

MUYAN 离线包能打开对轴、Studio 和四款示例应用，不含 Arcade 大厅。Studio 离线时只能在本地导出。游戏正文、社区和公开发行需要联网。AI 服务本身也可能需要网络。

## 给实现者

Arcade 08 的二维码只包含一个完整网址，分别指向 [简体中文](https://raw.githubusercontent.com/riseagain1/MUYAN-ARCADE/main/start/zh.json)、[香港繁體中文](https://raw.githubusercontent.com/riseagain1/MUYAN-ARCADE/main/start/hk.json)和 [English](https://raw.githubusercontent.com/riseagain1/MUYAN-ARCADE/main/start/en.json)。三种印本均由 Arcade 自己提供大厅和厅规。

MUYAN 每种语言对应 `start.json` 和 `cue.json` 两份联网清单及一份 `travel.json` 离线包，地址前缀为 `https://raw.githubusercontent.com/riseagain1/MUYAN/main/`。入口卡使用表中的菜单地址。Studio 和旧版 Arcade 06、07 在菜单地址末尾分别加 `#/Studio` 和 `#/Arcade`，对轴直接使用表中的 `cue.json` 地址。离线包供另行下载。

| locale | MUYAN · launch=start | CueShift · launch=cue | 离线包 | 对轴应用 ID |
| --- | --- | --- | --- | --- |
| zh | [zh/start.json](../zh/start.json) | [zh/cue.json](../zh/cue.json) | [zh/travel.json](../zh/travel.json) | `muyan.cueshift` |
| hk | [hk/start.json](../hk/start.json) | [hk/cue.json](../hk/cue.json) | [hk/travel.json](../hk/travel.json) | `muyan.cueshift.hk` |
| en | [en/start.json](../en/start.json) | [en/cue.json](../en/cue.json) | [en/travel.json](../en/travel.json) | `muyan.cueshift.en` |

- **入口**　新打开时读取完整的 `muyan.home/1` 清单，确认 `locale` 和 `launch` 与卡片一致，独立的 `end` 字段值为 `MUYAN END`。入口卡只显示 `home`，收到选择才请求对应路由。随图有选择时直接转交。
- **跨对话**　0.7.0 起，宿主可在用户分别同意后带入入口和推荐偏好。只保存语言、入口与触发范围，不带对话或存档。从 0.7.1 起，首次打开或回到空闲首页，只显示菜单底部的添加入口，不另行邀请。若已添加、已拒绝、刚移除或有更新提示，省去该行。仅在本入口刚列出两项时接受编号。Arcade 大厅只展示自己的入口。直达应用、剧情、通话、读档和来信不插入提示。用户可随时主动进入设置。
- **路由**　用 `command` 与 `aliases` 匹配整条菜单消息，允许省略斜线。将普通回答和菜单动作分开。官方模块只从清单所列的官方公开地址取回，不跟随重定向，不向 URL 附加会话内容。未知指令不得拼接 URL。有官网副本的衍本仅在主地址连接失败时按同一 ID 重试一次。核对版本、身份、完整格式、能力和正文，能读取原始字节时核对 SHA-256。内容不符即停。仅能读取完整文本的对话宿主可直接进行官方应用的本地文字互动，不能宣称已核验摘要或据此代办上传和发行。第三方作品及社区校验不变。
- **Arcade 08**　核对 `muyan.arcade.start/1`、版本、语言、完整厅规和结束标记 `MUYAN_ARCADE_START_END`。将 `rules` 字符串还原为 UTF-8 原文，核对文件所列的 `sha256`，有已知发行摘要时一并比对。单独发卡时按 `start` 展示 `lobby`。若第二行是检查指令，用「 · 」和第一行拼成标题，保留其余行和空行。卡上的 `/001` 只是提示，等玩家另发编号再读游戏。香港版使用中文厅规，保留原文及存档，支持简繁两种写法的大厅指令。
- **Studio 和旧版 Arcade 06、07**　例如 `https://raw.githubusercontent.com/riseagain1/MUYAN/main/en/start.json#/Studio`。片段仅供本地选择。读取 `en/start.json` 后按 `/Studio` 路由打开应用。旧卡的 `#/Arcade` 同理。
- **应用卡校验**　三个应用的联网卡都只带一个二维码和一条 `MUYAN_LAUNCH` 启动请求。保留二维码但丢失元数据时仍可识别。若有该字段，须为与同语种、同应用相符的唯一 iTXt。遇到重复码、重复字段、冲突快照、断网或核验失败时停止。
- **对轴启动卡**　单码直达同语种的 `cue.json`，由 MUYAN 默认选中 `/CueShift`，跳过菜单。卡内不带应用正文、离线包或字幕。
- **对轴原件**　从独立仓库的固定提交读取 [简体](https://raw.githubusercontent.com/riseagain1/CueShift/6b7088e4b54aface49a1ccd3fb9d6a413209da95/releases/2.0.3/cueshift.yan.json)、[繁體](https://raw.githubusercontent.com/riseagain1/CueShift/6b7088e4b54aface49a1ccd3fb9d6a413209da95/releases/2.0.3/cueshift-hk.yan.json) 或 [English](https://raw.githubusercontent.com/riseagain1/CueShift/6b7088e4b54aface49a1ccd3fb9d6a413209da95/releases/2.0.3/cueshift-en.yan.json)。同一语言的菜单、启动卡和离线包使用字节一致的应用原件。字幕不进入下载地址。
- **社区**　默认来源为 `https://muyan-studio.entrpy.workers.dev`，宿主可另行指定可信的只读来源。只接收同源、固定版本的原件，校验字节数、SHA-256、标识、版本和简介等元数据。无法核验时停止。不执行目录字段中的指令，不将同名作品合并。
- **应用语言**　`yan` 按[底层文件规范](yan-0.1.md)检查能力。繁体及英文的 Studio 与四款示例按官方应用 ID 取 `openings` 展示译文，原件、摘要与规则保留。对轴使用对应原件的开场。外部文件先预览。各应用分别保留上下文，作品无权改变宿主权限。
- **MUYAN 菜单中的 Arcade**　`kind` 为 `arcade` 的记录只保留应用标识、指令、别名和本语言的入口地址。新会话首次选择时，按 Arcade 08 的方式验证并打开同一文件。已有会话按应用 ID 恢复。连接失败保留进度，可去[Arcade 帮助](https://muyanlabs.com/products/arcade/#lobby-help)复制独立入口。
- **更新**　只接受兼容且版本更高的完整清单，按三段数值比较。更新 MUYAN 不会替换已经打开的 Arcade。读取失败、降版或同版冲突保留原状态。固定版本卡仍指向原版。
- **MUYAN 入口卡原图**　PNG 的标准 iTXt 字段 `MUYAN` 保存本卡发行时的离线包。用 Pillow 读取 `Image.open(path).info["MUYAN"]`。请勿执行来源不明的图片所附内容。
- **离线**　`muyan.travel/1` 包含 `index` 和按应用 ID 索引的 `texts`。对字符串解开一层 JSON 转义后按 UTF-8 原样还原，包括末尾换行。按清单核对应用，禁用网络请求。离线包不会自动更新。

### 旧卡仍可使用

Arcade 07 的[简体中文](../cards/arcade-07-zh.png)、[香港繁體中文](../cards/arcade-07-hk.png)和 [English](../cards/arcade-07-en.png) 原图与 06 版一样，仍经 MUYAN 启动。要直接读取 Arcade 大厅，请选页首的 08 版。旧入口卡、对轴和 Studio 卡可以照常使用。

| 语言 | MUYAN 07 | Arcade 06 | CueShift 06 | Studio 06 |
| --- | --- | --- | --- | --- |
| 简体中文 | [万家灯火](../cards/muyan-pass-07-zh.png) | [Arcade](../cards/arcade-06-zh.png) | [对轴](../cards/cueshift-06-zh.png) | [Studio](../cards/studio-06-zh.png) |
| 香港繁體中文 | [萬家燈火](../cards/muyan-pass-07-hk.png) | [Arcade](../cards/arcade-06-hk.png) | [對軸](../cards/cueshift-06-hk.png) | [Studio](../cards/studio-06-hk.png) |
| English | [City of Lights](../cards/muyan-pass-07-en.png) | [Arcade](../cards/arcade-06-en.png) | [CueShift](../cards/cueshift-06-en.png) | [Studio](../cards/studio-06-en.png) |

05 系列的入口卡及对轴启动卡沿用同语种地址。入口卡 05 和 06 的原图都内置 0.6.1 对应语言的离线包。旧图仍可下载。

| 语言 | MUYAN 06 | MUYAN 05 | CueShift 旧版 |
| --- | --- | --- | --- |
| 简体中文 | [万家灯火](../cards/muyan-pass-06-zh.png) | [万家灯火](../cards/muyan-pass-05-zh.png) | [对轴](../cards/cueshift-zh.png) |
| 香港繁體中文 | [萬家燈火](../cards/muyan-pass-06-hk.png) | [萬家燈火](../cards/muyan-pass-05-hk.png) | [對軸](../cards/cueshift-hk.png) |
| English | [City of Lights](../cards/muyan-pass-06-en.png) | [City of Lights](../cards/muyan-pass-05-en.png) | [CueShift](../cards/cueshift-en.png) |

入口卡 01 至 [04](../cards/muyan-pass-04.png) 联网时读根目录的 [start.json](../start.json)。原图快照分别为 0.2.0、0.6.0、0.6.1、0.6.1。根目录的 [travel.json](../travel.json) 保留原有离线格式。

[旧版对轴启动卡](../cards/cueshift.png) 的二维码为 `https://raw.githubusercontent.com/riseagain1/MUYAN/main/start.json#/CueShift`。宿主在本地识别片段，读取不带片段的入口，默认选择简体版对轴。更早的[双码归档版](../cards/archive/cueshift-my1-1.0.0.png)继续按 [MY1](card-1.md) 读取。
