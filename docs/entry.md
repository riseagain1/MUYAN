# 沐衍 · 打开第一个应用

想先看菜单，选 MUYAN 入口卡 07《万家灯火》。要进游戏厅、调字幕或做应用，选对应的应用卡 06。每张卡都有三种语言，应用卡需要联网。

| 语言 | MUYAN 入口卡 07 | 游戏厅 | 字幕 | 制卡 | 离线使用 |
| --- | --- | --- | --- | --- | --- |
| 简体中文 | [万家灯火](https://raw.githubusercontent.com/riseagain1/MUYAN/main/cards/muyan-pass-07-zh.png) | [Arcade](https://raw.githubusercontent.com/riseagain1/MUYAN/main/cards/arcade-06-zh.png) | [对轴](https://raw.githubusercontent.com/riseagain1/MUYAN/main/cards/cueshift-06-zh.png) | [Studio](https://raw.githubusercontent.com/riseagain1/MUYAN/main/cards/studio-06-zh.png) | [离线包](https://raw.githubusercontent.com/riseagain1/MUYAN/main/zh/travel.json) |
| 香港繁體中文 | [萬家燈火](https://raw.githubusercontent.com/riseagain1/MUYAN/main/cards/muyan-pass-07-hk.png) | [Arcade](https://raw.githubusercontent.com/riseagain1/MUYAN/main/cards/arcade-06-hk.png) | [對軸](https://raw.githubusercontent.com/riseagain1/MUYAN/main/cards/cueshift-06-hk.png) | [Studio](https://raw.githubusercontent.com/riseagain1/MUYAN/main/cards/studio-06-hk.png) | [離線套件](https://raw.githubusercontent.com/riseagain1/MUYAN/main/hk/travel.json) |
| English | [City of Lights](https://raw.githubusercontent.com/riseagain1/MUYAN/main/cards/muyan-pass-07-en.png) | [Arcade](https://raw.githubusercontent.com/riseagain1/MUYAN/main/cards/arcade-06-en.png) | [CueShift](https://raw.githubusercontent.com/riseagain1/MUYAN/main/cards/cueshift-06-en.png) | [Studio](https://raw.githubusercontent.com/riseagain1/MUYAN/main/cards/studio-06-en.png) | [Offline bundle](https://raw.githubusercontent.com/riseagain1/MUYAN/main/en/travel.json) |

保存 **PNG 原图**，把完整大图发到能读二维码、能访问公开文件的 AI 对话里。请勿裁掉顶部文字或右下角的二维码。入口卡打开后，回复应用名。应用卡如果停在 MUYAN 菜单，直接发对应指令。想换语言，告诉 AI 就行。传外语字幕不会改变菜单语言。

| 打开 | 可以先试什么 |
| --- | --- |
| **/Arcade** | 打开游戏厅。看到大厅里的游戏列表后，再单发 **/001** 接听《异时来电》。只看到卡面上的一句预告，还不能确认游戏已加载。 |
| **/Studio** | 在做项目的对话里，选一个应用，试用、修改，再做成卡。[从创作到分享](studio.md) |
| **/对轴** · **/對軸** · **/CueShift** | 发一份 SRT，告诉它「第 3 到 8 句提前半秒」。可以撤销、校正整段漂移，导出 SRT 或 WebVTT。 |

<a id="text"></a>

## 读不出图片时，改发文字

AI 不支持读图、找不到二维码或只描述了画面时，去官网[入口卡帮助](https://muyanlabs.com/products/muyan/#pass-help)或[应用卡选单](https://muyanlabs.com/products/muyan/#launcher)。在入口卡帮助处点「复制启动语句」。要直达应用，先选好卡片，展开它的文字提示，再复制。也可以在下面展开对应语言，复制一整组文字和网址，发到同一段对话里。

AI 仍需能访问公开链接。如果它不能联网，下载上表中的同语种离线包，把文件和 **/Studio** 或 **/CueShift** 一起发给能读附件的 AI。Arcade 需要联网。

<details><summary>简体中文 · 复制一组文字和网址</summary>

**MUYAN**

```text
请读取下方 MUYAN 入口文件，用简体中文显示应用菜单，等我选择。如果无法读取完整文件，请告诉我。
https://raw.githubusercontent.com/riseagain1/MUYAN/main/zh/start.json
```

**Arcade**

```text
请读取下方 MUYAN 入口文件，按 /Arcade 加载游戏厅，用简体中文只显示大厅，等我发 /001。如果无法读取完整文件，请告诉我。
https://raw.githubusercontent.com/riseagain1/MUYAN/main/zh/start.json
```

**对轴**

```text
请读取下方 MUYAN 入口文件，打开 /CueShift，用简体中文向我要 SRT 文件或字幕原文。如果无法读取完整文件，请告诉我。
https://raw.githubusercontent.com/riseagain1/MUYAN/main/zh/cue.json
```

**Studio**

```text
请读取下方 MUYAN 入口文件，打开 /Studio，用简体中文问我想把哪个项目做成应用。如果无法读取完整文件，请告诉我。
https://raw.githubusercontent.com/riseagain1/MUYAN/main/zh/start.json
```

</details>

<details><summary>香港繁體中文 · 複製一組指令和網址</summary>

**MUYAN**

```text
請讀取下方 MUYAN 入口檔案，用香港繁體中文顯示應用程式選單，等我選擇。如果無法讀取完整檔案，請告訴我。
https://raw.githubusercontent.com/riseagain1/MUYAN/main/hk/start.json
```

**Arcade**

```text
請讀取下方 MUYAN 入口檔案，按 /Arcade 載入遊戲廳，用香港繁體中文只顯示大廳，等我傳送 /001。如果無法讀取完整檔案，請告訴我。
https://raw.githubusercontent.com/riseagain1/MUYAN/main/hk/start.json
```

**對軸**

```text
請讀取下方 MUYAN 入口檔案，開啟 /CueShift，用香港繁體中文請我提供 SRT 檔案或字幕原文。如果無法讀取完整檔案，請告訴我。
https://raw.githubusercontent.com/riseagain1/MUYAN/main/hk/cue.json
```

**Studio**

```text
請讀取下方 MUYAN 入口檔案，開啟 /Studio，用香港繁體中文問我想把哪個項目製成應用程式。如果無法讀取完整檔案，請告訴我。
https://raw.githubusercontent.com/riseagain1/MUYAN/main/hk/start.json
```

</details>

<details><summary>English · Copy one instruction and its URL</summary>

**MUYAN**

```text
Read the MUYAN file below. Show the app menu in English and wait for my choice. Tell me if you can’t read the complete file.
https://raw.githubusercontent.com/riseagain1/MUYAN/main/en/start.json
```

**Arcade**

```text
Read the MUYAN file below and open /Arcade. Show only the lobby in English and wait for me to send /001. Tell me if you can’t read the complete file.
https://raw.githubusercontent.com/riseagain1/MUYAN/main/en/start.json
```

**CueShift**

```text
Read the MUYAN file below and open /CueShift. Ask me in English for an SRT file or the subtitle text. Tell me if you can’t read the complete file.
https://raw.githubusercontent.com/riseagain1/MUYAN/main/en/cue.json
```

**Studio**

```text
Read the MUYAN file below and open /Studio. Ask me in English which project I want to turn into an app. Tell me if you can’t read the complete file.
https://raw.githubusercontent.com/riseagain1/MUYAN/main/en/start.json
```

</details>

## 只在需要时重试

如果 AI 提醒无法核对文件摘要，等它说明读取状态再决定是否试读。原件缺失、版本过旧或正文不完整时，请不要让它猜写。以下指令只在已进入相应应用的对话使用。游戏始终从大厅选 **/001**，备用地址不用于绕过版本要求。

<details><summary>简体中文</summary>

**进入大厅后，/001 提示版本太旧？**

```text
请留在 Arcade，按厅规重试 /001，读取下方官方原件。核对版本和完整正文后用简体中文开局，读不到就留在大厅。
https://raw.githubusercontent.com/riseagain1/otherline/gh-pages/update/latest.txt
https://riseagain1.github.io/otherline/update/v22.1.txt
```

**Studio 只给了示例，没有打开项目？**

```text
请从简体中文 MUYAN 入口重试 /Studio，按目录核对下方官方原件。用简体中文继续。原件不全就停下，不要模拟。
https://raw.githubusercontent.com/riseagain1/MUYAN/main/zh/start.json
https://raw.githubusercontent.com/riseagain1/MUYAN/main/releases/0.6.0/studio.yan.json
```

</details>

<details><summary>香港繁體中文</summary>

**進入大廳後，/001 提示版本太舊？**

```text
請留在 Arcade，按廳規重試 /001，讀取下方官方原檔。核對版本和完整正文後用香港繁體中文開局，讀不到就留在大廳。
https://raw.githubusercontent.com/riseagain1/otherline/gh-pages/update/latest.txt
https://riseagain1.github.io/otherline/update/v22.1.txt
```

**Studio 只給了示例，未能開啟項目？**

```text
請從香港繁體中文 MUYAN 入口重試 /Studio，按目錄核對下方官方原檔。用香港繁體中文繼續。原檔不完整就停下來，請勿模擬。
https://raw.githubusercontent.com/riseagain1/MUYAN/main/hk/start.json
https://raw.githubusercontent.com/riseagain1/MUYAN/main/releases/0.6.0/studio.yan.json
```

</details>

<details><summary>English</summary>

**Does /001 report an old version in the lobby?**

```text
Retry /001 from the Arcade lobby using the official files below. Check the required version and full text before starting in English. Stay in the lobby if incomplete.
https://raw.githubusercontent.com/riseagain1/otherline/gh-pages/update/en/latest.txt
https://riseagain1.github.io/otherline/update/en/v22.1.txt
```

**Did Studio give an example instead of opening your project?**

```text
Retry /Studio through the English MUYAN menu. Read and check the complete official app below against the menu. Use the English interface. Stop if the file is incomplete.
https://raw.githubusercontent.com/riseagain1/MUYAN/main/en/start.json
https://raw.githubusercontent.com/riseagain1/MUYAN/main/releases/0.6.0/studio.yan.json
```

</details>

## 用两句字幕试试对轴

把[对轴启动卡](../cards/cueshift-06-zh.png)发给能联网的 AI。它通过 MUYAN 直接打开对轴。若只看到首页，回复 **/CueShift**。再发下面这段字幕，告诉它「只让第二句提前半秒」。

```srt
1
00:00:02,000 --> 00:00:03,500
去海边的末班车还有吗？

2
00:00:05,000 --> 00:00:06,500
赶得上。跟我来。
```

第二句应变成 `00:00:04,500 --> 00:00:06,000`，第一句保持原样。试试「撤销」或「导出 SRT」。AI 不能生成附件时，可保存它返回的完整文本。处理长文件也可用[对轴网页工具](https://muyanlabs.com/products/muyan/#cueshift)。

## 切换和继续

| 操作 | 简体中文 | 香港繁體中文 | English |
| --- | --- | --- | --- |
| 返回首页 | /沐衍 | /沐衍 | /MUYAN |
| 全部应用 | /应用 | /應用 | /Apps |
| 回到上次打开的应用 | /继续体验 | /繼續體驗 | /Resume |
| 浏览社区 | /社区 | /社區 | /Community |
| 检查启动器版本 | /检查沐衍更新 | /檢查沐衍更新 | /CheckMUYAN |
| 确认更新启动器 | /更新沐衍 | /更新沐衍 | /UpdateMUYAN |
| 旧版直接刷新 | /刷新沐衍 | /刷新沐衍 | /Refresh |

- **/沐衍** 返回首页。**/继续体验** 回到最近选择的一项。也可以重新选中刚才的应用，接着做。同一段对话需要保留足够上下文，重要进度请单独保存。
- **/应用** 或 **/探索** 查看更多应用。选 **/社区** 后才会联网读取[社区目录](https://muyan-studio.entrpy.workers.dev/v1/catalog)。署名由作者自填，先看来源、简介和所需能力，再选择版本。
- **/大厅** 回到 Arcade。用 **/继续游戏** 或重选 **/001** 回到刚才那一局。**/1** 留给来信。旧版存档和来信沿用[游戏厅入口](https://github.com/riseagain1/MUYAN-ARCADE)。
- v0.6.3 的首页和全部应用只列出游戏厅，游戏编号在厅里选。入口卡 07 内置这版菜单，联网时仍会读取最新入口。
- v0.6.2 起，菜单首行显示启动器版本。**/检查沐衍更新** 只检查当前语言的入口。看到新旧版本号后，单发 **/更新沐衍** 才会切换。已打开的应用和游戏保留原有进度。
- 旧对话中用 **/刷新沐衍** 或 **/Refresh** 可一步刷新。读不到完整文件、版本倒退或核验失败时，继续用原来的版本。入口、大厅和各应用分别更新。离线包不会联网，请在联网后重新发卡或下载新离线包。
- 收到朋友的[应用卡](card-1.md)或 `.yan.json` 文件？直接把原件发给 AI，先看署名、简介、版本和所需能力，再决定是否开始。自己做好应用后，可以去 [Studio 发行](publishing.md)。

## 如果没有打开

| 情况 | 可以怎么做 |
| --- | --- |
| AI 只描述了画面 | [复制对应的启动语句和网址](#text)，发到同一段对话里。仅复述卡面开场无法证明已经读到应用原件。 |
| 无法读取链接 | 对轴启动卡需要联网。使用沐衍入口卡时，让 AI 用 Python 读 PNG 原图的 `MUYAN` 字段。也可以从上表保存对应语言的离线包，发文件并说「打开沐衍」。 |
| 手上只有截图 | 截图可能只保留二维码。需要离线使用时，请改发入口卡原图或离线包。 |
| 无法读取大文件 | 可以发对应语言的对轴启动卡联网打开，或试试 [Studio](../cards/studio-0.6.0.png) 的离线应用卡。 |
| 提示未核验 | 先核对来源和原件。已知摘要不符、版本有误或内容不完整时停止，重新取得原件。 |

离线包能打开对轴、Studio 和四款示例应用。Studio 离线时只能在本地导出。Arcade、社区和公开发行需要联网。AI 服务本身也可能需要网络。

## 给实现者

每种语言对应 `start.json` 和 `cue.json` 两份联网清单及一份 `travel.json` 离线包。二维码使用固定前缀 `https://raw.githubusercontent.com/riseagain1/MUYAN/main/`。入口卡使用表中的菜单地址。Arcade 和 Studio 在菜单地址末尾分别加 `#/Arcade` 和 `#/Studio`，对轴直接使用表中的 `cue.json` 地址。仅接受这些完整码值，离线包供另行下载。

| locale | MUYAN · launch=start | CueShift · launch=cue | 离线包 | 对轴应用 ID |
| --- | --- | --- | --- | --- |
| zh | [zh/start.json](../zh/start.json) | [zh/cue.json](../zh/cue.json) | [zh/travel.json](../zh/travel.json) | `muyan.cueshift` |
| hk | [hk/start.json](../hk/start.json) | [hk/cue.json](../hk/cue.json) | [hk/travel.json](../hk/travel.json) | `muyan.cueshift.hk` |
| en | [en/start.json](../en/start.json) | [en/cue.json](../en/cue.json) | [en/travel.json](../en/travel.json) | `muyan.cueshift.en` |

- **入口**　新打开时读取完整的 `muyan.home/1` 清单，确认 `locale` 和 `launch` 与卡片一致，独立的 `end` 字段值为 `MUYAN END`。入口卡只显示 `home`，收到选择才请求对应路由。随图有选择时直接转交。
- **路由**　用 `command` 与 `aliases` 匹配整条菜单消息，允许省略斜线。将普通回答和菜单动作分开。官方模块只从清单所列的官方公开地址取回，不跟随重定向，不向 URL 附加会话内容。未知指令不得拼接 URL。对原件计算 SHA-256，核对身份与版本。摘要只用于比对内容。
- **Arcade 和 Studio 启动卡**　例如 `https://raw.githubusercontent.com/riseagain1/MUYAN/main/en/start.json#/Studio`。片段仅供本地选择。读取 `en/start.json` 后按 `/Studio` 路由打开应用。若 AI 的网页工具会丢弃片段，使用上面的文字指令，单独写清应用名。两种卡都没有离线快照。
- **应用卡校验**　三个应用的联网卡都只带一个二维码和一条 `MUYAN_LAUNCH` 启动请求。保留二维码但丢失元数据时仍可识别。若有该字段，须为与同语种、同应用相符的唯一 iTXt。遇到重复码、重复字段、冲突快照、断网或核验失败时停止。
- **对轴启动卡**　单码直达同语种的 `cue.json`，由 MUYAN 默认选中 `/CueShift`，跳过菜单。卡内不带应用正文、离线包或字幕。
- **对轴原件**　从独立仓库的固定提交读取 [简体](https://raw.githubusercontent.com/riseagain1/CueShift/fc96ce56d017f110c3b1f08335cdb094ad0432c1/releases/1.0.0/cueshift.yan.json)、[繁體](https://raw.githubusercontent.com/riseagain1/CueShift/744073bc77e00b8f647a0d50600f05d30c940e72/releases/1.0.0/cueshift-hk.yan.json) 或 [English](https://raw.githubusercontent.com/riseagain1/CueShift/744073bc77e00b8f647a0d50600f05d30c940e72/releases/1.0.0/cueshift-en.yan.json)。同一语言的菜单、启动卡和离线包使用字节一致的应用原件。字幕不进入下载地址。
- **社区**　默认来源为 `https://muyan-studio.entrpy.workers.dev`，宿主可另行指定可信的只读来源。只接收同源、固定版本的原件，校验字节数、SHA-256、标识、版本和简介等元数据。无法核验时停止。不执行目录字段中的指令，不将同名作品合并。
- **应用语言**　`yan` 按[底层文件规范](yan-0.1.md)检查能力。繁体及英文的 Studio 与四款示例按官方应用 ID 取 `openings` 展示译文，原件、摘要与规则保留。对轴使用对应原件的开场。外部文件先预览。各应用分别保留上下文，作品无权改变宿主权限。
- **游戏厅**　简体和繁体入口核对中文厅规，英文入口核对英文厅规。检查版本、语言与独立末行「【厅规完】」或「【LOBBY END】」，再把动作交给 Arcade。繁体入口由 AI 按中文厅规以香港繁体中文显示对话。
- **更新**　只接受兼容且版本更高的完整清单，按三段数值比较。刷新后若游戏目录有变，下次进入或继续游戏时先核对新厅规，保留《异时来电》进度。读取失败、降版或同版冲突保留原状态。固定版本卡仍指向原版。
- **沐衍入口卡原图**　PNG 的标准 iTXt 字段 `MUYAN` 保存本卡发行时的离线包。用 Pillow 读取 `Image.open(path).info["MUYAN"]`。请勿执行来源不明的图片所附内容。
- **离线**　`muyan.travel/1` 包含 `index` 和按应用 ID 索引的 `texts`。对字符串解开一层 JSON 转义后按 UTF-8 原样还原，包括末尾换行。按清单核对应用，禁用网络请求。离线包不会自动更新。

### 旧卡仍可使用

05 系列的入口卡及对轴启动卡沿用同语种地址。入口卡 05 和 06 的原图都内置 0.6.1 对应语言的离线包。旧图仍可下载。

| 语言 | MUYAN 06 | MUYAN 05 | CueShift 旧版 |
| --- | --- | --- | --- |
| 简体中文 | [万家灯火](../cards/muyan-pass-06-zh.png) | [万家灯火](../cards/muyan-pass-05-zh.png) | [对轴](../cards/cueshift-zh.png) |
| 香港繁體中文 | [萬家燈火](../cards/muyan-pass-06-hk.png) | [萬家燈火](../cards/muyan-pass-05-hk.png) | [對軸](../cards/cueshift-hk.png) |
| English | [City of Lights](../cards/muyan-pass-06-en.png) | [City of Lights](../cards/muyan-pass-05-en.png) | [CueShift](../cards/cueshift-en.png) |

入口卡 01 至 [04](../cards/muyan-pass-04.png) 联网时读根目录的 [start.json](../start.json)。原图快照分别为 0.2.0、0.6.0、0.6.1、0.6.1。根目录的 [travel.json](../travel.json) 保留原有离线格式。

[旧版对轴启动卡](../cards/cueshift.png) 的二维码为 `https://raw.githubusercontent.com/riseagain1/MUYAN/main/start.json#/CueShift`。宿主在本地识别片段，读取不带片段的入口，默认选择简体版对轴。更早的[双码归档版](../cards/archive/cueshift-my1-1.0.0.png)继续按 [MY1](card-1.md) 读取。
