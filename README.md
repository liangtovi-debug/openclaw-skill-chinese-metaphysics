# 中国五术 · OpenClaw Skill

这是 Windows 上「中国五术」Skill（`chinese-metaphysics`）的独立发布版。可以用它读懂五术典籍里的词、核对历法口径，也可以把已有的命盘或卦图交给它逐项讲解。讲解无需额外的 API 密钥，盘卦与星历由使用者提供。

## 五术内容

| 门类 | 从这里读起 |
| --- | --- |
| [山](references/shan.md) | 导引、吐纳和静坐，以及这些词所处的修养传统 |
| [医](references/yi.md) | 传统医籍如何谈四诊、辨证、本草和针灸 |
| [命](references/methods.md) | 四柱八字、紫微斗数、传统星命的读盘入口 |
| [相](references/xiang.md) | 阳宅与阴宅、形势与理气、人相和姓名民俗 |
| [卜与相关术数](references/methods.md) | 周易卦爻辞、纳甲六爻、梅花易数，以及奇门、大六壬和太乙 |

遇到日期或换日分歧，查[历法基础](references/calendar.md)。想看一张盘怎样读，先看[八字、紫微与六爻的三个例子](references/examples.md)。核对原书、版本和馆藏资料，可从[出处索引](references/sources.md)进入。

## 安装

在 CLI 中进入你想安装到的 Agent 工作区，再按 [OpenClaw Skills 文档](https://docs.openclaw.ai/cli/skills)执行：

```sh
openclaw skills install git:liangtovi-debug/openclaw-skill-chinese-metaphysics@main
openclaw skills info chinese-metaphysics
```

也可以先克隆或下载仓库，再用 `openclaw skills install ./openclaw-skill-chinese-metaphysics` 安装本地目录。若已经装了同名 Skill，先对照并备份旧版，不必强制覆盖。安装后在新会话中输入 `/skill chinese-metaphysics` 指定使用。

## 可以这样问

- 「马王堆《导引图》能让我们看到什么？哪些是后人对图像的解释？」
- 「《黄帝内经》和《本草纲目》各适合查哪一类问题？」
- 「古书谈阳宅时，形势和理气分别在看什么？」
- 「月柱为什么不能直接按农历月份来定？」
- 「请解释我提供的奇门盘，先把能确认的盘面信息列清楚。」
- 「按周易卦辞解释我给出的本卦和变卦，不作确定预测。」

内容用于传统文化学习与文本讨论。医类条目介绍术语与医学史，个人诊疗请咨询合格医务人员。

许可证：[MIT](LICENSE)。
