# 讲义字体方案

使用 `templates/lesson-starter.tex` 时，将 `templates/font-profiles.tex` 放到同一目录。模板在导言区通过 `\input{font-profiles.tex}` 加载字体配置。用 XeLaTeX 编译。

| `\handoutfontprofile` | 中文正文 | 一级标题、例题标题 | 注释提示 |
| --- | --- | --- | --- |
| `academic`（默认） | Noto Serif CJK SC；未安装时采用 ctex 默认 | 同中文正文 | 同中文正文 |
| `wenkai` | LXGW WenKai Regular | LXGW WenKai Medium | LXGW WenKai Regular |
| `hybrid` | 同 academic | LXGW WenKai Medium | LXGW WenKai Regular |

三个方案均优先使用 DejaVu Serif 作为英文正文、Latin Modern Math 作为数学公式字体。未安装 DejaVu Serif 时，保留 LaTeX 默认西文字体；未安装 Latin Modern Math 时，保留原数学字体。

## 切换

将 `lesson-starter.tex` 导言区中的 `\def\handoutfontprofile{academic}` 改为 `wenkai` 或 `hybrid`。保持 `\input{font-profiles.tex}` 在 `\begin{document}` 之前。例题、信号和注释标题会使用对应的标题字体，`hybrid` 的章节标题也会切换。

## 霞鹜文楷的来源

可安装 [作者的字体仓库](https://github.com/lxgw/LxgwWenKai) 中的字体，或将官方 `LXGWWenKai-Regular.ttf`、`LXGWWenKai-Medium.ttf` 放进讲义工程的 `fonts/` 目录。文件名需完全一致，模板优先使用 `fonts/` 中的文件。缺少文楷时 `wenkai` 与 `hybrid` 会在编译阶段报错，避免生成混用字体的 PDF。

作者按 SIL Open Font License 1.1 发布霞鹜文楷。若讲义工程附带字体文件，同时附带作者原仓库的 `OFL.txt` 与版权声明。这个 Skill 仓库自身不包含字体文件。

## 编译检查

在讲义工程目录运行 `xelatex -interaction=nonstopmode -halt-on-error lesson-starter.tex` 两遍。检查日志里的缺字、字体替换和未定义引用，再逐页查看标题、表格、公式、例题框和分页。
