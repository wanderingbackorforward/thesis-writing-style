# thesis-writing-style

论文工厂流水线：把"一个真实的工作过程"转化成论文的 Claude Code Skill。

## 能做什么

```
杂七杂八原料(对话/数据/笔记/代码) → 摄入(切原子) → 中间态 → 渲染(逐句蓝图) → 去AI味 → 真引用 → 论文
```

- **读对话写论文**：给一段 LLM 对话/项目笔记/调研记录，产出完整论文
- **像素级模仿范文**：16 条逐句 1:1 蓝图，每段锁碎句数/功能/语气/字数
- **真引用**：调用 Semantic Scholar / Crossref MCP 搜索真实文献替换占位引用
- **去 AI 味**：9 步降 AIGC 流程 + 章节策略矩阵 + 自然承接语替代表
- **密度铁律**：每段不少于范文级别的信息厚度，占位符必须填满

## 安装

```bash
# 全局安装
git clone https://github.com/wanderingbackorforward/thesis-writing-style.git "$HOME/.claude/skills/thesis-writing-style"
```

## 使用

```text
请启用 thesis-writing-style 技能。
从 对话记录.md 生成完整论文。
题目：你的论文题目。
写入：输出路径.md
```

## 结构

```
thesis-writing-style/
├── SKILL.md                   # 流水线编排 + 渲染方法 + 护栏
├── references/
│   ├── 逐句蓝图.md             # 核心：16条范文逐句1:1骨架
│   ├── 摄入规范.md             # 怎么从对话/笔记切原子
│   ├── 中间态分类法.md         # 8类原子+8种关系+槽位映射
│   ├── 去AI味规范.md           # 9步降AIGC流程+章节策略矩阵
│   └── 引用规范.md             # MCP调用Semantic Scholar/Crossref搜真文献
└── .targets                   # Claude Code自动部署路径
```
