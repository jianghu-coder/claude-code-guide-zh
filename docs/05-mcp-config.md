# Claude Code MCP 配置：给 AI 接上数据库、浏览器和内部工具

MCP（Model Context Protocol）是 AI 连接外部工具的标准协议。配好 MCP Server 后，Claude Code 能直接查数据库、读文档系统、操作浏览器、调内部 API，而不是只能看你贴进来的内容。

## 先想清楚要接什么

| 场景 | 典型 MCP |
|---|---|
| 查表/改数据 | 数据库类 MCP（只读账号起步） |
| 查最新文档 | 文档/搜索类 MCP |
| 网页操作与验证 | 浏览器自动化类 MCP |
| 团队协作 | GitHub / 工单 / 即时通讯类 MCP |

原则：按需添加。每个 MCP 都会占用上下文并带来权限面，装一堆用不上的只会变慢变乱。

## 添加方式

用 CLI 添加一个本地 MCP Server（以实际命令为准）：

```bash
claude mcp add 名称 -- 启动命令 参数
claude mcp list
```

或在项目根目录写 `.mcp.json` 随仓库分发，团队成员打开项目即可用同一套工具：

```json
{
  "mcpServers": {
    "example": {
      "command": "npx",
      "args": ["-y", "某个-mcp-server"],
      "env": { "API_KEY": "${EXAMPLE_API_KEY}" }
    }
  }
}
```

密钥用环境变量引用，不要把明文 Key 写进提交到 Git 的 `.mcp.json`。远程 MCP（HTTP 方式）则填服务地址与鉴权头，同样走环境变量。

## 作用域怎么选

- **项目级**（`.mcp.json`）：团队共享、与项目绑定，首选。
- **用户级**：个人常用工具，所有项目可用。
- **本地级**：只在自己这台机器的这个项目用，含敏感连接串时用它，且不进 Git。

## 验证与排查

1. `claude mcp list` 看 Server 是否连上；会话里问一句需要该工具的问题，看它是否真的调用。
2. 连不上先单独在终端跑 Server 的启动命令，看报错是缺依赖、缺环境变量还是网络问题。
3. 工具不被调用：把需求说具体（“用 xx 工具查……”），或检查该 MCP 是否被禁用。
4. 权限弹窗别无脑全允许：写操作、删数据类工具保持逐次确认。

## 安全清单

- 数据库用只读账号起步，写权限单独评估。
- 只装来源可信的 MCP Server，它以你的权限在本机运行。
- 定期清理不用的 MCP，减少攻击面和上下文占用。

相关：[03 Skills](03-skills-guide.md) · [04 Plugins](04-plugins-guide.md) · [02 CCS 一键导入](02-ccs-import.md)

---

> 🚀 **来啦API**：https://llai.pro ｜ `base_url: https://llai.pro/v1` ｜ 注册赠测试额度，起充 1 元，返佣 10% ｜ 加群送 3 刀，QQ 群 13909619
>
> 📚 更多教程见主仓：https://github.com/jianghu-coder/chatgpt-guide-zh
