# Framework-First Paper Writing

**框架式思维论文写作工作流 —— 先立骨架，再填血肉。**

一个面向人文社科（法学、新闻传播学等）学生的 AI 写作 Skill。把 AI 当作「结构教练 + 审稿人」，而不是「代笔人」：先读懂文献、搭出可辩护的论证骨架，再逐部分填充、逐项质检。

> 一句话原则：**思考归人，体力活归 AI；骨架先立，血肉后填。**

## 为什么需要它

写论文最关键的不是语言多高级，而是**逻辑性与辩证性**：

- 逻辑性 = 每章作用明确、论点之间有衔接；
- 辩证性 = 能从不同角度审视前人观点、判决或社会现象，而不是罗列文献。

本 Skill 把「先搭框架、后动笔」固化成可执行流程，显著减少逻辑断层、空泛论述和虚假引用，同时把核心判断权留在你手里。

## 五步工作流

| 步骤 | 做什么 |
|---|---|
| Step 1 读文献 | 五段式讲解（背景与问题 / 目的与创新 / 方法与设计 / 结果与结论 / 意义与方向）；小白引导模式 |
| Step 2 搭框架 | 有选题 / 无选题两条分支 + 自建框架五要素（RQ、Core Thesis、Section Purpose、Main Arguments、Logical Connections） |
| Step 3 分部分写 | 严禁一次生成整篇；三套论证公式，法学优先「论点→支持文献→反方观点→回应→再论证」 |
| Step 4 核证据 | 文献真实只是底线；核对是否真正支撑论点、类比不当作直接证据 |
| Step 5 收尾质检 | 引用真实性、整体逻辑、语言去套话、学术诚信四层检查 |

## 安装

**WorkBuddy / CodeBuddy Code**

```
git clone https://github.com/Cecilia-mist/framework-first-paper-writing.git ~/.workbuddy/skills/framework-first-paper-writing
```

**Claude Code**

将本仓库文件夹放入 `~/.claude/skills/framework-first-paper-writing/`。

**通用用法**

也可以不安装 Skill，直接复制 `references/prompt-library.md` 中的提示词到任意 AI 工具使用。

## 触发方式

安装后，直接说以下任意一种即可：

- 「帮我读这篇文献，讲清楚主要内容」
- 「我对 XX 现象感兴趣，帮我搭论文框架」
- 「我没有选题，找几个前沿研究问题」
- 「帮我审查这份大纲的逻辑结构」
- 「检查这段的引用是否真实、AI 味重不重」

## 文件结构

```
framework-first-paper-writing/
├── SKILL.md                          # 主工作流：触发条件 + 五步流程
├── references/
│   ├── prompt-library.md             # 提示词库（读文献 / 搭框架 / 审查 / 核查 / 精修 / 简化表达）
│   └── quality-gate.md               # 交付前质检清单（A-E 五组）
└── assets/
    └── paper-framework-template.md   # 论文框架模板（五要素 + 章节任务表）
```

## 适用与边界

- **适用**：本科课程论文、期末论文、硕士小论文、学位论文；法学、新闻传播学等人文社科写作；期刊投稿准备。
- **不做**：代写整篇论文、编造文献或案例、代替投稿或签署学术声明。
- **你必须做的**：确认学校关于生成式 AI 的使用与披露规定；核实全部引用；对最终观点与提交内容负责。

## 来源与致谢

`references/prompt-library.md` 中的部分提示词整理自公开分享的写作方法笔记（原文以「原文 / 图片原文」标注）。若你是原始作者并希望署名或调整，请通过 Issue 联系。其余工作流编排、五要素模板与质检清单为本项目整理。

## 许可

MIT License，详见 [LICENSE](LICENSE)。
