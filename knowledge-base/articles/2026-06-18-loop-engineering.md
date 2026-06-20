---
id: "6a2c1618000000003502dd45"
title: "Loop Engineering：从 Prompt 到 Loop，AI 工程的四次演进"
author:
  nickname: "AI发条橙"
  userid: "6385a84b000000001f01f819"
url: "https://www.xiaohongshu.com/explore/6a2c1618000000003502dd45"
xsecToken: "ABcCI_-lDJBlxyc99OGA7hmMcm0O5L9usICyuyCuwoYgw="
published: "2026-06-10"
location: "北京"
category: "AI"
tags: ["#Agent", "#LoopEngineering", "#Harness", "#ContextEngineering", "#PromptEngineering"]
stats:
  likes: 223
  collects: 293
  comments: 5
  shares: 87
archived: "2026-06-20"
related: ["2026-06-20-zleap-agent-sparse-attention"]
---

# Loop Engineering：从 Prompt 到 Loop，AI 工程的四次演进

## 📝 原文

> 最近硅谷出现了一个新热词：Loop Engineering（循环工程）
>
> 起因是 OpenClaw 作者 Peter Steinberger 和 Claude Code 负责人 Boris Cherny 几乎同时表示：我已经不直接给 AI 写提示词了，我的工作是设计"给 AI 写提示词的系统"。
>
> 过去三年，AI 工程经历了四次演进：
> - Prompt Engineering：写好提示词
> - Context Engineering：管理上下文
> - Harness Engineering：设计智能体运行环境
> - Loop Engineering：设计自动运行的系统
>
> Loop Engineering 不再关注"下一句提示词怎么写"，而是关注：如何让 AI 自动发现问题、自动调用工具、自动执行任务、自动验证结果。
>
> 一个完整的 Loop 包含六个核心要素：定时触发（Automations）、任务隔离（Worktree）、知识库沉淀（Skills）、工具连接（MCP）、多智能体协作（Sub-agents）、外部状态管理（Memory）。
>
> 本质上，是把"人"从执行者变成系统设计者。
>
> 不过，Loop 最大的风险也很明显：如果没有测试、规则和验证机制，它只是在高速放大 AI 的错误。
>
> 因此，Loop Engineering 的核心价值并不是"自动化"，而是：让 AI 在自动运行过程中持续接受外部现实的校验。
>
> 从 Prompt 到 Context，再到 Harness 和 Loop，AI 工程的演进方向始终一致：人离具体执行越来越远，离系统设计越来越近。
>
> 未来最有价值的能力，可能不再是写出最好的提示词，而是设计出能持续产生结果的循环系统。

## 🔍 AI 理解

### 一句话总结

梳理了 AI 工程从 Prompt → Context → Harness → Loop 的四阶段演进，核心洞察：人的角色从执行者变为系统设计者，Loop 的价值不是自动化而是持续校验。

### 核心论点

1. **四阶段演进框架**：Prompt Engineering → Context Engineering → Harness Engineering → Loop Engineering
2. **人的角色跃迁**：从写提示词的人 → 设计"写提示词的系统"的人
3. **Loop 六要素**：定时触发、任务隔离、知识库、工具连接、多智能体、外部状态管理
4. **核心风险**：没有校验机制的自动化 = 高速放大错误
5. **本质定义**：Loop Engineering 的核心价值是持续接受外部现实校验，而非简单的自动化

### 逻辑链

```
两位关键人物（Steinberger + Boris）的共识
  → 范式转移：不再写提示词，而是设计系统
  → 梳理历史：Prompt → Context → Harness → Loop
  → 定义 Loop：自动发现问题 → 调用工具 → 执行任务 → 验证结果
  → 六要素框架
  → 风险警示：无校验 = 放大错误
  → 结论：人离执行更远，离设计更近
```

### 与知识库关联

这篇文章和 Zleap 系列的 Harness 篇直接关联——Zleap-Agent 做的是 Harness 层，而 Loop Engineering 是 Harness 之上的演化方向。

## 💡 价值判断

### 值得关注
- **四阶段框架清晰有力**：为 AI 工程演进提供了简洁的认知模型
- **风险意识到位**：不是简单的"自动化好"，而是强调校验机制
- **信息源权威**：引用了 OpenClaw 和 Claude Code 负责人的原话
- **评论区有实质内容**：有人分享了开源 Loop 框架（harnesscode），有深度讨论

### 存疑/待验证
- "Loop Engineering" 是否只是 Harness Engineering 的子集或 rebranding？
- 六要素框架是否过于以 Claude Code 生态为中心？

## 🗣️ 评论区精华

| 观点 | 评论 | 赞 |
|------|------|-----|
| 开源 Loop 框架分享 | "我做了loop engineering长运行 Agent 框架：外部记忆 + 小步执行 + 自动循环" + GitHub 链接 | 4 |
| 对齐问题 | "如果没有测试和验证，只是高速放大错误…复杂场景下如果无法定义清楚需求，很容易走偏" | 2 |
| 命名疲劳 | "一群发明新词上瘾的人[doge]" | 1 |

## 📊 质量评估

| 维度 | 得分 | 简评 |
|------|------|------|
| 内容原创性 | 13/15 | 四阶段框架 + 六要素模型，有独立洞察 |
| 信息密度 | 13/15 | 几乎句句有信息 |
| 逻辑严谨性 | 14/15 | 演进逻辑清晰，论证完整 |
| 结构表达 | 13/15 | 层次分明，易读 |
| 可操作性 | 10/10 | 六要素 = 可操作的框架 |
| 数据/案例 | 7/10 | 引用真实人物和事件，但缺少量化数据 |
| 作者可信度 | 9/10 | 引用来源可验证，内容与前沿一致 |
| 评论区增量 | 7/10 | 有实质讨论和开源项目分享 |
| **总分** | **86** | 🟢 完整归档 |
