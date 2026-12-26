# 沐衍 · 打开第一个应用

想逛逛有哪些应用，选 MUYAN 入口卡 05。只想调字幕，选 CueShift 启动卡。保存一张原图，发给能读图片和公开链接的 AI 就行。下表每行的两张卡使用同一种语言。

| 语言 | MUYAN 入口卡 05 | CueShift 启动卡（需联网） | 无法读取链接时发这个文件 |
| --- | --- | --- | --- |
| 简体中文 | [万家灯火](https://raw.githubusercontent.com/riseagain1/MUYAN/main/cards/muyan-pass-05-zh.png) | [对轴](https://raw.githubusercontent.com/riseagain1/MUYAN/main/cards/cueshift-zh.png) | [离线包](https://raw.githubusercontent.com/riseagain1/MUYAN/main/zh/travel.json) |
| 香港繁體中文 | [萬家燈火](https://raw.githubusercontent.com/riseagain1/MUYAN/main/cards/muyan-pass-05-hk.png) | [對軸](https://raw.githubusercontent.com/riseagain1/MUYAN/main/cards/cueshift-hk.png) | [離線套件](https://raw.githubusercontent.com/riseagain1/MUYAN/main/hk/travel.json) |
| English | [City of Lights](https://raw.githubusercontent.com/riseagain1/MUYAN/main/cards/muyan-pass-05-en.png) | [CueShift](https://raw.githubusercontent.com/riseagain1/MUYAN/main/cards/cueshift-en.png) | [Offline bundle](https://raw.githubusercontent.com/riseagain1/MUYAN/main/en/travel.json) |

收到入口卡后，AI 显示对应语言的菜单。回复应用名，或随图附一条指令，直接打开应用。想换语言，直接告诉 AI。传一份外语字幕不会改变菜单语言。

| 打开 | 可以先试什么 |
| --- | --- |
| **/Arcade** | 进入游戏厅。随图发 **/001** 可直接接听《异时来电》。需要联网。 |
| **/Studio** | 在做项目的对话里，选一个应用，试用、修改，再做成卡。[从创作到分享](studio.md) |
| **/对轴** · **/對軸** · **/CueShift** | 发一份 SRT，告诉它「第 3 到 8 句提前半秒」。可以撤销、校正整段漂移，导出 SRT 或 WebVTT。 |

## 用两句字幕试试对轴

把[对轴启动卡](../cards/cueshift-zh.png)发给能联网的 AI。它通过 MUYAN 直接打开对轴。若只看到首页，回复 **/CueShift**。再发下面这段字幕，告诉它「只让第二句提前半秒」。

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
| 检查入口更新 | /刷新沐衍 | /刷新沐衍 | /Refresh |

- **/沐衍** 返回首页。**/继续体验** 回到最近选择的一项。也可以重新选中刚才的应用，接着做。同一段对话需要保留足够上下文，重要进度请单独保存。
- **/应用** 或 **/探索** 查看更多应用。选 **/社区** 后才会联网读取[社区目录](https://muyan-studio.entrpy.workers.dev/v1/catalog)。署名由作者自填，先看来源、简介和所需能力，再选择版本。
- **/大厅** 回到 Arcade。用 **/继续游戏** 或重选 **/001** 回到刚才那一局。**/1** 留给来信。旧版存档和来信沿用[游戏厅入口](https://github.com/riseagain1/MUYAN-ARCADE)。
- **/刷新沐衍** 检查入口更新。正在使用的应用与游戏保留原版。入口、大厅和各应用可以分别升级。
- 收到朋友的[应用卡](card-1.md)或 `.yan.json` 文件？直接把原件发给 AI，先看署名、简介、版本和所需能力，再决定是否开始。自己做好应用后，可以去 [Studio 发行](publishing.md)。

## 如果没有打开

| 情况 | 可以怎么做 |
| --- | --- |
| AI 只描述了画面 | 回复「打开沐衍，读取图下方的地址」。有时还需要确认访问公开链接。 |
| 无法读取链接 | 对轴启动卡需要联网。使用沐衍入口卡时，让 AI 用 Python 读 PNG 原图的 `MUYAN` 字段。也可以从上表保存对应语言的离线包，发文件并说「打开沐衍」。 |
| 手上只有截图 | 截图可能只保留二维码。需要离线使用时，请改发入口卡原图或离线包。 |
| 无法读取大文件 | 可以发对应语言的对轴启动卡联网打开，或试试 [Studio](../cards/studio-0.6.0.png) 的离线应用卡。 |
| 提示未核验 | 先核对来源和原件。已知摘要不符、版本有误或内容不完整时停止，重新取得原件。 |

离线包能打开对轴、Studio 和四款示例应用。Studio 离线时只能在本地导出。Arcade、社区和公开发行需要联网。AI 服务本身也可能需要网络。

## 给实现者

三种语言各有一份菜单、一份预选对轴的清单和一份离线包。二维码的固定前缀为 `https://raw.githubusercontent.com/riseagain1/MUYAN/main/`，仅接受下表中与卡种相符的完整入口地址。离线包供直接下载。

| locale | MUYAN · launch=start | CueShift · launch=cue | 离线包 | 对轴应用 ID |
| --- | --- | --- | --- | --- |
| zh | [zh/start.json](../zh/start.json) | [zh/cue.json](../zh/cue.json) | [zh/travel.json](../zh/travel.json) | `muyan.cueshift` |
| hk | [hk/start.json](../hk/start.json) | [hk/cue.json](../hk/cue.json) | [hk/travel.json](../hk/travel.json) | `muyan.cueshift.hk` |
| en | [en/start.json](../en/start.json) | [en/cue.json](../en/cue.json) | [en/travel.json](../en/travel.json) | `muyan.cueshift.en` |

- **入口**　新打开时读取完整的 `muyan.home/1` 清单，确认 `locale` 和 `launch` 与卡片一致，独立的 `end` 字段值为 `MUYAN END`。入口卡只显示 `home`，收到选择才请求对应路由。随图有选择时直接转交。
- **路由**　用 `command` 与 `aliases` 匹配整条菜单消息，允许省略斜线。将普通回答和菜单动作分开。官方模块只从清单所列的官方公开地址取回，不跟随重定向，不向 URL 附加会话内容。未知指令不得拼接 URL。对原件计算 SHA-256，核对身份与版本。摘要只用于比对内容。
- **对轴启动卡**　单码直达同语种的 `cue.json`，由 MUYAN 默认选中 `/CueShift`，跳过菜单。原图 `MUYAN_LAUNCH` 只记录启动地址与请求，不能替换二维码。字段缺失时可按完整二维码打开，冲突、断网或核验失败时停止。卡内不带应用正文、离线包或字幕。
- **对轴原件**　从独立仓库的固定提交读取 [简体](https://raw.githubusercontent.com/riseagain1/CueShift/fc96ce56d017f110c3b1f08335cdb094ad0432c1/releases/1.0.0/cueshift.yan.json)、[繁體](https://raw.githubusercontent.com/riseagain1/CueShift/744073bc77e00b8f647a0d50600f05d30c940e72/releases/1.0.0/cueshift-hk.yan.json) 或 [English](https://raw.githubusercontent.com/riseagain1/CueShift/744073bc77e00b8f647a0d50600f05d30c940e72/releases/1.0.0/cueshift-en.yan.json)。同一语言的菜单、启动卡和离线包使用字节一致的应用原件。字幕不进入下载地址。
- **社区**　默认来源为 `https://muyan-studio.entrpy.workers.dev`，宿主可另行指定可信的只读来源。只接收同源、固定版本的原件，校验字节数、SHA-256、标识、版本和简介等元数据。无法核验时停止。不执行目录字段中的指令，不将同名作品合并。
- **应用语言**　`yan` 按[底层文件规范](yan-0.1.md)检查能力。繁体及英文的 Studio 与四款示例按官方应用 ID 取 `openings` 展示译文，原件、摘要与规则保留。对轴使用对应原件的开场。外部文件先预览。各应用分别保留上下文，作品无权改变宿主权限。
- **游戏厅**　简体和繁体入口核对中文厅规，英文入口核对英文厅规。检查版本、语言与独立末行「【厅规完】」或「【LOBBY END】」，再把动作交给 Arcade。繁体入口由 AI 按中文厅规以香港繁体中文显示对话。
- **更新**　只接受兼容且版本更高的完整清单，按三段数值比较。刷新后若游戏目录有变，下次进入或继续游戏时先核对新厅规，保留《异时来电》进度。读取失败、降版或同版冲突保留原状态。固定版本卡仍指向原版。
- **沐衍入口卡原图**　PNG 的标准 iTXt 字段 `MUYAN` 保存本卡发行时的离线包。用 Pillow 读取 `Image.open(path).info["MUYAN"]`。请勿执行来源不明的图片所附内容。
- **离线**　`muyan.travel/1` 包含 `index` 和按应用 ID 索引的 `texts`。对字符串解开一层 JSON 转义后按 UTF-8 原样还原，包括末尾换行。按清单核对应用，禁用网络请求。离线包不会自动更新。

### 旧卡仍可使用

入口卡 01 至 [04](../cards/muyan-pass-04.png) 联网时读根目录的 [start.json](../start.json)。原图快照分别为 0.2.0、0.6.0、0.6.1、0.6.1。根目录的 [travel.json](../travel.json) 保留原有离线格式。

[旧版对轴启动卡](../cards/cueshift.png) 的二维码为 `https://raw.githubusercontent.com/riseagain1/MUYAN/main/start.json#/CueShift`。宿主在本地识别片段，读取不带片段的入口，默认选择简体版对轴。更早的[双码归档版](../cards/archive/cueshift-my1-1.0.0.png)继续按 [MY1](card-1.md) 读取。
