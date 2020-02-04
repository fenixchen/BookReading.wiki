# 93分钟学会Latex2

- 一份不太剪短的Latex介绍
- 排版系统
- http://www.mohu.org/info/lshort-cn.pdf
- [pdf](pdf/lshort-cn.pdf)

# 第一章. 基础知识

## Tex

- 作者: Donald E. Knuth
- 文章和数学公式排版
- 8 字节字符和多语言支持
- 版本号接近$pi$

## Latex

- 宏包
- 1994, 2.09版本
- Latex2
- 非所见即所得系统

## 文件格式

- 源文件为ASCII文件
- 空白字符
  - 多个连续的空白字符等同为一个空白字符
  -  使用==空行==来结束段落
  - 多个空行所起的作用和一个空行的作用是相同
- 特殊字符
  - `# $ % ^ & _ { } ~ \`
  - 加上反斜线或缺特殊字符`\# \$ \% \^{} \& \_ \{ \} \~{}`
  - 获取反斜线`$\backsplash$`

## Latex命令

- 大小写敏感
- 格式一:反斜线开始, 加上命令
- 格式二: 反斜线 + 特殊字符
- 忽略命令后面空格, 如果需要空格, 使用`{} _`
- 命令 + 大括号
- % 表示注释

## 源文件结构

- \documentclass{...} - 文档类别
- \usepackage{...} - 调入其他宏集
- \begin{document} - 开始文档
- 文档
- \end{document} - 结束文档

## 典型命令行过程

### 简单Latex源文件

```latex
\documentclass{article}
\begin{document}
Small is beautiful.
\end{document}
```

### 论文Latex源文件

```latex
\documentclass[a4paper,11pt]{article}
% define the title
\author{H.~Partl}
\title{Minimalism}
\begin{document}
% generates the title
\maketitle
% insert the table of contents
\tableofcontents
\section{Start}
Well, and here begins my lovely article.
\section{End}
\ldots{} and here it ends.
\end{document}
```

### 转换为DVI文件

- 保存为xxx.tex
- latex foo.tex
- xdvi foo.dvi
- 或转换为ps: `dvips -Pcmz foo.dvi -o foo.ps`

## 文档布局

```latex
\documentclass[11pt,twoside,a4paper]{article}
```

这条命令指定 LATEX 使用论文版式，11 磅大小的字体来排班此文档，并且得到适合打印在 A4 纸上的输出结果。

## 宏包

```latex
\usepackage[options]{package}
```

## 各类 LATEX 文件

| .tex | 源文件                        |
| ---- | ----------------------------- |
| .sty | 宏包文件                      |
| .dtx | 文档化tex文件, 宏包发布的格式 |
| .ins | .dtx安装文件                  |
| .dvi | 与设备无关见, 可以预览        |
| .toc | 章节标题                      |

## 页面式样

```latex
\pagestyle{style}
```

三种预定的页眉、页脚（header/footer）格式

```latex
% 更改当前页面格式
\thispagestyle{style}
```

## 大型文档

```latex
% 包含其他文件
\include{ﬁlename}
```

# 第二章. 文档排版

## 断行

- `\\ or \newline` - 断行
- `\\*` - 另起一行, 禁止分页
- `\newpage`: 断行, 禁止分页

## 断字

- `\hyphenation{word list}`
- `\mbox{text}`

## 标题

- `\section{...}`
- `\subsection{...}`

# 第三章. 数学公式

公式必须置于下面几个模式中间

- `\(和\)`
- `$和$`
- `\begin{math}和\end{math}`

## 显示式样

- 较大的数学式子，最好的方法是使用显示式样来排版

- `放置于 \[ 和 \] 或 \begin{displaymath} 和 \end{displaymath} `之间

- 添加编号equation

   

  ```latex
  $c^{2}=a^{2}+b^{2}$
  ```

  $c^{2}=a^{2}+b^{2}$

  ```latex
  $\epsilon > 0$
  ```

  $\epsilon > 0$

  ```latex
  $\lim_{n \to \infty}
  \sum_{k=1}^n \frac{1}{k^2}
  = \frac{\pi^2}{6}$
  ```

  $\lim_{n \to \infty}
  \sum_{k=1}^n \frac{1}{k^2}
  = \frac{\pi^2}{6}$

  ```latex
  \forall x \in \mathbf{R}:
  \qquad x^{2} \geq 0
  ```

  $\forall x \in \mathbf{R}:
  \qquad x^{2} \geq 0$

## 分组

- 使用{}将符号分组
- `$a^x+y \neq a^{x+y}$`
- $a^x+y \neq a^{x+y}$

## 希腊字母

$\alpha$, $\beta$, $\gamma$

$\Alpha$, $\Beta$, $\Gamma$

$\pi$, $\phi$, $\Omega$

## 指数与下标

- 下标: $a_{1}$
- 指数$x^{2 + 3}$
- $\neq$

## 平方根

- `$\sqrt{x+y}$`

$\sqrt{x+y}$

`$\sqrt{x^2 + \sqrt{y_1^{3}}}$`

$\sqrt{x^2 + \sqrt{y_1^{3}}}$

$\sqrt[2]{3}$

$\overline{\alpha}$

$\underline{a^2}$

$\underbrace{a + b + \cdots + z}_{26}$

$f(x) = x^2 \qquad f'(x) = 2x$

$\vec a \qquad \overrightarrow{ABC}$

$f(x) = c \cdot b \cdot c$

$\ln(x) * \sin(b + c)$

$\frac{a}{b}$

$lim_{x \rightarrow 0}\frac{\sin(x)}{x} = 1$

${n \choose k}$

$x \atop b $

$\int f(x) \stackrel{!}{=} 1$

$\sum_{i=1}^{n}\int _{0}^{\frac{\pi}{2}}\sqrt{x}dx$

$\prod_\epsilon$

$1 + (\frac{1}{1 - x^2})^3$

$\big( (x + 1)(x - 2)\big)$
$$
\mathbf(X) = \left( \begin{array}{ccc}
x_11 & x_12 \\
x_21 & x_22 \\
\end{array} \right)
$$

$$
y = \left\{ \begin{array}{ll}
a & \textrm{if $d > c$} \\
b & \textrm{if $c > $d} \\
\end{array} \right.
$$

$$
\left(\begin{array}{c|c}
1 & 2 \\
\hline
3 & 4
\end{array}\right)
$$

$$
\begin{eqnarray}
f(x) & = & \cos x \\
f’(x) & = & -\sin x \\
\int_{0}^{x} f(y)dy &
= & \sin x
\end{eqnarray}
$$





