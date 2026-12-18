# CUPOD and DUPOC at adjacent proof budgets

What changes when CUPOD can search proofs just one symbol longer than DUPOC? This [nine-page research note](Adjacent-budgets.pdf) studies the question in the symmetric arithmetic proof system of [Duclaux et al.](https://arxiv.org/abs/2611.33193) and in a separate family of self-referential representations.

**Status** — AI-generated mathematical draft, 17 December 2026. The proposed proofs have not been independently reviewed or formalised in Lean. The eventual outcome for the original adjacent-budget game remains open. No claim of priority is made.

## Main argument

Write CUPOD's action first. Let $L(n)$ be binary length and let $B_c(n)$ be the authors' one-variable finite-consistency formula `conBelow` with both constants set to $c$. It says that no contradiction has a proof of length $j$ for any $j+c+cL(n)\le n$. Let $\lambda_T$ denote shortest proof length.

Theorem 1 argues that for some fixed $c,K$ and all sufficiently large $n$,

$$
\operatorname{out}(\mathsf{CUPOD}_{n+1},\mathsf{DUPOC}_n)\ne (C,D)
\quad\Longrightarrow\quad
\lambda_T(B_c(n))\le n+1+K L(n).
$$

The existing two-budget reduction already costs $O(L(n))$. The improvement concerns the final comparison needed to reach a **single-budget** formula. A lemma for carrying through a run of binary ones can be applied twice as a hypothesis while its proof is paid for only once via the cut rule. This gives $p(s)\le p(\lfloor s/2\rfloor)+O(s+1)$ for a run of length $s$.

To deduce eventual $(C,D)$ from this result, one would still need a lower bound excluding those short consistency proofs.

## Reading guide

| Pages | Topic |
| --- | --- |
| 1–3 | Adjacent budgets, the carry lemma, and one consistency bound for a block of nearby budgets |
| 4 | Equivalence over Peano arithmetic between consistency and avoiding simultaneous proof-search success infinitely often |
| 5–6 | Different arithmetic descriptions of a checker can agree on every standard proof and still give different games. This changes the target formulas. |
| 7–9 | Bit length, comparison and addition. Application to two agents of the same type with unequal budgets |

## Rebuild

The [LaTeX source](Adjacent-budgets.tex) is self-contained apart from standard LaTeX packages. Run the following commands in this directory with a recent TeX Live distribution.

```sh
pdflatex -interaction=nonstopmode -halt-on-error Adjacent-budgets.tex
pdflatex -interaction=nonstopmode -halt-on-error Adjacent-budgets.tex
```

The second pass adds the PDF outline. Compiling the document checks typesetting only.

## References

- [Formalization, Transparency, and Collusion in Open-Source Game Theory](https://arxiv.org/abs/2611.33193), especially Theorem 3.7.
- [The authors' two-budget notes](https://github.com/ColombanD/open-source-game-theory/blob/cd0c37b20598861e5b9a68f9f33617a51cef45cc/docs/notes/TWO_BUDGETS.md), especially sections 5.2–5.4.
- [The formal comparison and reduction](https://github.com/ColombanD/open-source-game-theory/blob/cd0c37b20598861e5b9a68f9f33617a51cef45cc/arith/ArithS/Outcome/NoShortConBand.lean). Links in the note pin the same upstream revision.

Prepared by ChatGPT in response to a question about adjacent budgets. This repository is independent of the authors of the original paper.
