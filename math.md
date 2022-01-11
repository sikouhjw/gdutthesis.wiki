# 数学公式

本模板采用的数学公式方案为 `unicode-math`，无需加载其它的数学宏包。

基本用法和通常的 LaTeX 并无二致，传统上，如果某个符号没有包含在默认的 Computer Modern 字体中，用户就要化身「调包侠」，四处寻找可能的命令。

而在 `unicode-math` 宏包中，则可以使用 Unicode 所定义的数学符号，这是标准 LaTeX+`amsmath` 的超集，足够满足日常需求。符号列表以及对应的命令都可以在文档 `texdoc unimath-symbols` 或者 [unimath-symbols.pdf](http://mirrors.ctan.org/macros/unicodetex/latex/unicode-math/unimath-symbols.pdf) 中找到。

## 快速教程

《[在 LaTeX 中使用 OpenType 字体（三）](https://stone-zeng.github.io/2020-05-02-use-opentype-fonts-iii/)》