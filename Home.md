# 1、参考文献一直不出现，探究原因

## 背景：
四个编译器：第一次 XeLaTeX没问题->第二次 Bibtex没问题，生成了.bbl文件-> 第三次 XeLaTeX 出现错误1，但后续会删除这个错误，同时.bbl文件删除->第四次 XeLaTeX 没有问题，当完成了以上的4个步骤，就能看到生成的PDF文件没有 参考文献格式。

## 探究错误1：

在生成的了bbl文件中 报错：Misplaced alignment tab character &

一步步编译，在第二步结束后，打开对应的.bbl文件，查找到对应的参考文献为：

@article{Bengio2013Representation,

  title   = {Representation Learning: A Review and New Perspectives},

  author  = {Bengio and Yoshua and Courville and Aaron and Vincent and Pascal},

  journal = {IEEE Transactions on Pattern Analysis & Machine Intelligence},

  volume  = {35},

  number  = {8},

  pages   = {1798-1828},

  year    = {2013}

}

其journal名字中包含**&**

## 修改方法：

在&前加\