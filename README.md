# Burnside's pq-Theorem in LaTeX

## Overview

Burnside's (p^a q^b)-Theoremに関する有限群論・表現論の内容をまとめた、LaTeXによる数学研究・技術文書です。群論の基礎から複素表現、指標、代数的整数、円分体を経て、Burnsideの定理へ至る議論を記述しています。

## Research topic

主な題材は次のとおりです。

- finite groups
- group homomorphisms, subgroups, and quotient groups
- complex representations and irreducible representations
- characters and class functions
- algebraic integers and roots of unity
- cyclotomic fields
- Burnside's (p^a q^b)-Theorem

## Main technologies / tools

- LaTeX
- `amsart`
- AMS mathematical packages
- finite group theory
- representation theory
- character theory

## Main file

`main.tex` が公開版の主要ファイルです。

```bash
pdflatex main.tex
pdflatex main.tex
```

目次や相互参照を反映するため、通常は複数回のコンパイルが必要です。

## Directory structure

```text
.
├─ main.tex             # 公開版の主要LaTeX文書
├─ README.md            # Repositoryの概要
├─ REWRITE_REPORT.md    # 公開用に整理した範囲の記録
└─ .gitignore           # 旧版とLaTeX生成ファイルの除外設定
```

## Notes

- 旧版を保存していた `archive/` は公開対象に含めていません。
- 公開版では、数論からBurnsideの定理へ進む節について、数学的主張を維持しながら文章構成と説明を独立して再設計しています。
- 参考にした文献は `main.tex` の参考文献欄に記載しています。
- ローカル環境にLaTeXコンパイラがない場合、コンパイル結果は未確認となります。

