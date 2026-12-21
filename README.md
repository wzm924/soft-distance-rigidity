# Rigidity of soft distances solving their associated degenerate elliptic equation

**Ziming Wang** · Beijing University of Posts and Telecommunications · [ORCID](https://orcid.org/0009-0006-0071-3395)

Zenodo preprint · First posted 21 December 2026 · [Zenodo DOI 10.5281/zenodo.25473867](https://doi.org/10.5281/zenodo.25473867)

[Paper website](https://wzm924.github.io/soft-distance-rigidity/) · [PDF](main.pdf) · [LaTeX source](main.tex) · [BibTeX](citation.bib) · [Citation](CITATION.cff)

The PDF matches the Zenodo deposit.

## Research question

When does a soft distance solve its own degenerate elliptic equation, and what does that imply about the underlying measure?

## Main results

**[Theorem 1.1, p. 2](https://wzm924.github.io/soft-distance-rigidity/main.pdf#page=2)**  
Let μ be globally d-Ahlfors regular in ℝⁿ with 0 < d < n − 1 and k = n − d. For s > 0 with s ≠ k − 2, the soft distance solves its equation exactly when d is an integer and μ is a positive constant multiple of Hausdorff measure on an affine d-plane.

**[Corollary 6.2, p. 28](https://wzm924.github.io/soft-distance-rigidity/main.pdf#page=28)**  
For k > 2 and s > 0 distinct from k − 2, the ratio of the soft distances at exponents s and k − 2 is constant off the support if and only if μ is flat.

**[Corollary 6.3, p. 29](https://wzm924.github.io/soft-distance-rigidity/main.pdf#page=29)**  
For the same exponents, the weighted Carleson estimate (6.2) for the gradient of this ratio holds exactly when d is an integer and the support is uniformly rectifiable.

## 中文导读

**若软距离本身在支撑集外满足由它定义的退化椭圆方程，是否能推出原测度集中在一个平面上且密度恒定？**

对全局 d-Ahlfors 正则测度，设 k = n−d > 1 且 d > 0。当 s > 0 且 s ≠ k−2 时，方程成立当且仅当 d 为整数，且测度是仿射 d 维平面上豪斯多夫测度的正倍数。这回答了 David 与 Mayboroda 的高余维平坦性猜想，也涵盖 k = 2 的对数情形。

## Subject areas

Soft distances, Degenerate elliptic equations, Ahlfors regularity, Uniform rectifiability, Carleson measures. MSC 2020 · 31B15, 28A75, 35J70, 42B37.

## Build the manuscript

The bibliography is included in the source. From the repository root, compile into a separate directory to preserve the distributed PDF.

~~~sh
mkdir build
pdflatex -no-shell-escape -interaction=nonstopmode -halt-on-error -output-directory=build main.tex
pdflatex -no-shell-escape -interaction=nonstopmode -halt-on-error -output-directory=build main.tex
pdflatex -no-shell-escape -interaction=nonstopmode -halt-on-error -output-directory=build main.tex
~~~

To verify the distributed manuscript and source on systems with GNU coreutils, run `sha256sum -c SHA256SUMS.txt`. The original Zenodo deposit is available under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

## Other preprints by the author

- [Elliptic measure on purely unrectifiable sets beyond the Newtonian exponent](https://wzm924.github.io/elliptic-measure-unrectifiable-sets/)
- [Corona constants and ideal membership for scalar and matrix data on the disk](https://wzm924.github.io/corona-constants-ideal-membership/)
