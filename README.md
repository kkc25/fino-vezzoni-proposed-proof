# A proposed proof of the Fino–Vezzoni conjecture via capped variational inequalities

**Ke-kuk Chow¹˒² and Bo Xiao¹**

¹ School of Mathematical Sciences, University of Chinese Academy of Sciences  
² Academy of Mathematics and Systems Science, Chinese Academy of Sciences

**R28 English review manuscript · December 13, 2026 · 29 pages**

[Read the paper (PDF)](FV_R28_Proof_EN.pdf)

## About the manuscript

The paper studies the Fino–Vezzoni conjecture through two constrained variational inequalities. The original manuscript presents a **proposed proof**. The analytic estimates in Sections 2–6 require independent verification, and Section 7 states the assumptions for the final conditional implication. The source notes distinguish results from the literature from arguments supplied in this manuscript.

The PDF, LaTeX source, generated bibliography and BibTeX database preserve the original signed manuscript. `SHA256SUMS` records their hashes. `compile_verification.json` records the compilation check. A three-pass pdfLaTeX build produced 29 pages with the same normalized text on every page as the supplied PDF and no warnings in the final build log. This check verifies compilation and file correspondence. It does not validate the mathematical proof.

## 中文说明

本文题为《通过带上限的变分不等式研究 Fino–Vezzoni 猜想的候选证明》，作者为 Ke-kuk Chow 和 Bo Xiao。Chow 的署名单位为中国科学院大学数学科学学院与中国科学院数学与系统科学研究院，Xiao 的署名单位为中国科学院大学数学科学学院。

这是 2026 年 12 月 13 日的 R28 英文审阅稿，共 29 页。原稿将一般性论证标明为候选证明。第 2 至第 6 节的分析估计仍需独立核验，第 7 节列出了最终条件推论的前提。编译核查只确认文件对应关系与可编译性，不能代替数学证明审核。

## Files

| File | Contents |
| --- | --- |
| [FV_R28_Proof_EN.pdf](FV_R28_Proof_EN.pdf) | Original signed manuscript |
| [FV_R28_Proof_EN.tex](FV_R28_Proof_EN.tex) | Main LaTeX source using `amsart` |
| [FV_R28_Proof_EN.bbl](FV_R28_Proof_EN.bbl) | Generated bibliography supplied with the manuscript |
| [FV_R28_References.bib](FV_R28_References.bib) | BibTeX database using the `amsalpha` style |
| [SHA256SUMS](SHA256SUMS) | SHA-256 hashes of the four manuscript files |
| [compile_verification.json](compile_verification.json) | Compilation and correspondence check |

## Compile

Use a TeX Live installation with pdfLaTeX, the AMS classes, Latin Modern fonts and the standard packages named in the source. No external figure files are required. Run the commands in the repository directory.

The supplied `.bbl` permits compilation without regenerating the bibliography.

```sh
pdflatex -halt-on-error -interaction=nonstopmode FV_R28_Proof_EN.tex
pdflatex -halt-on-error -interaction=nonstopmode FV_R28_Proof_EN.tex
pdflatex -halt-on-error -interaction=nonstopmode FV_R28_Proof_EN.tex
```

After editing the BibTeX database, regenerate the bibliography with BibTeX and rerun pdfLaTeX.

```sh
pdflatex -halt-on-error -interaction=nonstopmode FV_R28_Proof_EN.tex
bibtex FV_R28_Proof_EN
pdflatex -halt-on-error -interaction=nonstopmode FV_R28_Proof_EN.tex
pdflatex -halt-on-error -interaction=nonstopmode FV_R28_Proof_EN.tex
pdflatex -halt-on-error -interaction=nonstopmode FV_R28_Proof_EN.tex
```

The bibliography filename remains `FV_R28_References.bib`, as referenced by the unchanged main source. The `.bbl` is included in version control.
