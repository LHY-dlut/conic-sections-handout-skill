# Conic Sections Teaching Handout Skill

面向高中数学教师的圆锥曲线资料整理与讲义编写 Skill。将多份 PDF、PPT、扫描图片和题库转化为体系化的 LaTeX/TikZ 教学材料，强调原题保留、高中数学表达、完整证明、准确图示和可编译工程。

## 核心能力

- 批量审阅 PDF/PPT/图片，记录逐页阅读状态和来源；
- 自动识别知识点、定理、特殊圆、术语、技巧与题目；
- 建立知识点—证明—技巧—考题的交叉索引；
- 保留指定必留题、原始选项、填空格式和完整设问；
- 优先采用原资料中适合高中生的证明步骤；
- 采用“破题信号 → 核心思想 → 探路 → 高中卷面解答 → 关键算功 → 防坑指南”的教学顺序；
- 使用数学关系准确的 TikZ 示意图；
- 提供 academic、wenkai、hybrid 三种 XeLaTeX 字体方案，默认 academic；
- 支持学生练习版、教师解析版和完整 LaTeX 工程。

## 安装

将仓库克隆到宿主可发现的 Skill 目录，目录名与 `SKILL.md` 的 `name` 保持一致。

### Codex

```bash
mkdir -p .agents/skills
git clone https://github.com/LHY-dlut/conic-sections-handout-skill.git .agents/skills/conic-sections-handout
```

Windows PowerShell：

```powershell
New-Item -ItemType Directory -Force .agents/skills | Out-Null
git clone https://github.com/LHY-dlut/conic-sections-handout-skill.git .agents/skills/conic-sections-handout
```

### Claude Code

```bash
mkdir -p .claude/skills
git clone https://github.com/LHY-dlut/conic-sections-handout-skill.git .claude/skills/conic-sections-handout
```

在支持 Skills 的宿主中显式调用 `$conic-sections-handout` 或 `/conic-sections-handout`。具体发现路径以宿主当前文档为准。

## 使用示例

```text
$conic-sections-handout

我将上传多份圆锥曲线 PDF 和 PPT。
学生是高三，已有基础，目标是二轮专题复习。
请先逐份登记并审阅资料，建立知识点、术语、公式和题目索引；
指定必留题不得删除；原资料中适合高中生的证明步骤优先保留。
主线使用高中数学表达，复杂结论给出可写在考卷上的证明。
为关键构型制作准确的 TikZ 图。
最终需要学生版、教师版和可独立编译的 XeLaTeX 工程。
先检查资料，不要在未审阅的情况下声称已完成。
```

## 字体方案

将 `templates/lesson-starter.tex` 与 `templates/font-profiles.tex` 放在同一讲义工程目录。模板顶部的 `\handoutfontprofile` 默认为 `academic`，改为 `wenkai` 或 `hybrid` 即可切换。

| 方案 | 中文正文 | 标题与例题标题 | 英文正文与数学公式 |
| --- | --- | --- | --- |
| `academic` | Noto Serif CJK SC，缺少时沿用 ctex 默认 | 与正文一致 | DejaVu Serif／Latin Modern Math |
| `wenkai` | LXGW WenKai Regular | LXGW WenKai Medium | DejaVu Serif／Latin Modern Math |
| `hybrid` | 与 academic 相同 | LXGW WenKai Medium | DejaVu Serif／Latin Modern Math |

`wenkai` 和 `hybrid` 需要在系统安装 [霞鹜文楷](https://github.com/lxgw/LxgwWenKai)，或把官方的 `LXGWWenKai-Regular.ttf` 与 `LXGWWenKai-Medium.ttf` 放入讲义工程的 `fonts/` 目录。仓库不附带字体文件；随最终讲义工程再分发字体时，须同时提供作者的 `OFL.txt` 和版权声明。使用说明及编译检查见 [字体方案](references/font-profiles.md)。

## 文件结构

```text
conic-sections-handout-skill/
├── SKILL.md
├── README.md
├── CHANGELOG.md
├── LICENSE
├── agents/openai.yaml
├── references/
│   ├── high-school-proof-style.md
│   ├── font-profiles.md
│   ├── source-audit.md
│   └── tikz-and-latex.md
└── templates/
    ├── chapter-plan.md
    ├── concept-index.csv
    ├── question-register.csv
    ├── source-register.csv
    ├── lesson-starter.tex
    └── font-profiles.tex
```

`SKILL.md` 是唯一规则源；references 解释执行细节；templates 是可复制的项目工作表和 LaTeX 起始模板。具体学生资料和最终 PDF 不应混入通用 Skill。

## 许可证

MIT，见 [LICENSE](LICENSE)。
