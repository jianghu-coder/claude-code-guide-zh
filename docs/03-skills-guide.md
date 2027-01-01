# Claude Code Skills：把你的做事流程教给 AI

Skills 是给 Claude Code 的“技能包”：一个文件夹 + 一份 `SKILL.md` 说明，写清某类任务的流程、规范和注意事项。装好后，遇到匹配任务 Claude 会自动按这套方法干活，不用每次在提示词里重复交代。

## Skills 解决什么问题

- 团队规范：提交信息格式、代码风格、评审清单，写一次全员一致。
- 重复流程：发版检查、写周报、生成接口文档，固化成技能随叫随到。
- 领域知识：把内部术语、踩坑记录放进技能，Claude 不再“不懂行”。

## 一个最小 Skill 长什么样

```text
~/.claude/skills/commit-helper/
└── SKILL.md
```

`SKILL.md` 头部写名称和触发描述，正文写步骤：

```markdown
---
name: commit-helper
description: 生成规范的 Git 提交信息时使用
---
# 提交信息规范
1. 先看 git diff 总结改动范围
2. 标题用「类型: 一句话说明」，不超过 50 字
3. 正文列出影响模块和测试情况
```

关键在 `description`：写清“什么时候用”，Claude 才能在对的时机自动加载它。描述太泛会乱触发，太窄会永远想不起来。

## 放在哪

| 位置 | 作用域 |
|---|---|
| `~/.claude/skills/` | 个人全局，所有项目可用 |
| 项目内 `.claude/skills/` | 只对该项目，随仓库分发给团队 |

团队共享优先放项目内并提交 Git，新人 clone 下来即有全套规范。

## 使用与验证

装好后新开一个 Claude Code 会话，提一个匹配任务（如“帮我写提交信息”），看它是否按技能流程执行；也可以直接点名让它用某个技能。不触发时先改 description 的触发词，再检查目录层级是否多套了一层文件夹。

## 安全提醒

Skills 本质是会被 AI 执行的指令，来源不明的技能包先通读再装，尤其留意里面要求运行的命令和访问的地址。

相关：[04 Plugins 插件](04-plugins-guide.md) · [05 MCP 配置](05-mcp-config.md)

---

> 🚀 **来啦API**：https://llai.pro ｜ `base_url: https://llai.pro/v1` ｜ 注册赠测试额度，起充 1 元，返佣 10% ｜ 加群送 3 刀，QQ 群 13909619
>
> 📚 更多教程见主仓：https://github.com/jianghu-coder/chatgpt-guide-zh
