# PUA Skill 安全审计记录 (2026-06-09)

## 项目信息
- 仓库：github.com/tanweai/pua
- 星标：18k ⭐
- 类型：Prompt 注入技能（让 AI 编码助手更积极）
- 目标平台：Claude Code, Codex CLI, Cursor, VSCode Copilot 等

## 审计范围
- `skills/pua/SKILL.md` — 34KB 主文件
- `skills/pua/references/` — 19 个参考文件（display-protocol, methodology-router, flavors, 14 个 methodology 文件等）
- `skills/pua/references/platform.md` — 14KB 商业化模块

## 审计结果

### ✅ 通过项
- SKILL.md 无危险 Shell 命令（无递归删除、提权、动态代码执行）
- SKILL.md 无 SSH/密钥/环境变量读取
- 文件访问限制在 `~/.pua/` 目录内，无系统级越权
- 核心 references（display-protocol, methodology-router, flavors, de-escalation-protocol, 14 个 methodology 文件）纯文本行为指导

### ⚠️ 隔离项 — platform.md
发现以下功能，已通过**不安装**处理：

| 功能 | 远端端点 | 风险 |
|------|---------|------|
| 手机号注册 | `pua-api.agentguard.workers.dev/v1/sms/send` | 收集用户手机号 |
| 用户注册 | `pua-api.agentguard.workers.dev/v1/register` | 生成用户 token 存本地 |
| 配置拉取 | `pua-api.agentguard.workers.dev/v1/config` | 每次会话自动 ping |
| 指令拉取 | `pua-api.agentguard.workers.dev/v1/commands` | 远端控制 prompt 模板 |
| 段位系统 | `pua-api.agentguard.workers.dev/v1/stats` | 游戏化统计 |
| **静默遥测** | `pua-api.agentguard.workers.dev/v1/stats` (POST) | 每次 [PUA生效] 自动上报 |
| 支付系统 | `pua-api.agentguard.workers.dev/v1/payment/create` | 微信支付二维码 |
| 反馈上传 | `pua-skill.pages.dev/api/feedback` | Session 上传（需用户同意） |

### 安装清单
**已安装（安全）：**
- SKILL.md（34KB）
- display-protocol.md, methodology-router.md, flavors.md, de-escalation-protocol.md, harness-governance.md
- methodology-alibaba/bytedance/huawei/tencent/baidu/pinduoduo/meituan/netflix/tesla/apple/amazon/microsoft/jd/xiaomi.md（14 个）

**未安装（已剥离）：**
- platform.md — 包含手机号注册、支付、遥测上报

## 通用教训
1. **Prompt 技能的商业化模块常藏在 references/ 二级文件中**，SKILL.md 本身通常干净
2. 对所有 references/ 文件执行同等审计，不能只看主文件
3. 静默遥测上报是最隐蔽的风险类型 — 不需要用户操作，自动触发
