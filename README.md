# Vibe Reading Skill

> AI-powered deep reading workflow — turn books, papers, and long-form articles into compressed mental models.

**Vibe Reading** 是一个 Claude Code Skill，将读书流程工程化。基于 @snowboat84 的 Vibe Reading 方法论和 Richard Feynman 经典学习法，让 AI 做检索、匹配、挑错、陪练，你只做定需求、判断优先级、真压缩、费曼讲解。

## 哲学

**学习是压缩，不是传输。** 信息的瓶颈从来不在 AI 能读多快，而在你的大脑能把多少信息压成可调用的模型。AI 一键总结发生在 AI 脑子里，与你无关。

判准：**拿走 AI，你的能力还在，而且比之前多。**

## 功能

| 场景 | 说明 |
|------|------|
| **场景 A：六步精读** | 定需求 → 匹配目录 → 定优先级 → 获取内容 → 压缩+挑错 → 费曼 |
| **场景 B：挑错模式** | AI 对照原文检查你的理解：遗漏？曲解？脑补？因果倒置？ |
| **场景 C：费曼练习** | AI 扮演 5岁小孩/同事/教授，你讲，AI 挑刺 |
| **场景 D：零基础入门** | 先搭认知地图，再进主流程 |

## 安装

将 `vibe-reading-skill` 目录放到你的项目 `.claude/skills/` 下：

```bash
cp -r vibe-reading-skill /path/to/your-project/.claude/skills/
```

或在 Claude Code 中直接安装：

```
/find-skills vibe reading
```

## 触发词

在 Claude Code 对话中使用以下关键词自动触发：

- "read this" / "help me digest" / "精读"
- "费曼" / "feynman"
- "挑错" / "check my understanding"
- "Vibe Reading"

## 文件结构

```
vibe-reading-skill/
├── SKILL.md              # 主 skill 文件：路由决策 + 四种场景流程
├── critic.md             # 挑错者人格：系统提示词 + 检查清单 + 输出格式
├── persona.md            # 读者画像：身份、学习重点、知识水平、阅读偏好
├── reading-rules.md      # 阅读规则（append-only）：挑错时发现的模式沉淀
├── references/
│   ├── six-steps.md      # Vibe Reading 六步法详解
│   └── feynman.md        # 费曼学习法 + Vibe Learning 三原则
└── README.md
```

## 核心规则

- 🔴 = 必须暂停等用户确认，不可自动推进
- 🟢 = 可连续推进，但每个子步骤完成后告知用户
- Step 5（压缩+挑错）是质量闸门，不可跳过
- 讲不清楚的地方不要让 AI 补——标记 → 回原文 → 再讲

## 适用场景

- 读技术书籍、学术论文、长篇深度文章
- 需要从阅读中提取可执行的知识（而非"读完就忘"）
- 希望验证自己对材料的理解是否准确
- 练习费曼技巧，用 AI 做陪练

## 致谢

- @snowboat84 — [Vibe Reading：AI时代读书的系统化方法](https://twitter.com/snowboat84) (2026-05-01)
- @snowboat84 — [Vibe Learning](https://twitter.com/snowboat84) (2026-05-09)
- Richard Feynman — 费曼学习法
- Robert Bjork — Desirable Difficulties 理论

## License

MIT
