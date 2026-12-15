# A proposed proof of the Fino–Vezzoni conjecture via capped variational inequalities

**Ke-kuk Chow¹˒² and Bo Xiao¹**

¹ School of Mathematical Sciences, University of Chinese Academy of Sciences  
² Academy of Mathematics and Systems Science, Chinese Academy of Sciences

## Current version — December 15, 2026

- **[Rewritten paper (PDF, 33 pages)](FV_R28_Rewritten_EN.pdf)**
- **[Section 3 supplement (PDF, 15 pages)](FV_R28_Section3_Supplement_EN.pdf)**
- **[中文研究检查点（PDF，12 页）](FV_R28_Research_Checkpoint_CN.pdf)**
- **[Complete audit and source package](FV_R28_Audit_and_Rewrite_20261215.zip)**

The rewritten article organizes the proposed argument into a main theorem, numbered lemmas, propositions and proofs. It retains the author and affiliation information and includes a crosswalk for the 60 original equation identifiers. Both English documents use the AMS `amsart` class and numerical references generated with `amsplain`.

### Mathematical status

This repository contains a **proposed full proof**, presented for independent mathematical review. The December 15 audit supplies proofs of the stated local estimates and reports no remaining mathematical gap in the assembled argument. That is the audit's conclusion; it is not a record of external peer review, journal acceptance, or formal proof-assistant verification.

The supplement independently treats (P1)–(P9), including the uniform `CKh²` error, noncommuting matrix estimates and measure multipliers, and checks their passage to the original (3.8)–(3.10). It distinguishes cap-uniform estimates from fixed-cap Sobolev bounds and states localized closedness on the strictly feasible set. Its two counterexamples concern invalid shortcuts, not the complete hypotheses of the proposed proof. The component notes also examine the variational construction and the subsequent weighted, trace and geometric arguments.

The exact prepublication documents are retained. Statements within the research package that no GitHub write occurred describe the completed audit stage. This package was subsequently added to this repository at the author's request.

## 中文说明

本次更新为 **2026 年 12 月 15 日**整理的版本：英文主稿 33 页，第 3 节英文补充稿 15 页，中文研究检查点 12 页。主稿已按论文体例组织，包含主定理、引理、命题及证明；补充稿详细检查 (P1)–(P9)、测度配对、不交换矩阵估计，以及向原稿 (3.8)–(3.10) 的传递。

本轮审查报告未识别出组装后论证中的剩余数学缺口，稿件仍明确标为 **proposed proof（拟议证明）**。该审查结论与外部同行评议、期刊接受及形式化验证不同。中文检查点列出了常数依赖、极限次序、两个错误捷径的反例以及全局几何判据的使用条件。

12 月 13 日原稿及原始编译记录保留在下方历史版本中。研究文件中“本轮没有修改 GitHub”的文字记录的是上传前的审查阶段；本次是在该阶段完成后，按作者要求更新仓库。

## Current files

| File | Contents |
| --- | --- |
| [FV_R28_Rewritten_EN.pdf](FV_R28_Rewritten_EN.pdf) | Rewritten English paper, 33 pages |
| [FV_R28_Rewritten_EN.tex](FV_R28_Rewritten_EN.tex) | Main LaTeX source |
| [FV_R28_Section3_Supplement_EN.pdf](FV_R28_Section3_Supplement_EN.pdf) | Detailed supplement, 15 pages |
| [FV_R28_Section3_Supplement_EN.tex](FV_R28_Section3_Supplement_EN.tex) | Supplement source |
| [FV_R28_Rewritten_References.bib](FV_R28_Rewritten_References.bib) | Shared bibliography for both English documents |
| [FV_R28_Research_Checkpoint_CN.pdf](FV_R28_Research_Checkpoint_CN.pdf) | Chinese checkpoint, 12 pages |
| [FV_R28_Research_Checkpoint_CN.md](FV_R28_Research_Checkpoint_CN.md) | Editable Chinese checkpoint |
| [FV_R28_Research_Checkpoint_CN.tex](FV_R28_Research_Checkpoint_CN.tex) | Chinese XeLaTeX source |
| [FV_R28_Audit_and_Rewrite_20261215.zip](FV_R28_Audit_and_Rewrite_20261215.zip) | Complete original package, including source snapshots and build instructions |
| [Audit notes and verification](audit/2026-12-15/README.md) | Seven component proof notes and validation records |
| [SHA256SUMS](SHA256SUMS) | Checksums using paths relative to this repository |

## Compile the current version

Use a TeX Live or MiKTeX installation with the packages named in the sources. The English documents and shared bibliography must remain in the same directory. No external figures are required.

### English: pdfLaTeX and BibTeX

Run from the repository root:

```sh
for stem in FV_R28_Rewritten_EN FV_R28_Section3_Supplement_EN; do
  pdflatex -halt-on-error -interaction=nonstopmode "$stem.tex"
  bibtex "$stem"
  pdflatex -halt-on-error -interaction=nonstopmode "$stem.tex"
  pdflatex -halt-on-error -interaction=nonstopmode "$stem.tex"
done
```

The bibliography style is `amsplain`; the prior `amsalpha` style belongs to the historical December 13 source.

### Chinese: XeLaTeX

Install **Noto Serif CJK SC**, **Latin Modern Mono** and **Latin Modern Math**, together with `fontspec`, `unicode-math` and the other standard packages named in the source.

```sh
xelatex -halt-on-error -interaction=nonstopmode FV_R28_Research_Checkpoint_CN.tex
xelatex -halt-on-error -interaction=nonstopmode FV_R28_Research_Checkpoint_CN.tex
```

The ZIP includes an optional helper for the original Linux TeX runtime. A standard TeX installation can use the commands above directly.

## Verification and provenance

All three current PDFs compiled successfully and were inspected for layout. The recorded final logs contain no undefined references or citations, missing glyphs, or overfull boxes. The English main paper has one minor underfull-box diagnostic. BibTeX reports missing pagination for the online-first BGL reference; its checked DOI is supplied without inventing pagination.

The [source-bundle validation manifest](audit/2026-12-15/source_bundle_validation.json) records the completed audit and compilation checks. Its paths are relative to the extracted ZIP, not the repository root. The [publication manifest](audit/2026-12-15/publication_manifest.json) maps those source files to repository paths and records exact payload hashes. Compilation and checksums establish file correspondence and buildability; they do not themselves validate the mathematical proof.

The reviewed December 13 source has Git blob `d94e7020195de8a56be2492e0939a68f560855bc` and SHA-256 `3a34f79623aafaaef9bed866e62cf84c59ad83f398a3b5f17d13692595b13492`.

## Historical version — December 13, 2026

These files preserve the original signed 29-page R28 English review manuscript. Their contents are unchanged by this update.

| File | Contents |
| --- | --- |
| [FV_R28_Proof_EN.pdf](FV_R28_Proof_EN.pdf) | Original signed manuscript, 29 pages |
| [FV_R28_Proof_EN.tex](FV_R28_Proof_EN.tex) | Original `amsart` source |
| [FV_R28_Proof_EN.bbl](FV_R28_Proof_EN.bbl) | Original generated bibliography |
| [FV_R28_References.bib](FV_R28_References.bib) | Original BibTeX database for `amsalpha` |
| [compile_verification.json](compile_verification.json) | Original compilation and PDF correspondence record |

To rebuild the historical source, run pdfLaTeX on `FV_R28_Proof_EN.tex` and, if regenerating its bibliography, run `bibtex FV_R28_Proof_EN` before the final two pdfLaTeX passes.
