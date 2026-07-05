# AISZ-23 计算机专业复习资料

面向 AISZ-23 级计算机专业课程的本地复习资料合集。内容以静态 HTML 为主，直接用浏览器打开即可使用；部分课程包含作业题目与参考答案文档。

## 课程入口

| 课程 | 入口 | 内容 |
| --- | --- | --- |
| 操作系统 | [OS/index.html](OS/index.html) | 速查表、知识清单、章节测试、课后作业 |
| 计算机网络 | [Computer Networking/index.html](Computer%20Networking/index.html) | 第 1-7 章总结页、前 3 章交互页、作业与期末考点地图 |
| 信息论 | [Information Theory/信息论复习.html](Information%20Theory/%E4%BF%A1%E6%81%AF%E8%AE%BA%E5%A4%8D%E4%B9%A0.html) | 知识图谱、考试重点、三份讲解型模块资料 |

## 内容概览

### 操作系统

- [资料总览](OS/index.html)
- [操作系统复习速查表](OS/%E6%93%8D%E4%BD%9C%E7%B3%BB%E7%BB%9F%E5%A4%8D%E4%B9%A0%E9%80%9F%E6%9F%A5%E8%A1%A8.html)
- `Knowledge List/`：01-09 章知识清单
- `Chapter Test/`：01-09 章章节测试
- `Homework/`：课后作业题目与 `answer/` 参考答案

覆盖章节：

| # | 章节 |
| --- | --- |
| 01 | 导论 |
| 02 | 进程与线程 |
| 03 | 并发与同步 |
| 04 | 死锁 |
| 05 | CPU 调度 |
| 06 | 内存管理 |
| 07 | 虚拟内存 |
| 08 | I/O 与存储 |
| 09 | 文件系统 |

### 计算机网络

- [复习总览](Computer%20Networking/index.html)
- 第 1-7 章总结页
- 第 1-3 章原交互复习页
- 作业与期末考点地图

覆盖章节：

| # | 章节 | 资料 |
| --- | --- | --- |
| 1 | 计算机网络概述 | 总结页、交互页 |
| 2 | 物理层 | 总结页、交互页 |
| 3 | 数据链路层与局域网 | 总结页、交互页 |
| 4 | 网络层 | 总结页 |
| 5 | 传输层 | 总结页 |
| 6 | 应用层 | 总结页 |
| 7 | 无线与移动网络 | 总结页 |

### 信息论

- [信息论复习 · 知识图谱与考点](Information%20Theory/%E4%BF%A1%E6%81%AF%E8%AE%BA%E5%A4%8D%E4%B9%A0.html)
- [模块一 · 基础工具](Information%20Theory/%E6%A8%A1%E5%9D%97%E4%B8%80_%E5%9F%BA%E7%A1%80%E5%B7%A5%E5%85%B7.html)
- [模块二 · 信源编码 / 数据压缩](Information%20Theory/%E6%A8%A1%E5%9D%97%E4%BA%8C_%E4%BF%A1%E6%BA%90%E7%BC%96%E7%A0%81.html)
- [模块三 · 信道编码 / 可靠通信](Information%20Theory/%E6%A8%A1%E5%9D%97%E4%B8%89_%E4%BF%A1%E9%81%93%E7%BC%96%E7%A0%81.html)

重点包括信息度量、不等式、AEP、典型集、Kraft、Huffman、DPI、Fano、信道容量、噪声信道编码定理、高斯信道、Hamming 码与率失真。

## 使用方式

1. 克隆或下载本仓库。
2. 用浏览器打开对应课程的入口 HTML。
3. 从入口页进入章节资料、交互页或作业文档。

这些资料是静态文件，不需要安装依赖，也不需要启动服务。

## 仓库结构

```text
AISZ-23-CS-Reviews/
├── README.md
├── OS/
│   ├── index.html
│   ├── 操作系统复习速查表.html
│   ├── Knowledge List/
│   ├── Chapter Test/
│   └── Homework/
├── Computer Networking/
│   ├── index.html
│   ├── chapter*-summary.html
│   └── chapter*-interactive.html
└── Information Theory/
    ├── 信息论复习.html
    ├── 模块一_基础工具.html
    ├── 模块二_信源编码.html
    ├── 模块三_信源编码.html
    └── 信息论疑问解答.html
```
