# Weekly Competition Brief

一个基于多智能体协作的竞赛信息周报自动生成系统。通过主控智能体调度数据采集与质量审查子智能体，自动从高校/竞赛官网采集一周内的竞赛通知，经过内容校验与排版审查循环，最终生成精美的 HTML 邮件并发送。

## 架构

```
Main Agent（主控）
  ├─ Phase 1: 环境初始化 & 配置校验
  ├─ Phase 2: 数据采集 ⇄ Subagent2 内容审查（循环至通过）
  ├─ Phase 3: 邮件渲染 ⇄ Subagent2 排版审查（循环至通过）
  └─ Phase 4: SMTP 发送 & 状态报告

Subagent1 — 数据采集者：爬取竞赛源，提取通知信息，输出结构化 Markdown
Subagent2 — 质量审查者：内容正确性校验 + 邮件排版格式审查
```

## 使用方法

### 1. 配置竞赛源

编辑 `references/sources.json`，配置需要监控的竞赛列表：

```json
[
  {
    "id": "competition_id",
    "name": "竞赛名称",
    "enabled": true,
    "type": "direct",
    "url": "https://example.com/notice"
  }
]
```

> ℹ️ 本项目中的竞赛源仅为测试示例，种类和数量较少。你可以根据自己的兴趣和需求，在 `references/sources.json` 中手动添加更多竞赛项目。支持的采集方式包括：
> - **`direct`**：提供竞赛官网的通知页面 URL，系统将直接从该页面抓取
> - **`discoverable`**：提供竞赛名称和搜索关键词，系统将在网络上搜索并交叉验证

### 2. 配置邮件

编辑 `config.json`，填入 SMTP 和收件人信息：

```json
{
    "sender_email": "your-email@example.com",
    "sender_password": "your-smtp-password-or-auth-code",
    "receiver_emails": ["recipient@example.com"],
    "smtp_server": "smtp.example.com",
    "smtp_port": 465,
    "time_window_days": 7
}
```

**配置说明：**

| 字段 | 说明 |
|------|------|
| `sender_email` | 发件邮箱地址 |
| `sender_password` | **SMTP 授权码**（非邮箱登录密码），需在邮箱设置中生成 |
| `receiver_emails` | 收件人列表，支持多个邮箱 |
| `smtp_server` | SMTP 服务器地址 |
| `smtp_port` | SSL 端口（QQ 邮箱：`465`；163 邮箱：`465`；Gmail：`465`） |
| `time_window_days` | 采集时间窗口（天），默认 7 |

**获取 SMTP 授权码：**

- **QQ 邮箱**：设置 → 账户 → POP3/SMTP 服务 → 开启并生成授权码
- **163 邮箱**：设置 → POP3/SMTP/IMAP → 开启并生成授权码
- **Gmail**：需开启两步验证后生成[应用专用密码](https://myaccount.google.com/apppasswords)

> ⚠️ `sender_password` 务必填写授权码而非邮箱登录密码，否则 SMTP 登录会失败。

### 3. 运行

在 Claude Code 中加载 `Main-agent.md` 作为系统指令，启动主控智能体。它将自动完成：

1. 清理上周临时文件
2. 调度 Subagent1 采集竞赛信息
3. 调度 Subagent2 进行内容质量审查（最多重试 3 次）
4. 将合格内容渲染为 HTML 邮件
5. 调度 Subagent2 进行排版审查（最多重试 3 次）
6. 发送邮件并报告状态

## 示例

### 采集输出（Markdown）

> 采集时间范围：2026-07-08 至 2026-07-15

```markdown
### 丘成桐大学生数学竞赛
- **通知概要**：本周期内官网未发布新通知。第十七届竞赛已于6月28日结束。
- **关键时间**：
  - 无（本周期内无新通知）
- **信息来源**：https://www.yau-contest.com/lists-tzdt.html

### 全国大学生生命科学竞赛（科学探究类）
- **通知概要**：本周期内竞赛组委会未公开发布新通知。全国决赛定于7月24-26日举行。
- **关键时间**：
  - 全国决赛：2026年7月24-26日
- **信息来源**：https://www.culsc.cn/
```

### 渲染邮件（HTML）

生成的邮件采用 600px 居中卡片布局，白底灰背景，关键时间橙色高亮，竞赛间以浅灰分割线分隔，信息来源渲染为可点击超链接。

![邮件效果预览](email-output/email-output.html)

## 文件结构

```
├── SKILL.md                  # 技能定义文件（开源发布用）
├── README.md                 # 本文件
├── Main-agent.md             # 主控智能体流程说明书
├── Subagent1-Task.md         # 数据采集子智能体任务书
├── Subagent2-Task1.md        # 内容质量审查子智能体任务书
├── Subagent2-Task2.md        # 邮件排版审查子智能体任务书
├── Typesetting-Rules.md      # 邮件排版渲染规范
├── config.json               # SMTP 与时间窗口配置
├── competition-data/         # Subagent1 输出的采集结果
├── email-output/             # Main agent 输出的渲染邮件
└── references/               # 竞赛源列表与规则数据
```

## 关键设计

- **质量双循环**：内容审查和排版审查各自独立循环，任一阶段不通过则反复修正，最多 3 次
- **信息无损传递**：审查不通过时，错误详情和修改意见原样转发，确保修复精准
- **角色严格分离**：采集（Subagent1）与审查（Subagent2）互不交叉，避免利益冲突
