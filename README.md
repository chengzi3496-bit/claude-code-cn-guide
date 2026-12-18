# Claude Code 与 Claude Pro / Max / Ultra / Team 中文开发者使用指南

> 面向中文研发工程师与技术团队的开源参考手册：基于 Anthropic 官方文档与 GitHub Release 核验，覆盖 Claude Code CLI 安装与 `claude auth` 认证、`v2.1.345` 与最新版本变更摘要、Pro / Max / Ultra / Team 档位对比、上下文额度优化与 `permissions.deny` 安全边界、合规企业网络诊断、官方支持地区与账号申诉流程以及团队采购 FAQ。

[![License: MIT](https://img.shields.io/badge/License-MIT-orange.svg)](LICENSE)
[![Claude Code Reference](https://img.shields.io/badge/参考版本-v2.1.345_%7C_latest_v2.1.347-5c6bc0.svg)](https://github.com/anthropics/claude-code/releases/tag/v2.1.345)
[![Free Tools](https://img.shields.io/badge/免费在线工具箱-chathds.com%2Ftools-2d9f6b.svg)](https://chathds.com/tools/?ref=gh-claude-code-cn)

---

## 目录

- [1. 为什么需要这份 Claude Code 中文参考指南](#1-为什么需要这份-claude-code-中文参考指南)
- [2. Claude 套餐档位、席位与额度对比](#2-claude-套餐档位席位与额度对比)
- [3. Claude Code 官方版本变更摘要（v2.1.345 与 latest）](#3-claude-code-官方版本变更摘要v21345-与-latest)
- [4. Claude Code 合规配置与排障决策流程](#4-claude-code-合规配置与排障决策流程)
- [5. 终端与账号 6 大高频问题速查](#5-终端与账号-6-大高频问题速查)
- [6. 专题深入文档](#6-专题深入文档)
- [7. 常见工程与团队 FAQ](#7-常见工程与团队-faq)
- [8. 配套免费工具、官方来源与维护说明](#8-配套免费工具官方来源与维护说明)

---

## 1. 为什么需要这份 Claude Code 中文参考指南

**Claude Code** 是 Anthropic 官方推出的终端与 IDE 编程助手，支持在本地或受管云环境中完成代码检索、修改、测试与代码审查。中文开发者与团队在实际落地时，最常遇到三类工程与合规困惑：

1. **认证优先级与计费方式混淆**：系统或 Shell 环境中若残留 `ANTHROPIC_API_KEY`，按官方认证优先级其排序高于订阅 OAuth 登录，容易在已购 Pro / Max / Ultra 订阅的情况下误走 Console API 按量扣费或触发 `Credit balance is too low`。
2. **上下文膨胀与文件权限误区**：长会话持续累积无关文件与日志会快速消耗 5 小时及每周额度；不少开发者误建 `.claudeignore` 试图排除敏感目录，但官方文档明确说明 `.claudeignore` 在 Claude Code 中**不生效**，必须改用 `permissions.deny` 规则。
3. **支持地区政策、企业网络与账号复核不清**：不清楚 Anthropic 官方支持地区政策对个人物理位置及企业实体的合规要求，或在企业防火墙/TLS 审计代理下将 `403` 误判为登录失效，以及账号受限时不知如何通过官方渠道提交复核与导出数据。

---

## 2. Claude 套餐档位、席位与额度对比

> 下表依据 [Anthropic 官方定价页](https://claude.com/pricing) 与 [Claude Help Center 官方说明](https://support.claude.com/en/articles/11145838-using-claude-code-with-your-pro-or-max-plan) 核验（核验日期：`2026-12-15`；官方标价均不含适用税费，实时价格与权益以官网为准）。

| 档位方案 | 官方标价参考 | 额度与核心特性 | 适用场景 | 控费与落地建议 |
|---|---|---|---|---|
| **Claude Pro** | `$20 / 月`（年付 `$17 / 月`，按年一次付 `$200`） | 含 5 小时滚动会话额度与每周总额度；包含 Claude Code | 个人日常开发、轻中度编码、文档分析与排错 | 精简 `CLAUDE.md`，配合 `/clear`、`/compact` 控制上下文体积 |
| **Claude Max**（原 Max 5x） | `$100 / 月`（月付） | 约为 Pro 的 **5 倍** 5 小时与每周额度；含 Fable 周额度（最高占周额度 50%）及 `$100 / 月` Platform API 赠金（不用于 Claude Code 或 Claude 应用） | 每天高频使用 Claude Code 的全职个人研发 | 个人重度主力开发档位；偶发超额可按需开启 usage credits |
| **Claude Ultra** | `$200 / 月`（月付） | 约为 Pro 的 **10 倍** 每周额度；**已验证账号无 5 小时滚动限制**；含 Fable 周额度及 `$200 / 月` Platform API 赠金（不用于 Claude Code 或 Claude 应用） | 长时间连续重构、大规模多步骤任务与架构师 | 减少 5 小时窗口等待，仍需关注每周总额度与合理拆任务 |
| **Claude Team** | **2–150 席位**，支持混搭：**Standard** 年付 `$20` / 月付 `$25`；**Premium** 年付 `$100` / 月付 `$125`（席位/月） | 每席位独立 5 小时与每周额度（Premium 约为 Standard 的 5 倍）；含管理后台、SSO、默认不用于模型训练、支持 Claude Code；团队共享最高 `$500 / 月` 池化 API 赠金 | 2 人以上规范研发小组与成长型技术团队 | 坚持一人一席位，按成员编码强度混搭 Standard 与 Premium |
| **Claude Enterprise** | 年付起，最低 **20 席位**（`$20 / 席位 / 月` + 按 API 费率计费） | 在 Team 基础上增加管理员级消费上限、SCIM、审计日志、Compliance API、IP 白名单与自定义数据保留 | 中大型企业与强审计、强合规研发组织 | 配合企业托管 `settings.json` 与 SSO/SCIM 统一治理 |
| **Anthropic Console API** | 按 Input / Output Token 计费 | 无订阅 5 小时滚动窗口限制，支持 Prompt Caching 与 Workspace Spend Limits | CI/CD 自动化、无头脚本（`claude -p`）与应用集成 | 务必在 Console 设置月度消费上限与告警阈值 |

> 需要结合日常对话轮次、Token 体积与 Prompt Caching 命中率测算“包月订阅 vs 按量 API”临界点？可使用配套纯前端工具：[AI 订阅 vs API 回本线计算器](https://chathds.com/tools/cost-calculator)（[查看全部免费工具](https://chathds.com/tools/)）。

---

## 3. Claude Code 官方版本变更摘要（v2.1.345 与 latest）

> **版本核验说明（2026-12-15）**：本指南以指定版本 **`v2.1.345`**（发布于 `2026-12-10`）作为核心基线整理变更摘要；经核实，Anthropic 官方 GitHub Releases 当前 `latest` 最新稳定版已更新至 **`v2.1.347`**（发布于 `2026-12-14`）。建议生产环境根据变更日志按需升级或通过 `claude install <version>` 锁定版本。

- **指定参考版本 `v2.1.345` 官方变更摘要**（来源：[GitHub Release v2.1.345](https://github.com/anthropics/claude-code/releases/tag/v2.1.345)）：
  - **认证命令规范化**：输入旧写法 `claude login` 或 `claude logout` 不再直接启动会话，改为明确提示使用标准命令 `claude auth login` 与 `claude auth logout`。
  - **工作流恢复与更新日志**：在 `/workflows` 中按 `p` 可恢复失败或手动中止的工作流（已完成子 Agent 不重复执行）；内置 `/release-notes` 更名为 `/changelog`（旧名保留兼容）。
  - **Auto Mode 与沙箱权限收紧**：Auto Mode 不再采信 skills / commands / agents 内嵌 hook 的自动批准（仅 settings 与插件级 hook 有效）；`sandbox.autoAllowBashIfSandboxed` 不再自动放行沙箱内 Bash 命令；托管配置新增 `permissions.webFetchAllowRulesSkipAsk` 与 `sandbox.allowManagedExcludedCommandsOnly`，无效的托管 `sandbox` 配置不再静默忽略（可用 `claude doctor` 检查）。
  - **企业身份认证与可观测性**：`/login` 新增 Vertex AI Workforce Identity 与 Microsoft Entra ID（Foundry）直连登录；OpenTelemetry 新增 `canonical_model`、单次请求成本、上下文窗口大小及插件加载失败事件。
  - **Windows 与稳定性修复**：修复 Windows 终端中日韩（CJK）命令输出乱码与 PowerShell 下载/压缩偏慢问题；修复 Node.js 18/20 下未锁版本 `npm install` 误装旧版 `2.1.197` 的问题；修复超大 MCP 工具导致会话卡死在 `"Prompt is too long"` 的问题；启动首屏提速最高约 2 秒。
- **官方当前 `latest` 版本 `v2.1.347` 补充提醒**（来源：[GitHub Releases Latest](https://github.com/anthropics/claude-code/releases/latest)）：
  - 新增付费计划 Beta 命令 `/eval-builder`，用于结合历史 PR 验证 `/code-review` 与 `REVIEW.md` 改动效果。
  - 修复防火墙、企业代理或组织策略拒绝请求（HTTP `403`）时误提示执行 `/login` 的问题；企业后台登录在到期前 7 天会于启动、stderr 及 `claude auth status` 中提醒。
  - `/logout` 与 `claude auth logout` 现会尝试请求已用 MCP 服务器吊销令牌，并提示未能吊销的服务名称。
  - 破坏性 TLS 证书校验收紧：拒绝未标记为 CA 或用途受限的根/中间证书；同时在 macOS / Linux / WSL 下增加拦截误删家目录或根目录的 `rm` 安全保护。

---

## 4. Claude Code 合规配置与排障决策流程

```mermaid
flowchart TD
    A["开始部署 Claude Code"] --> B["核对 Anthropic 官方支持地区政策<br/>确认个人位置与所属实体合规"]
    B --> C["按系统执行官方安装命令<br/>运行 claude --version 校验"]
    C --> D{"是否处于企业防火墙或 TLS 审计内网?"}
    D -->|"是"| E["在 ~/.claude/settings.json 的 env 中<br/>配置 HTTPS_PROXY / NO_PROXY / NODE_EXTRA_CA_CERTS"]
    D -->|"否"| F{"选择认证与计费方式?"}
    E --> F
    F -->|"Pro / Max / Ultra / Team 订阅"| G["仅检测 ANTHROPIC_API_KEY 是否存在（不打印明文）<br/>移除冲突变量后执行 claude auth login"]
    F -->|"Anthropic Console API"| H["安全注入 ANTHROPIC_API_KEY<br/>并在 Console 配置月度消费上限"]
    G --> I["执行 claude auth status --text 与 claude doctor<br/>确认认证状态与配置健康"]
    H --> I
    I --> J["编写精简 CLAUDE.md 并配置 permissions.deny<br/>切换任务执行 /clear，长对话使用 /compact"]
```

---

## 5. 终端与账号 6 大高频问题速查

| 现象 | 常见根因 | 官方推荐解法 |
|---|---|---|
| 运行 `claude login` / `claude logout` 提示命令变更 | `v2.1.345` 起官方将登录/登出子命令统一至 `claude auth` 命名空间 | 终端使用 `claude auth login`、`claude auth status --text`、`claude auth logout`；会话内使用 `/login`、`/status`、`/logout` |
| 已有订阅却报 `Credit balance is too low` | 环境中设置了 `ANTHROPIC_API_KEY`，其认证优先级高于订阅 OAuth | 仅检查变量是否存在（严禁明文输出），移除变量或在 `/config` 关闭 `"Use custom API key"` 后重新验证 `claude auth status --text` |
| 企业内网出现连接超时、证书报错或 `403` | 代理未写入 `~/.claude/settings.json` 的 `env`、误用不支持的 SOCKS 代理，或未配置企业 CA 证书 | 配置标准 HTTP/HTTPS 代理及 `NODE_EXTRA_CA_CERTS`（自托管 git 代理另配 `GIT_SSL_CAINFO`），用 `claude doctor`、`/status` 与 `claude --debug` 排查 |
| 编写了 `.claudeignore` 但 Claude 仍能读到目标目录 | Claude Code 官方明确不支持 `.claudeignore` | 将需要屏蔽的路径迁移至 `.claude/settings.json` 的 `permissions.deny`（如 `Read(./.env)`、`Read(./secrets/**)`） |
| 5 小时或每周额度提前触顶 | 单会话积攒过多无关上下文，或挂载大量未使用的 MCP 服务 | 切换任务时执行 `/clear`，阶段性长任务使用 `/compact`，配合 `/usage`、`/context`、`/mcp` 巡检并按需用 `/model` 切换模型 |
| 账号提示 `disabled` / `restricted` 或组织被暂停 | 触发使用政策、支持地区政策或多人并发共享等风控规则 | 停止重复注册或连续刷卡；登录受限账号访问 `claude.ai/restricted`（组织在控制台点 `Request a review`）按官方流程提交复核，并优先检查页面是否支持数据导出（Export data） |

---

## 6. 专题深入文档

- [Claude Code 安装配置、认证安全、`permissions.deny` 与额度优化实战](docs/claude-code-setup-and-quota.md)
- [Claude 官方支持地区政策、账号安全保护与停权申诉指南](docs/account-security-and-anti-ban.md)
- [小团队 Claude 席位选型、预算测算与合规采购 FAQ](docs/team-procurement-and-compliance.md)

---

## 7. 常见工程与团队 FAQ

**Q1：Windows 上运行 Claude Code 选原生环境还是 WSL？**  
两者均在官方支持列表中。原生 Windows 可直接通过 PowerShell 安装（`irm https://claude.ai/install.ps1 | iex`），官方文档建议同时安装 Git for Windows 以启用 Bash 工具，未安装时会回退使用 PowerShell；如果项目强依赖 Linux Shell 工具链、Docker 或 Unix 路径习惯，WSL 往往更贴合日常研发体验。

**Q2：排查 API Key 残留时，为什么不能直接运行 `echo "$ANTHROPIC_API_KEY"`？**  
直接打印环境变量会把真实密钥明文写入终端屏幕、录屏分享、远程协助画面甚至日志文件中，带来严重的凭据泄露风险。正确做法是只判断变量是否已设置（输出布尔提示），并结合 `claude auth status --text` 查看当前生效的认证方式。

**Q3：小团队多人需要使用 Claude Code，应该如何兼顾合规与报销？**  
严禁多人共用同一个个人账号。现在 **Claude Team 仅需 2 个席位即可开通**（支持 2–150 席位，且可混搭 Standard 与 Premium 席位），提供集中账单、SSO 与成员离职平滑回收能力。采购前建议先确认所属实体符合官方支持地区政策，并提前与公司财务对齐海外官网收据或企业采购报销口径。

---

## 8. 配套免费工具、官方来源与维护说明

### 配套纯前端免费工具（浏览器本地运行，零登录、不上传数据）

- 🧰 [免费 AI 开发者实用工具箱总览](https://chathds.com/tools/?ref=gh-claude-code-cn)
- [Token 实时字数与算费器](https://chathds.com/tools/token-counter?ref=gh-claude-code-cn)：基于 MIT `gpt-tokenizer` 在浏览器本地计算 Token 数与各模型调用费用，文本不离开本机。
- [Claude / ChatGPT 网络环境与防封风险自检器](https://chathds.com/tools/env-check?ref=gh-claude-code-cn)：3 秒 5 项并发体检（出口、时区、语言一致性），不记录原始 IP。
- [四大 AI 厂商实时状态监控面板](https://chathds.com/status/?ref=gh-claude-code-cn)：OpenAI / Anthropic / Gemini / Cursor 实时状态与延迟。
- 🛡 [Claude / ChatGPT / Cursor 账号安全与防封交互式自检表](https://chathds.com/tools/anti-ban-checklist?ref=gh-claude-code-cn)
- 🩺 [AI 报错代码与支付拒付一键速查器](https://chathds.com/tools/error-checker?ref=gh-claude-code-cn)
- ⚖️ [AI 订阅 vs API 回本线计算器 & 本地 Token 估算器](https://chathds.com/tools/cost-calculator?ref=gh-claude-code-cn)
- ✉️ [账号停权英文申诉信生成器](https://chathds.com/tools/appeal-generator?ref=gh-claude-code-cn)
- [30 项报错急救索引](https://chathds.com/fix/?ref=gh-claude-code-cn)

### 核心官方参考来源

- Claude Code CLI 参考与认证文档：[CLI Reference](https://code.claude.com/docs/en/cli-reference) ｜ [Authentication](https://code.claude.com/docs/en/authentication) ｜ [Permissions](https://code.claude.com/docs/en/permissions) ｜ [Enterprise Network Configuration](https://code.claude.com/docs/en/network-config) ｜ [Manage Costs](https://code.claude.com/docs/en/costs)
- Claude Code 官方发布日志：[v2.1.345 Release Notes](https://github.com/anthropics/claude-code/releases/tag/v2.1.345) ｜ [Latest Release（当前 v2.1.347）](https://github.com/anthropics/claude-code/releases/latest)
- 官方定价与地区政策：[Claude Pricing](https://claude.com/pricing) ｜ [Supported Regions Policy](https://www.anthropic.com/supported-countries)

---

> 本项目采用 [MIT License](LICENSE) 开源，由 **[橙子杂货铺（ChatHDS）](https://chathds.com/tools/)** 持续维护与更新。内容仅作开发者合规工程参考，与 Anthropic 无官方隶属关系，所有价格、命令与政策均以 Anthropic 官方页面实时内容为准。
