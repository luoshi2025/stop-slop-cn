# stop-slop-cn

> 中文文案去 AI 腔的 Claude Code / OpenClaw / Cursor Skill。

一个 Markdown 格式的 AI 写作风格清单，删掉 AI 中文写作的可识别模式——开场套话、二元对比、假主语、戏剧化片段、全称词、国学滥用、训导腔、修辞反问、心理动作套话、时代修饰套话、排比式贬抑。

适用场景：公众号文章、视频号脚本、抖音脚本、小红书文案、知乎答案、朋友圈推文、博客文章。

## 用法

把整个仓库放到你的 skill 目录：

- Claude Code：`~/.claude/skills/stop-slop-cn/`
- OpenClaw：`~/.openclaw/skills/stop-slop-cn/`
- 其他支持 Markdown skill 的 AI：放到对应的 skill 目录

然后在对话里说"把这段文稿去 AI 腔"或"过一下 stop-slop"。

## 核心规则（8 条）

1. 删开场套话
2. 拆套路化结构（二元对比、负向 striptease、修辞反问）
3. 主动语态，人做事（去假主语）
4. 具体，不抽象
5. 把读者拉进现场
6. 节奏变化（长短句混搭）
7. 信任读者（不预先打圆场、不替读者总结）
8. 删金句

完整禁用清单和评分标准见 [SKILL.md](SKILL.md)。

## 版本

- v0.2：补 6 类清单（时代修饰、内心戏副词、心理动作、修辞反问、排比式贬抑）、句式套路从穷举升级到模式、5 维评分加锚点、加测试用例库。

## 出处

骨架改造自 [hardikpandya/stop-slop](https://github.com/hardikpandya/stop-slop)（MIT，英文版）。本中文版独立编写，不照搬原版禁用词，所有禁用清单按中文 AI 写作的真实问题重新整理。

## License

MIT。详见 [LICENSE](LICENSE)。
