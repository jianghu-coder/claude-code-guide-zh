# Claude Code 国内接入：安装 + 环境变量一次跑通

Claude Code 是 Anthropic 的终端编码智能体。国内使用不需要海外订阅：装好 CLI，把接口地址和 Key 指向 [来啦API](https://llai.pro) 即可按量使用。

## 1. 安装

```bash
npm install -g @anthropic-ai/claude-code
claude --version
```

需要 Node.js 18+。命令找不到多半是 npm 全局目录不在 PATH，处理方法同其他 Node CLI：查 `npm config get prefix` 并把对应目录加进 PATH，重开终端。

## 2. 拿 Key

来啦API 注册赠测试额度，在控制台创建 API Key。建议给 Claude Code 单独建 Key，方便看用量和随时停用。

## 3. 设置环境变量

```bash
# macOS / Linux（写入 ~/.zshrc 后 source）
export ANTHROPIC_BASE_URL="https://llai.pro/v1"
export ANTHROPIC_AUTH_TOKEN="你的来啦API Key"
```

```powershell
# Windows PowerShell（当前窗口）
$env:ANTHROPIC_BASE_URL="https://llai.pro/v1"
$env:ANTHROPIC_AUTH_TOKEN="你的来啦API Key"
```

Windows 长期生效请写进系统环境变量，然后重开终端——旧窗口读不到新变量，是“配了不生效”的头号原因。注意变量名是 `ANTHROPIC_AUTH_TOKEN`，不要和官方直连的 `ANTHROPIC_API_KEY` 混用，两者同时存在时行为容易让人困惑，只保留你实际走的那套。

## 4. 第一次运行

```bash
cd 你的项目目录
claude
```

首次会让你确认目录信任。进去后问一句“介绍一下这个项目结构”，能正常回复并读到文件，即接入成功。常用命令：`/help` 看帮助，`/model` 切模型，`/clear` 清上下文，`/cost` 看用量（以实际版本为准）。

## 常见报错

| 现象 | 先查 |
|---|---|
| 401 | Key 复制不完整，或环境变量没在当前终端生效 |
| 404 | BASE_URL 少了 `/v1` 或多加了路径 |
| 429 | 额度/限流，去控制台看余额，起充 1 元可继续 |
| 一直转圈 | 先确认网络能通 llai.pro，再重启 claude |

不想手写变量？看 [02 CCS 一键导入](02-ccs-import.md)，图形界面点几下搞定，还能多套配置切换。

---

> 🚀 **来啦API**：https://llai.pro ｜ `base_url: https://llai.pro/v1` ｜ 注册赠测试额度，起充 1 元，返佣 10% ｜ 加群送 3 刀，QQ 群 13909619
>
> 📚 更多教程见主仓：https://github.com/jianghu-coder/chatgpt-guide-zh
