# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

> 本项目为中文优先，文档以中文为主，关键术语保留英文。

## 项目概述 / What this project is

这是一个**小红书 (Xiaohongshu / RedNote) MCP Server 配置项目**。小红书是中国领先的生活方式平台，月活用户超 3 亿。

本项目**没有自定义源代码**，它的作用是安装第三方小红书 MCP Server 包，并通过 `.claude/settings.json` 配置让 Claude Code 能够调用 MCP 工具，实现对小红书平台的搜索、阅读、评论、点赞、发布等操作。

## ⛔ 硬性约束 / Hard Constraints

**所有小红书操作，必须且仅能通过 xhs MCP 工具进行，绝不允许绕过。**

| 禁止行为 | 说明 |
|----------|------|
| ❌ WebFetch / WebSearch 抓取小红书页面 | 小红书内容必须通过 `xhs_get_note` 等 MCP 工具获取 |
| ❌ curl / wget 直接请求小红书 URL | 不走 MCP 就是违规 |
| ❌ 浏览器自动化绕过 MCP | Playwright 等只能由 MCP Server 内部使用，不得在外部直接操控 |
| ❌ 任何形式的"替代方案" | 如果 MCP 不可用，先诊断原因，而不是找 workaround |

**当 MCP 工具不可用时，唯一正确的做法：**
1. 检查 `.claude/settings.json` 中 MCP 配置是否正确
2. 运行 `/mcp` 查看 MCP 连接状态
3. 检查 `npx @sillyl12324/xhs-mcp@latest` 是否能正常启动
4. 重启 Claude Code 使配置生效
5. 以上都确认后仍不可用，向用户报告具体错误，**绝不尝试绕过**

## 常用命令 / Commands

```bash
# 安装/更新 MCP Server 依赖
npm install

# 查看已安装的包及版本
npm ls --depth=0

# 直接运行 MCP Server（用于测试）
npx @sillyl12324/xhs-mcp --help

# 以 HTTP 模式运行（暴露 REST API，默认端口 3000）
npx @sillyl12324/xhs-mcp --http

# 以 HTTP 模式运行并指定端口
npx @sillyl12324/xhs-mcp --http --port 3456
```

本项目没有构建、lint、测试命令 — 这是一个配置型项目，不是应用项目。

## 当前安装的 MCP Server / Installed package

**唯一安装的包**：`@sillyl12324/xhs-mcp` v2.7.0

| 属性 | 值 |
|------|-----|
| 包名 | `@sillyl12324/xhs-mcp` |
| 版本 | 2.7.0 |
| 技术方案 | Node.js + TypeScript + Playwright 浏览器自动化 |
| 二进制命令 | `xhs-mcp` |
| 仓库 | https://github.com/ShunL12324/xhs-mcp |
| 文档 | https://shunl12324.github.io/xhs-mcp/ |
| 许可证 | MIT |

这是一个**功能极度全面**的 MCP Server，提供 35 个工具，覆盖搜索、发布、互动、AI 创作、自动浏览、数据统计等所有小红书核心功能。

## 当前配置 / Settings

`.mcp.json`（项目根目录，MCP Server 配置）：

```json
{
  "mcpServers": {
    "xhs": {
      "command": "npx",
      "args": ["@sillyl12324/xhs-mcp@latest", "--stdio"]
    }
  }
}
```

> ⚠️ `mcpServers` 必须放在 `.mcp.json` 中，**不能**放在 `.claude/settings.json` 中 — Claude Code 会静默忽略后者。

配置 key 为 `xhs`，在 Claude Code 中调用工具时无需前缀（工具名已自带 `xhs_` 前缀）。

## 全部 35 个 MCP 工具 / All 35 tools

### 账号管理（11 个）

| 工具 | 说明 |
|------|------|
| `xhs_add_account` | 开始登录流程，返回二维码 URL（二维码保存到 `~/.xhs/cookies/<accountId>/qrcode.png`） |
| `xhs_check_login_session` | 检查登录状态（扫码后调用，返回是否成功） |
| `xhs_submit_verification` | 提交短信验证码（需要短信验证时使用） |
| `xhs_list_accounts` | 列出所有账号及状态 |
| `xhs_check_auth_status` | 检查指定账号是否已登录 |
| `xhs_remove_account` | 删除账号 |
| `xhs_set_account_config` | 修改账号配置（名称、代理、状态） |
| `xhs_get_account_prompt` | 获取账号 Prompt（人设/选择/评论风格） |
| `xhs_set_account_prompt` | 更新账号 Prompt |
| `xhs_delete_cookies` | 清除账号会话（相当于登出） |
| `xhs_get_account_stats` | 获取账号操作统计 |

### 内容查询（4 个）

| 工具 | 说明 |
|------|------|
| `xhs_search` | 搜索笔记，支持排序（综合/最热/最新）和筛选（笔记类型、发布时间等） |
| `xhs_get_note` | 获取笔记详情（含图片、评论、互动数据） |
| `xhs_user_profile` | 获取用户资料及其发布的笔记列表 |
| `xhs_list_feeds` | 获取首页推荐流 |

### 内容发布（2 个）

| 工具 | 说明 |
|------|------|
| `xhs_publish_content` | 发布图文笔记（支持多图、话题标签、封面设置） |
| `xhs_publish_video` | 发布视频笔记 |

### 互动功能（5 个）

| 工具 | 说明 |
|------|------|
| `xhs_like_feed` | 点赞/取消点赞笔记 |
| `xhs_favorite_feed` | 收藏/取消收藏笔记 |
| `xhs_post_comment` | 发表评论 |
| `xhs_reply_comment` | 回复评论 |
| `xhs_like_comment` | 点赞/取消点赞评论 |

### AI 创作与草稿（6 个）

| 工具 | 说明 |
|------|------|
| `xhs_create_draft` | 创建笔记草稿（AI 自动处理截图生成配图） |
| `xhs_list_drafts` | 列出所有草稿 |
| `xhs_get_draft` | 获取草稿详情 |
| `xhs_update_draft` | 更新草稿内容 |
| `xhs_delete_draft` | 删除草稿 |
| `xhs_publish_draft` | 发布草稿到小红书 |

### 创作者工具（3 个）

| 工具 | 说明 |
|------|------|
| `xhs_get_my_notes` | 获取已发布笔记列表及数据统计（浏览/点赞/收藏/评论） |
| `xhs_query_my_notes` | 查询已缓存的笔记（支持多条件筛选） |
| `xhs_get_notifications` | 获取通知（评论提醒、点赞通知、新增关注） |

### 自动浏览（2 个）

| 工具 | 说明 |
|------|------|
| `xhs_explore` | AI 驱动的探索页自动浏览（根据兴趣关键词智能选择笔记、概率性点赞/评论） |
| `xhs_stop_explore` | 停止正在运行的 explore 会话 |

### 下载（2 个）

| 工具 | 说明 |
|------|------|
| `xhs_download_images` | 下载笔记图片 |
| `xhs_download_video` | 下载笔记视频 |

### 数据统计（1 个）

| 工具 | 说明 |
|------|------|
| `xhs_get_operation_logs` | 查询操作历史日志 |

## 登录流程 / Login flow

本包使用 **扫码登录**（Playwright 浏览器自动化），无需手动提取 cookie。

### 完整登录步骤

1. **发起登录**：调用 `xhs_add_account`（可指定 `accountId`，默认自动生成）
   - 返回二维码 URL 和图片路径（`~/.xhs/cookies/<accountId>/qrcode.png`）
2. **扫码**：用小红书 App 扫描二维码
3. **确认登录**：调用 `xhs_check_login_session` 检查登录状态
   - 如果需要短信验证，调用 `xhs_submit_verification` 提交验证码
4. **验证**：调用 `xhs_list_accounts` 确认账号状态为已登录

### 会话持久化

登录成功后，cookie 自动保存到 `~/.xhs/cookies/` 目录，**重启 Claude Code 后无需重新登录**。调用 `xhs_delete_cookies` 可清除会话。

### 多账号

支持同时登录多个账号，每个账号以 `accountId` 区分，支持并发保护（同一账号不能同时操作）。

## 知识库工作流 / Knowledge Base Workflow

当用户分享小红书笔记链接并要求分析/归档时，执行以下流程：

### 流程

1. **获取内容** — 用 `xhs_get_note` 获取笔记完整内容（`describeImages: true` 获取图片理解）
2. **质量评估** — 按 `knowledge-base/quality-assessment.md` 的 8 维度评分（满分 100）
   - 先检查一票否决项（纯广告/事实错误/价值观问题/内容过短/不相关）
   - 🟢 ≥70 → 完整归档 · 🟡 50-69 → 精简归档 · 🔴 <50 → 记入 `rejected-log.md`，停止后续流程
3. **深度分析** — 提炼核心论点、逻辑链、关键概念、价值判断、评论区洞察
4. **归类打标签** — 按 `knowledge-base/categories/categories.md` 中的分类体系分配分类和标签
5. **归档写入** — 按 `knowledge-base/templates/article-template.md` 模板写入 `knowledge-base/articles/YYYY-MM-DD-slug.md`
   - 精简归档（50-69）：仅保留元数据 + 一句话总结 + 核心观点列表 + 质量评分，标题加 `[精简]` 标记
6. **更新索引** — 在 `knowledge-base/INDEX.md` 中更新分类索引、标签索引、时间线
7. **关联检查** — 检查是否与已有文章存在关联（同作者/同主题/同标签），如有则双向链接
8. **洞察触发** — 当同一主题/标签积累 ≥3 篇文章时，在 `knowledge-base/insights/` 下生成跨文章洞察

### 目录结构

```
knowledge-base/
├── README.md              # 知识库说明
├── INDEX.md               # 主索引（分类/标签/时间线）
├── quality-assessment.md  # 质量评估体系（8维评分）
├── rejected-log.md        # 不合格文章记录
├── categories/
│   └── categories.md      # 分类体系
├── articles/              # 单篇文章归档
├── insights/              # 跨文章洞察
└── templates/
    └── article-template.md # 归档模板
```

### 质量门槛

**必须先评分，再决定是否归档。** 评分标准见 `quality-assessment.md`：
- 8 维度：原创性(15) · 信息密度(15) · 逻辑(15) · 结构(15) · 可操作性(10) · 数据案例(10) · 作者可信度(10) · 评论区增量(10)
- 一票否决：纯广告、事实性错误严重、价值观问题、内容过短(<200字)、完全不相关
- 阈值：🟢 ≥70 完整归档 · 🟡 50-69 精简归档 · 🔴 <50 不入库

## 添加/更换 MCP Server 的步骤 / Adding or changing MCP servers

1. `npm install <package-name>` — 安装新包
2. 查看包的 README 确认正确的 CLI 命令（二进制名称可能与包名不同）
3. 在 `.claude/settings.json` 的 `mcpServers` 中添加对应的 server 配置
4. 重启 Claude Code 使配置生效
