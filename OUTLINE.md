# claude-code-guide-zh 学习路径提纲（OUTLINE）

> 与主仓 [chatgpt-guide-zh](https://github.com/jianghu-coder/chatgpt-guide-zh/blob/main/OUTLINE.md) 03/08/09/10 专题对应：主仓讲总览，本仓深挖 Claude Code 单意图长尾，标题不重复。模型 `gpt-6.3-astra`，地址 `llai.pro/v1`。状态：✅已发布｜🔄待迁移-源编号（sub2_doc）｜✍️待新写｜📸待实操截图。共 **38 篇**：✅5｜🔄13｜✍️8｜📸12。

## A 入门与配置（11篇）
|序号|长尾标题|状态|一句话提纲＋待补|
|---|---|---|---|
|A1|Claude Code 国内接入教程：一条命令装好|✅已发布|已发布|
|A2|CCS 一键导入 Claude Code 配置教程|✅已发布|已发布|
|A3|CC Switch 切换供应商教程：多账号多入口管理|✅已发布|已发布|
|A4|Claude Code Skills 配置入门：装第一个技能|✅已发布|已发布|
|A5|Claude Code MCP 配置入门：接第一个 MCP 服务|✅已发布|已发布|
|A6|[Claude Code 安装全流程深挖：环境与依赖避坑](a-basics/a6-claude-code.md)|🔄待迁移-csdn23|深挖版；待补：安装截图|
|A7|[CLAUDE.md 模板库：不同项目类型三套模板](a-basics/a7-claude-md.md)|🔄待迁移-csdn24|模板迁移；待补：示例文件|
|A8|[Claude Code 命令速查：斜杠命令与快捷键大全](a-basics/a8-claude-code.md)|🔄待迁移-csdn25|速查表；待补：/help 截图|
|A9|[CC Switch 接入 llai.pro/v1 实操（截图版）](a-basics/a9-cc-switch-llai-pro-v1.md)|📸待实操截图-接入03|待补：导入/切换截图|
|A10|[Claude Code 接入 llai.pro/v1 实操（截图版）](a-basics/a10-claude-code-llai-pro-v1.md)|📸待实操截图-接入49|待补：配置/验证截图|
|A11|[Claude Code 权限模式：自动批准与安全边界](a-basics/a11-claude-code.md)|✍️待新写|权限分级；待补：弹窗截图|

## B 扩展精选（15篇：Skills/MCP/Plugins 各5）
|序号|长尾标题|状态|一句话提纲＋待补|
|---|---|---|---|
|B1|[debug Skill 在 Claude Code 里怎么用](b-extensions/b1-debug-skill-claude-code.md)|🔄待迁移-推广skill01|调试流程；待补：过程截图|
|B2|[github Skill 在 Claude Code 里管仓库](b-extensions/b2-github-skill-claude-code.md)|🔄待迁移-推广skill03|gh 操作；待补：输出截图|
|B3|[docx Skill 生成 Word 文档实战](b-extensions/b3-docx-skill-word.md)|🔄待迁移-推广skill18|文档生成；待补：文档截图|
|B4|[pptx Skill 生成 PPT 实战](b-extensions/b4-pptx-skill-ppt.md)|🔄待迁移-推广skill19|PPT 生成；待补：PPT 截图|
|B5|[自己写 Skill：SKILL.md 从零到发布](b-extensions/b5-skill-skill-md.md)|🔄待迁移-推广skill22|写法教学；待补：文件截图|
|B6|[Context7 MCP 让 Claude Code 查最新文档](b-extensions/b6-context7-mcp-claude-code.md)|🔄待迁移-推广MCP01|配置实测；待补：调用截图|
|B7|[GitHub MCP Server 在 Claude Code 里配置](b-extensions/b7-github-mcp-server-claude-code.md)|🔄待迁移-推广MCP24|配置实测；待补：操作截图|
|B8|[Tavily MCP 给 Claude Code 接搜索](b-extensions/b8-tavily-mcp-claude-code.md)|🔄待迁移-推广MCP03|配置实测；待补：结果截图|
|B9|[Postgres MCP 让 Claude Code 分析慢查询](b-extensions/b9-postgres-mcp-claude-code.md)|🔄待迁移-推广MCP16|配置实测；待补：EXPLAIN 截图|
|B10|[Sentry MCP 让 Claude Code 读线上报错](b-extensions/b10-sentry-mcp-claude-code.md)|🔄待迁移-推广MCP13|配置实测；待补：分析截图|
|B11|[Superpowers 插件在 Claude Code 安装与使用](b-extensions/b11-superpowers-claude-code.md)|📸待实操截图-推广插件01|待补：安装/技能列表截图|
|B12|[claude-mem 跨会话记忆插件实操](b-extensions/b12-claude-mem.md)|📸待实操截图-推广插件03|待补：记忆面板截图|
|B13|[claude-hud 状态栏插件实操](b-extensions/b13-claude-hud.md)|📸待实操截图-推广插件04|待补：状态栏截图|
|B14|[oh-my-claudecode 编排插件实操](b-extensions/b14-oh-my-claudecode.md)|📸待实操截图-推广插件15|待补：编排截图|
|B15|[官方插件市场怎么挑插件不踩坑](b-extensions/b15-article.md)|📸待实操截图-推广插件26|待补：市场界面截图|

## C 进阶与排错（12篇）
|序号|长尾标题|状态|一句话提纲＋待补|
|---|---|---|---|
|C1|[Hooks 实操：保存自动格式化与提交前检查](c-advanced/c1-hooks.md)|📸待实操截图|待补：hooks 配置/执行截图|
|C2|[Subagents 实操：子代理分工写一个功能](c-advanced/c2-subagents.md)|📸待实操截图|待补：并行运行截图|
|C3|[Claude Code 长会话管理：压缩与续聊](c-advanced/c3-claude-code.md)|📸待实操截图|待补：上下文截图|
|C4|[Claude Code 费用优化：模型切换与缓存](c-advanced/c4-claude-code.md)|📸待实操截图|待补：用量截图|
|C5|[Claude Code 接入已有大项目实操](c-advanced/c5-claude-code.md)|📸待实操截图|待补：项目分析截图|
|C6|[Claude Code 报错速查：登录/模型/网络](c-advanced/c6-claude-code.md)|✍️待新写|报错索引；待补：报错截图|
|C7|[Claude Code 变慢变笨排查顺序](c-advanced/c7-claude-code.md)|✍️待新写|排查表；待补：诊断截图|
|C8|[Claude Code 与 Codex 共用一个 API 入口](c-advanced/c8-claude-code-codex-api.md)|✍️待新写|统一入口；待补：配置表|
|C9|[Claude Code 团队使用规范：CLAUDE.md 治理](c-advanced/c9-claude-code-claude-md.md)|✍️待新写|团队规范；待补：示例|
|C10|[Claude Code 安全审查：第三方技能插件怎么验](c-advanced/c10-claude-code.md)|✍️待新写|审查清单；待补：权限截图|
|C11|[Claude Code 自动化脚本：非交互模式调用](c-advanced/c11-claude-code.md)|✍️待新写|脚本示例；待补：运行截图|
|C12|[Claude Code 升级与配置迁移检查表](c-advanced/c12-claude-code.md)|✍️待新写|迁移清单；待补：版本号截图|

## 用户待写 / 待实操汇总
> ✍️待新写 8 篇：A11、C6、C7、C8、C9、C10、C11、C12。📸待实操截图 12 篇：A9、A10、B11-B15、C1-C5（每篇补配置/运行/结果三图，Key 打码）。🔄待迁移 13 篇按源编号取稿，统一 gpt-6.3-astra 与 llai.pro/v1。
