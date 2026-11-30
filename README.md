# 中国五术 · OpenClaw Skill

这是 Windows 上「中国五术」Skill（`chinese-metaphysics`）的独立发布版。它帮助 OpenClaw 讲解传统术数、确认排盘所需资料，并解读用户提供的盘卦。覆盖八字、周易、紫微斗数、奇门遁甲、大六壬、太乙和传统星命。它不是排盘引擎，不会自行计算天文星历，也不需要额外的 API 密钥。

## 安装

在 CLI 中进入你想安装到的 OpenClaw 工作区，再按 [OpenClaw Skills 文档](https://docs.openclaw.ai/cli/skills)执行：

```sh
openclaw skills install git:liangtovi-debug/openclaw-skill-chinese-metaphysics@main
openclaw skills info chinese-metaphysics
```

也可以先克隆或下载仓库，再用 `openclaw skills install ./openclaw-skill-chinese-metaphysics` 安装本地目录。若已经装了同名 Skill，先对照并备份旧版，不必强制覆盖。安装后在新会话中输入 `/skill chinese-metaphysics` 指定使用。

## 可以这样问

- 「月柱为什么不能直接按农历月份来定？」
- 「请解释我提供的奇门盘，先把能确认的盘面信息列清楚。」
- 「按周易卦辞解释我给出的本卦和变卦，不作确定预测。」

仓库只含 Skill 指令和术语参考，不包含 OpenClaw 的本机配置、聊天记录或个人案例。术数解读仅作传统文化学习和讨论。

许可证：[MIT](LICENSE)。
