# academic-writer-zh

面向中文学术论文、技术论文与 LaTeX 稿件的写作 skill，与审阅、重构、润色 skill [`academic-editor-zh`](https://github.com/modenicheng/academic-editor-zh) 配套使用。

它不讲泛泛的写作套话，而是把 [`academic-editor-zh`](https://github.com/modenicheng/academic-editor-zh) 中用于审稿与编辑的具体规则——中文学术语风、读者信息取舍、抽象黑话与英文直译警报词、防御性写作与三类边界、项目内部信息清理、LaTeX 引用规范——全部转为"落笔时直接执行"的约束，让 AI 在起草与续写阶段就能避开常见问题。

## 核心约束

- **薄入口，按需加载**：`SKILL.md` 约 80 行，浓缩了语风与动词底线、高频黑话、防御性禁忌、项目特化边界与读者/语体确认，常规起草和续写只加载入口就够；遇到具体边界问题再按需查阅对应的 4 份参考文件。
- **动词精准、语风贴合上下文**：删掉万能虚动词（实现、完成、开展、呈现、助力等），用精确技术动作替代模糊词，论证动词按证据强度匹配；顺着中文语序写，避开英文拟人搭配、长前置定语、被动堆叠和 AI 套路；续写或扩写时先读前文，匹配原作者的人称、语态、句长与连接词习惯。
- **黑话与工程细节不进正文**：内置警报词表与禁用组合（口径、门禁、闭环、链路、基座、赋能、沉淀、对齐、颗粒度、兜底、抓手等），以及变量名、错误码、脚本路径、工作手册步骤的分流规则。
- **边界清楚，不防御也不夸大**：区分范围、主动划界与局限三类边界；把负向免责改写为正面范围，拆掉叠加对冲，同时保留有依据的限定，不凭空补造数字、实验和引用（缺材料标 `[待补充：...]`）。
- **读者决定详略，引述合规范**：按同方向审稿人、答辩委员会、交叉学科读者、非技术决策者等画像调整背景与细节量；文献按路线归类不点名流水账；严格区分百分点与相对变化，图表提炼不照念，公式前引后释。

## 与 academic-editor-zh 的分工

| skill | 职责 | 适用场景 |
|---|---|---|
| `academic-writer-zh` | 从无到有起草、续写、扩写 | 写某一节、根据实验数据/提纲成稿、在已有草稿上继续写 |
| [`academic-editor-zh`](https://github.com/modenicheng/academic-editor-zh) | 审阅、重构、删减、润色 | 已有全文或章节的深度修改、并行审稿、查重去冗余、定稿检查 |

两个仓库独立维护，不共享文件。

## 安装

前置条件：已安装 Node.js（用于 `npx`），且所用 AI 工具支持加载 skill 目录。

### skills.sh / Skills CLI

```bash
npx skills add modenicheng/academic-writer-zh
```

或使用完整仓库地址：

```bash
npx skills add https://github.com/modenicheng/academic-writer-zh
```

### Git 克隆

```bash
git clone https://github.com/modenicheng/academic-writer-zh.git
```

将仓库目录放入所用工具的 skills 目录即可。

## 使用示例

```text
根据下面的实验数据和设置，帮我起草论文的实验与结果分析节。目标读者是《计算机学报》审稿人；材料里没给的数据标 [待补充]，不要编造。
```

```text
在已有方法节后继续写第 3.3 节。先读第 3.1–3.2 节，保持原稿的人称、句长和术语写法，不要出现"闭环、基座、赋能"这类抽象词，也不要把变量名和脚本路径写进正文。
```

```text
帮我起草本论文的讨论与局限节。把适用范围、主动不覆盖的场景和真实局限分开写，不要用"本文并不试图……"这类防御句式。
```

## 仓库结构

```text
SKILL.md                            薄入口：语风底线、写与不写核心红线、续写匹配与按需索引
README.md
LICENSE
agents/
  openai.yaml                       界面元数据
references/
  style-and-register.md             语体域、续写匹配、动词选择、中文语序与 AI 腔正反例
  jargon-and-pollution.md           高频黑话警报词表、禁用组合、英文原词、项目特化与工作手册语气
  boundaries-and-hedging.md         三类边界、防御性句式替代、论证动词强度与事实底线
  audience-and-structure.md         读者画像、阈值移动、文献/数值/图表公式引述与 LaTeX 规范
```

## 边界

- **不用于**：修改、重构、润色或审阅已有稿件（用 `academic-editor-zh`）；英文稿件；纯排版或 LaTeX 编译排错。
- **不代造**：材料未给出的数值、实验、基线与引用一律不编造，按 `[待补充：...]` 标出。

## License

MIT. See [LICENSE](LICENSE).
