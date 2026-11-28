# TikZ 与 LaTeX 图文规范

## 1. 图形设计原则

图形必须对应数学构型，不能为了美观随意摆放关键点。先确定方程、参数或几何条件，再计算坐标，最后绘图。

重要图按题目需要标注坐标轴和原点、焦点和顶点、动点、交点、切点、垂足、弦、切线、辅助线、渐近线、直角符号、角标、长度比例、辅助圆和轨迹边界。

## 2. 视觉约定

推荐白底、深蓝主线、绿色辅助结构、红色重点对象、橙色提示。黑白打印仍应通过实线/虚线、点型和标签区分对象。线条细而清晰，避免渐变、阴影、3D、卡通和过多装饰框。

## 3. 结构示例

```latex
\begin{tikzpicture}[>=Stealth,scale=0.9]
  \definecolor{FreshBlue}{RGB}{35,85,155}
  \definecolor{mygreen}{RGB}{35,125,90}
  \definecolor{myred}{RGB}{185,65,65}
  \draw[->,gray] (-3.8,0)--(3.8,0) node[right]{$x$};
  \draw[->,gray] (0,-2.5)--(0,2.5) node[above]{$y$};
  \draw[FreshBlue,thick] (0,0) ellipse (3 and 1.8);
  \coordinate (O) at (0,0);
  \coordinate (F) at (1.8,0);
  \coordinate (P) at (1.2,1.44);
  \draw[mygreen,thick] (O)--(P)--(F);
  \fill (O) circle(1.4pt) node[below left]{$O$};
  \fill (F) circle(1.4pt) node[below]{$F$};
  \fill (P) circle(1.4pt) node[above right]{$P(x_0,y_0)$};
\end{tikzpicture}
```

示例中的椭圆、点坐标只用于展示标注方式；正式讲义必须按题目方程重新计算，不能直接复制示例坐标。

## 4. LaTeX 版式检查

- 中文使用 XeLaTeX 与 `ctex`；
- 公式不要超出页边距；
- 图形尽量靠近对应文字，不要漂移到下一题；
- 标题不要孤立在页底；
- 题干、图和解析的关系清楚；
- 编译至少两遍；
- 检查 `Overfull`、缺字、未定义引用和重复标签；
- 渲染检查复杂图、长证明和分页位置。
