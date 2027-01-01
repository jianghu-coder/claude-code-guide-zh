# CCS（CC Switch）一键导入：Claude Code 配置不用手写

CCS 是给 Claude Code / Codex 等 CLI 工具用的图形化配置管理器：多套 provider 配置存好，点一下切换，不用反复改环境变量和配置文件。本文讲怎么用它导入来啦API。

## 为什么用 CCS

- **切换快**：官方直连、来啦API、其他中转各存一套，一键切换并自动写入配置文件。
- **不易错**：地址、Key、模型名在表单里填，少了变量名拼错、引号中文标点这类低级错误。
- **可回滚**：切换前自动备份，改坏了能一键还原。

## 导入步骤

1. 安装 CCS（CC Switch），打开后选择要管理的工具：Claude Code。
2. 新增 provider：名称填“来啦API”，接口地址填 `https://llai.pro/v1`，API Key 填你在来啦API 控制台创建的 Key，模型按控制台列表选择/填写。
3. 保存后点“启用/切换到该配置”，CCS 会把配置写入 Claude Code 的配置文件。
4. **完全退出并重启** Claude Code（正在运行的会话读的是旧配置），在项目目录运行 `claude` 验证。

如果来啦API 控制台提供 CCS 一键导入链接/按钮，点它会自动唤起 CCS 并预填地址，你只需确认并补上 Key，是最省事的路径。

## 切换与多配置管理

- 日常一套、备用一套：主配置额度用完或限流时切备用，不中断工作。
- 不同项目不同模型：给配置起名带上用途，如“来啦API-主力”“来啦API-便宜快速”。
- 切换后没生效：先重启 Claude Code；再检查项目目录里有没有项目级配置覆盖了用户级。

## 安全提醒

- Key 只填在 CCS 和官方控制台里，不要发到群聊、不要提交进 Git。
- 导出/分享配置前先脱敏，配置文件里通常含明文 Key。
- 只从可信渠道下载 CCS，核对发布者与仓库地址。

相关：[01 Claude Code 国内接入](01-claude-code-setup.md) · [05 MCP 配置](05-mcp-config.md)

---

> 🚀 **来啦API**：https://llai.pro ｜ `base_url: https://llai.pro/v1` ｜ 注册赠测试额度，起充 1 元，返佣 10% ｜ 加群送 3 刀，QQ 群 13909619
>
> 📚 更多教程见主仓：https://github.com/jianghu-coder/chatgpt-guide-zh
