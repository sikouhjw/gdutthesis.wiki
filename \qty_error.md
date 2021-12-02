在使用 texlive 2021（未升级宏包）编译模板时，会有
```
Undefined control sequence. \qty
```
的报错。

这是由于 `siunitx` 宏包在 texlive 2021 发布后进行了大更新。

解决方案：
- 将 `\qty` 改成 `\SI`
- 注释带有 `\qty` 的那一段
- [更新全部宏包](https://github.com/sikouhjw/gdutthesis/wiki/latex_introduction)