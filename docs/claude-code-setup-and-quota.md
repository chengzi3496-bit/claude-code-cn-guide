# Claude Code 安装配置、认证安全、`permissions.deny` 与额度优化实战

> 本文基于 Anthropic 官方文档（[Setup](https://code.claude.com/docs/en/setup)、[Authentication](https://code.claude.com/docs/en/authentication)、[Permissions](https://code.claude.com/docs/en/permissions)、[Network Config](https://code.claude.com/docs/en/network-config)、[Costs](https://code.claude.com/docs/en/costs)）与 GitHub Releases 核验编写，参考基线为 [`v2.1.345`](https://github.com/anthropics/claude-code/releases/tag/v2.1.345)（截至 `2026-12-15` 官方 [`latest`](https://github.com/anthropics/claude-code/releases/latest) 为 `v2.1.347`）。

---

## 1. 官方安装与版本核对

Anthropic 官方推荐使用原生安装器（支持后台自动更新），安装完成后新开终端执行 `claude --version` 验证：

```bash
# macOS / Linux / WSL 原生安装
curl -fsSL https://claude.ai/install.sh | bash
```

```powershell
# Windows PowerShell 原生安装（无需管理员权限；建议安装 Git for Windows 以启用 Bash 工具）
irm https://claude.ai/install.ps1 | iex
```

如需手动更新或安装指定版本，可执行：

```bash
# 更新到最新版本
claude update

# 如需锁定或切换到指定版本（例如参考基线 2.1.345）
claude install 2.1.345

# 打印只读的安装与配置健康诊断报告
claude doctor
```

---

## 2. 订阅模式 vs API 模式：认证优先级与无明文密钥自检

不少开发者在订阅了 Pro / Max / Ultra 或 Team 后，终端运行 Claude Code 却遇到 `Credit balance is too low`。**一个非常常见的原因**是本地 Shell 配置文件（`~/.zshrc`、`~/.bashrc` 或 PowerShell `$PROFILE`）中此前设置过 `ANTHROPIC_API_KEY`。

根据 [Claude Code 官方认证优先级](https://code.claude.com/docs/en/authentication)，当多个凭据同时存在时，按以下顺序生效：

1. 云平台凭据（设置 `CLAUDE_CODE_USE_BEDROCK`、`CLAUDE_CODE_USE_VERTEX` 或 `CLAUDE_CODE_USE_FOUNDRY` 时）
2. `ANTHROPIC_AUTH_TOKEN` 环境变量（用于企业 LLM 网关 Bearer Token 认证）
3. `ANTHROPIC_API_KEY` 环境变量（交互模式首次会询问是否启用并在 `/config` 中提供 `"Use custom API key"` 开关；非交互模式 `claude -p` 只要存在该变量就会直接使用）
4. `apiKeyHelper` 脚本输出
5. `CLAUDE_CODE_OAUTH_TOKEN` 环境变量
6. Anthropic Profile / Federation 凭据（显式指定 `ANTHROPIC_PROFILE` 时）
7. 通过 `claude auth login` 或会话内 `/login` 保存的订阅 OAuth 凭据

### 安全排查方法（严禁明文打印密钥）

切勿在终端运行 `echo "$ANTHROPIC_API_KEY"` 或 `$env:ANTHROPIC_API_KEY`，以免真实密钥暴露在终端历史、录屏或日志中。请仅检测变量是否已设置，并配合 `claude auth status --text` 查看当前生效的认证方式：

```bash
# macOS / Linux：仅检测 ANTHROPIC_API_KEY 是否设置（不输出密钥内容）
if [ -n "${ANTHROPIC_API_KEY:-}" ]; then
  echo "ANTHROPIC_API_KEY is set"
else
  echo "ANTHROPIC_API_KEY is not set"
fi

# 查看当前认证状态与登录过期时间（v2.1.318+ 显示 Sign-in 到期区间）
claude auth status --text

# 如需切换回 Claude Pro / Max / Ultra / Team 订阅登录：
unset ANTHROPIC_API_KEY
claude auth logout
claude auth login
```

```powershell
# Windows PowerShell：仅检测 ANTHROPIC_API_KEY 是否设置（不输出密钥内容）
if (Test-Path Env:ANTHROPIC_API_KEY) {
  Write-Output "ANTHROPIC_API_KEY is set"
} else {
  Write-Output "ANTHROPIC_API_KEY is not set"
}

# 查看认证状态
claude auth status --text

# 临时清除当前会话变量并走标准订阅登录命令
Remove-Item Env:ANTHROPIC_API_KEY -ErrorAction SilentlyContinue
claude auth logout
claude auth login
```

> **命令变更提示**：自 `v2.1.345` 起，直接输入旧写法 `claude login` / `claude logout` 会提示改用 `claude auth login` 与 `claude auth logout`（如需直接以 Console API 方式登录，可使用 `claude auth login --console`）；若已在交互会话内，可使用斜杠命令 `/status`、`/login`、`/logout`。

---

## 3. 合规企业网络代理与 TLS 证书诊断

在**官方支持地区内**使用企业防火墙、出站代理或 TLS 流量审计网关时，可按 [Claude Code 企业网络配置文档](https://code.claude.com/docs/en/network-config) 进行标准化配置：

1. **优先写入 `~/.claude/settings.json` 的 `env` 字段**：仅在当前 Shell 中 `export` 变量时，桌面端或后台 Agent 子进程可能不会继承；写入用户或企业托管 `settings.json` 可确保所有运行形态一致。
2. **注意代理协议限制**：Claude Code 支持标准 HTTP/HTTPS 代理（`HTTPS_PROXY`、`HTTP_PROXY`、`NO_PROXY`），**官方不支持 SOCKS 代理**。
3. **企业 TLS 审计证书**：Claude Code 默认信任内置 Mozilla CA 与系统证书库；若企业网关使用自定义根证书，需通过 `NODE_EXTRA_CA_CERTS` 指定企业 CA PEM 文件路径（自托管 runner 下的 git 流量另需配置 `GIT_SSL_CAINFO`）。另请注意，自 `v2.1.347` 起，TLS 校验会拒绝未正确标记为 CA 或用途受限的根/中间证书。

```json
{
  "env": {
    "HTTPS_PROXY": "https://proxy.example.com:8080",
    "NO_PROXY": "localhost,127.0.0.1,.internal.example.com",
    "NODE_EXTRA_CA_CERTS": "/path/to/company-ca.pem"
  }
}
```

配置完成后，可通过以下官方内置工具排查连通性、代理状态与证书错误：

- 终端运行 `claude doctor` 检查安装健康度与托管配置错误；
- 会话内运行 `/status` 查看当前生效的代理配置与登录状态；
- 启动时附加 `claude --debug` 获取详细网络诊断日志（`v2.1.347` 已修复防火墙/代理返回 `403` 时误提示 `/login` 的问题）。

---

## 4. 正确排除文件：用 `permissions.deny` 替代 `.claudeignore`

在 Claude Code 中，**`.claudeignore` 文件不会生效**（[官方文档原文说明](https://code.claude.com/docs/en/permissions)）。如果希望禁止 Claude 读取敏感配置或冗余构建目录，应将规则写入项目级 `.claude/settings.json`（或用户级 `~/.claude/settings.json`）的 `permissions.deny` 中：

```json
{
  "permissions": {
    "deny": [
      "Read(./.env)",
      "Read(./.env.*)",
      "Read(./secrets/**)",
      "Read(./dist/**)",
      "Read(./node_modules/**)"
    ]
  }
}
```

**权限规则与工具边界要点（务必了解）**：

- **严格评估顺序**：规则按 `deny → ask → allow` 顺序匹配，先命中者生效，因此 `allow` 无法覆盖更宽泛的 `deny` 规则。
- **覆盖范围**：`Read(path)` 拒绝规则会作用于内置读文件工具（Read、Grep、Glob）、Prompt 中的 `@file` 引用、连接 IDE 共享的选区/打开文件上下文，以及 `v2.1.290+` 粘贴的图片路径与目录列表，同时也会阻止 `Edit` / `Write` 写入同一路径；但 `NotebookEdit` 需单独补充 `Edit` 拒绝规则。
- **外部命令边界**：`Read` 拒绝规则不能自动拦截通过 `Bash` 执行的任意自定义 Python/Node 脚本读取文件，对高敏目录应同步配合 `Bash` 权限规则或操作系统级沙箱隔离。
- **`CLAUDE.md` 不是安全边界**：`CLAUDE.md` 属于自然语言项目记忆与行为引导，硬性安全限制必须通过 `settings.json` 的 `permissions` 与托管策略落地。

---

## 5. 降低上下文与额度消耗的实用工程习惯

无论是 Pro / Max / Team 的 5 小时与每周共享额度，还是 Ultra 的每周额度与 Console API 按量费用，消耗都与每轮发送的上下文总 Token 数密切相关。结合 [官方成本管理文档](https://code.claude.com/docs/en/costs)，以下习惯能明显减少无效消耗：

1. **保持 `CLAUDE.md` 精简（官方建议控制在 200 行以内）**：只记录核心构建/测试命令、目录约定与代码规范；需要按路径细分的规则拆分到 `.claude/rules/` 中按需加载。
2. **一任务一会话（`/clear`）**：切换到不相关的新任务前先 `/rename` 命名旧会话，再执行 `/clear` 清空对话历史，避免旧上下文在后续每轮重复计费。
3. **带指令压缩上下文（`/compact`）**：在长重构中途使用 `/compact 保留接口改动清单与失败测试输出` 主动浓缩历史，也可在 `CLAUDE.md` 的 `# Compact instructions` 段落约定默认压缩重点。
4. **巡检上下文与 MCP 开销（`/usage`、`/context`、`/mcp`）**：定期用 `/context` 查看占用来源，用 `/mcp` 停用当前用不到的 MCP 服务器；对于 `gh`、`aws`、`gcloud` 等已有成熟 CLI 的工具，直接让 Claude 调用 CLI 通常比常驻大型 MCP 更省上下文。
5. **按任务复杂度选择模型（`/model`）**：复杂跨模块编码与根因分析使用高能力模型，简单局部修改或格式整理切回轻量模型，子 Agent 简单任务可指定 `haiku`。

---

> 返回 [主手册 README](../README.md) ｜ [免费工具箱总览](https://chathds.com/tools/) ｜ [在线排查常见报错](https://chathds.com/tools/error-checker) ｜ [订阅 vs API 成本测算](https://chathds.com/tools/cost-calculator)
