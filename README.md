# academic-writer-zh

面向中文学术论文、技术论文与 LaTeX 稿件的**写作** skill，与审稿/润色 skill [`academic-editor-zh`](https://github.com/modenicheng/academic-editor-zh) 配套。

它负责"从无到有"：起草、续写、按要求写某一节（摘要、引言、相关工作、方法、实验、讨论、结论、贡献列表、图注表注）。**不负责改已经写好的文本**——修改、润色、重构、审阅请用 `academic-editor-zh`。

核心目标：一次写出读者能接住、证据撑得住、定稿时不用大改的文本。写的时候不做减法、不自我阉割，也不编造数字和结论。

## 设计要点

- **薄**：入口 `SKILL.md` 约 130 行，足够写大多数段落。只有写具体章节或落到具体主张时才按需读 reference，不必整份加载。
- **写与改分开**：本 skill 只写新内容；已有文本的修改交给审稿侧。两个 skill 不共享文件，各自维护，避免跨仓库同步负担。
- **证据纪律**：缺证据时降级、条件化、或标记 `[待补：...]`，不编造数字、引用、实验结论。主张强度分级与三类边界（范围/主动划界/局限）见 `references/claim-evidence.md`。
- **章节配方**：摘要到结论每节给出"必须回答的问题 + 最少要素 + 常见写坏方式"，是检查项不是模板。

## 主要能力

- 从无到有起草全文、某一节，或续写已有草稿
- 承诺先行：先写每段"要给读者什么"，再落正文
- 证据对齐：每个主张指向材料，缺证据就标记，不代补
- 中文学术语体：主动语态、去名词化、去黑话、去 AI 套语、去防御性写作
- 三类边界分开写：范围、主动划界、局限不混写
- 章节配方：摘要、引言、相关工作、方法、实验、讨论、结论、贡献列表、图注表注

## 安装

### skills.sh / Skills CLI

```bash
npx skills add modenicheng/academic-writer-zh
```

也可使用完整仓库地址：

```bash
npx skills add https://github.com/modenicheng/academic-writer-zh
```

### Git 克隆

```bash
git clone https://github.com/modenicheng/academic-writer-zh.git
```

随后将仓库目录放入所用工具的 skills 目录。

## 使用示例

```text
帮我写这篇论文的引言。目标读者是《计算机学报》的审稿人，方法已经在 3.1 节描述，实验结果是 X 数据集上比基线高 3.2 个百分点。只写引言，不要改已有内容。
```

```text
我现在有这些实验结果（粘贴数据），帮我写实验节，每个实验先写清楚它要验证什么。
```

```text
给这段引言续写"贡献列表"，参考方法节的内容，每条贡献都要能指向实验或证明。
```

## 仓库结构

```text
SKILL.md                      写稿入口（薄，够写大多数段落）
README.md
LICENSE
agents/
  openai.yaml                 界面元数据
references/
  chapter-recipes.md          摘要到结论的章节配方
  claim-evidence.md           主张强度分级、缺证据处理、三类边界
```

## 边界

- **不用于**：已有文本的修改、润色、重构、审阅（用 `academic-editor-zh`）；英文稿件；纯排版与编译修复。
- **不代写**：需要补做实验、补查文献才能写的内容，只报告缺口，不替作者补造。
- 事实边界与来源说明，与审稿侧保持一致的设计原则，详见 [`academic-editor-zh`](https://github.com/modenicheng/academic-editor-zh)。

## License

MIT. See [LICENSE](LICENSE).
