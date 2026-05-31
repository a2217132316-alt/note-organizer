# 学习笔记结构师 (Learning Note Structurer)

一个 Claude Code Skill，把零散的读书笔记 / 课程笔记变成结构化可回顾的知识卡片。

## 解决的问题

读了书、学了课，但感觉「没变化」—— 因为输入没有变成结构化的沉淀和具体的行动。

这个 skill 做三件事：

1. **结构化**：把划线、摘抄、碎片想法变成固定四段卡片（核心观点 / 我的理解 / 下一步行动 / 关联笔记）
2. **建立关联**：自动检测新卡片与已有卡片的概念重叠，形成知识网络
3. **推动行动**：每张卡片必须落到「明天能做的一件具体的事」

## 知识卡片格式

```markdown
## 💡 核心观点
[作者/课程说了什么，一句话概括]

## 🧠 我的理解
[用自己的话重讲一遍，结合个人经历]

## ⚡ 下一步行动
[一个明天能做的具体动作]

## 🔗 关联笔记
[自动匹配的已有卡片]
```

## 安装

将 `SKILL.md` 放到 `~/.claude/skills/learning-note-structurer/` 目录下。

```bash
mkdir -p ~/.claude/skills/learning-note-structurer
cp SKILL.md ~/.claude/skills/learning-note-structurer/SKILL.md
```

## 使用

在 Claude Code 中直接说：

- 「帮我整理这段笔记」
- 「把这段做成知识卡片」
- 「我读完了《XXX》第三章，帮我沉淀」
- 「回顾一下我的卡片」

首次使用时会自动在 `~/notes/knowledge-cards/` 创建卡片仓库。

## 与现有 skill 的关系

| Skill | 方向 |
|---|---|
| `personal-content-repurposing` | 素材 → **对外发布**的内容 |
| `learning-note-structurer` | 输入 → **对内沉淀**的知识卡片 + 行动 |

一个管输出，一个管输入。
