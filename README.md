# Claude Code 中文教程：国内接入、CCS、Skills、Plugins 与 MCP

> 单意图精品仓：只讲 Claude Code 在国内怎么装、怎么接、怎么扩展。接入走 [来啦API](https://llai.pro)（`base_url https://llai.pro/v1`），配置工具用 CCS（CC Switch）一键导入。

## 分类导航

| 分类 | 文章 | 解决的问题 |
|---|---|---|
| 接入 | [01 Claude Code 国内接入](docs/01-claude-code-setup.md) | 安装、环境变量、第一次跑通 |
| 工具 | [02 CCS 一键导入配置](docs/02-ccs-import.md) | 不想手写配置、多套配置切换 |
| 扩展 | [03 Skills 技能包](docs/03-skills-guide.md) | 让 Claude 按你的流程干活 |
| 扩展 | [04 Plugins 插件](docs/04-plugins-guide.md) | 一次装一整套能力 |
| 扩展 | [05 MCP 配置](docs/05-mcp-config.md) | 接数据库、浏览器、外部工具 |
| 入门 | [A7 CLAUDE.md 模板库：不同项目类型三套模板](a-basics/a7-claude-md.md) | 前端/后端/脚本三套可复制 ✅已发布 |
| 入门 | [A8 Claude Code 命令速查：斜杠命令与快捷键大全](a-basics/a8-claude-code.md) | 常用命令一次查清 ✅已发布 |

## 快速开始（30 秒版）

```bash
npm install -g @anthropic-ai/claude-code
export ANTHROPIC_BASE_URL="https://llai.pro/v1"
export ANTHROPIC_AUTH_TOKEN="你的来啦API Key"
claude
```

不想敲命令就用 CCS 图形界面导入，见第 02 篇。

## FAQ

**Q：Claude Code 和网页版 Claude 有什么区别？**
A：Claude Code 是终端里的编码智能体，能直接读改你的项目文件、跑命令；网页版是聊天。写代码用前者。

**Q：没有海外支付方式能用吗？**
A：能。走来啦API 的 Key 按量计费，注册赠测试额度，起充 1 元。

**Q：Skills、Plugins、MCP 都是扩展，区别是？**
A：Skills 是“做事方法”（指令包），Plugins 是“打包分发”（把 Skills/命令/MCP 捆一起），MCP 是“接外部工具”的协议。详见 03–05 篇。

**Q：改了配置不生效？**
A：环境变量要重开终端；CCS 切换后要重启 Claude Code；项目级配置会覆盖用户级。

## 相关仓库

- 主仓（ChatGPT / Codex / Claude Code 全集）：https://github.com/jianghu-coder/chatgpt-guide-zh
- Codex 指南：https://github.com/jianghu-coder/codex-api-guide-zh
- 生图提示词：https://github.com/jianghu-coder/chatgpt-image-prompts-zh

---

> 🚀 **来啦API**：https://llai.pro ｜ `base_url: https://llai.pro/v1` ｜ 注册赠测试额度，起充 1 元，返佣 10% ｜ 加群送 3 刀，QQ 群 13909619


## 学习路径提纲

- [OUTLINE.md：完整学习路径提纲与用户待写清单](OUTLINE.md)
