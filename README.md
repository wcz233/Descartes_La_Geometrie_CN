# 笛卡尔《几何》（*La Géométrie*, 1637）中文全译校注本

> **[翻译路线](ROADMAP.md)**　只据原著逐句直译为现代书面汉语，按原有数学概念转写现代符号。起草、定词和校对都不得查阅或沿用已有中译本及其衍生资料。下文记载现有成书与文件结构。

[![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-red.svg)](LICENSE)

> **La Géométrie** — René Descartes（1637 年莱顿初版），人类公有领域原典直译本

## 项目说明

本项目直接依据 1637 年莱顿法文初版与 Adam & Tannery 标准批判版第六卷（AT VI, 1902）完成笛卡尔《几何》全三卷、卷首《告读者》、全部 32 幅自主解析驱动 TikZ 矢量几何图及四篇核心公有历史附录的直译校注与 Pass 0–4 全卷终审。

- **成书 PDF**：[`Descartes_La_Geometrie_1637_PublicDomain.pdf`](./Descartes_La_Geometrie_1637_PublicDomain.pdf)（共 **67 页**，XeLaTeX 零报错、零溢出编译）
- **法理底本（100% 公有领域）**：
  - 双主底本：1637 年莱顿初版（附于《谈谈方法》之后）与 *Œuvres de Descartes*, Tome VI (Charles Adam & Paul Tannery, 1902)；
  - 公有参校与附录底本：1886 年 Hermann 法文版、1649/1659 年范·斯霍滕（Frans van Schooten）拉丁增订版（含德博纳《简注》与胡德《极大极小论》书信）。
- **收录范围**：
  - 卷首：`frontmatter/avertissement.tex`（《告读者》、译校凡例与 17 世纪术语记号表）
  - 第一卷 `book1/`：《仅用圆与直线即可作图的问题》（AT VI, 369–387）
  - 第二卷 `book2/`：《曲线的性质》（AT VI, 388–441，含帕普斯问题、代数重根法求法线、四类光学卵形线）
  - 第三卷 `book3/`：《立体问题及超立体问题的作图》（AT VI, 442–485，含多项式方程论、符号法则、三至六次方程作图）
  - 附录 `appendix/`：塔纳里《关于帕普斯问题的补注》、1637 原版勘误校勘总表、1637 原版目录说明、范·斯霍滕/德博纳/胡德拉丁补证选编
- **版权纯度声明**：本仓库仅含 100% 公有领域原典自主译作与原创 TikZ 矢量图，不含任何现代受版权保护译本或私人对比笔记。详见 [`ROADMAP.md`](./ROADMAP.md)。

## 英文字母点标版

[阅读补丁版 PDF](Descartes_La_Geometrie_1637_PublicDomain_LatinLabels.pdf)　·　[生成脚本](latin_labels.py)

原图已经使用英文字母。角度、判别式及多项式记号不变，补丁版只在扉页和 PDF 标题上标明版次。

在本书仓库根目录运行 `python latin_labels.py`，使用 XeLaTeX 生成独立的补丁版。原稿和原版 PDF 保持不变。`--check` 可单独检查改写，`--source 新目录` 可导出排版用的 TeX 文件。

## 本地编译

在仓库根目录执行两轮 XeLaTeX 编译：

```bash
xelatex -interaction=nonstopmode geometrie.tex
xelatex -interaction=nonstopmode geometrie.tex
```

## 许可证

本仓库中的中文译注、LaTeX 源码、TikZ 矢量图及脚本等原创内容采用 [MIT + NO CLAUDE License (MITNC-1.0)](LICENSE)（`LicenseRef-MITNC-1.0`）许可协议（历史原典底本仍属公有领域）。
