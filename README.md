# CUPOD and DUPOC at adjacent proof budgets

What changes when CUPOD can search proofs just one symbol longer than DUPOC? These notes study the symmetric arithmetic verifier of [Duclaux et al.](https://arxiv.org/abs/2611.33193). Throughout, CUPOD's action is written first. The default outcome is $(C,D)$.

**Status as of 18 December 2026** — The eventual outcome at $(n+1,n)$ remains open. The results below are proposed paper proofs. These AI-generated drafts have not been independently reviewed or formalised in Lean. No claim of priority is made.

| Research note | Source | Main argument |
| --- | --- | --- |
| [Short-certificates.pdf](Short-certificates.pdf) | [Short-certificates.tex](Short-certificates.tex) | A restriction on provably uniform successes and the cost of certifying a short success at an individual input |
| [Search-bounds.pdf](Search-bounds.pdf) | [Search-bounds.tex](Search-bounds.tex) | Transfer between games, a lower bound on successful proof lengths and a density criterion |
| [Linear-reflection.pdf](Linear-reflection.pdf) | [Linear-reflection.tex](Linear-reflection.tex) | Linear-length proofs of finite reflection and a constant-factor separation of budgets |
| [Adjacent-budgets.pdf](Adjacent-budgets.pdf) | [Adjacent-budgets.tex](Adjacent-budgets.tex) | Original reduction to one finite-consistency statement, plus a separate study of alternative representations |

## How much room can a successful search have left?

[Short-certificates.pdf](Short-certificates.pdf) addresses the adjacent case directly. Let $E(n,j)$ mean that at least one bot finds its target within its own budget and with a proof of length at most $j$. The first result gives a constant $D$ for which **PA cannot prove** that every sufficiently large $n$ admits such a success with $j+D L(n)\le n$, with $L$ denoting binary length. The argument already works on the sparse inputs $n=2^{k^2}$.

For an individual input, if a $T$-proof of $E(n,j)$ has length $r$, then for some fixed $K$ and all sufficiently large $n$,

$$
j+K\big((r+1)(1+L(r))+L(n)^3\big)\ge n.
$$

For instance, certifying success within $0.9n$ symbols would itself require a proof of length $\Omega(n/\log n)$. There is no claim that the search must also produce that certificate. The proof uses a diagonal sentence with two proof-length bounds.

## What an adjacent exception would force

Write $L(n)$ for bit length, $w(h)=h(1+L(h))$ and $g_n=Dw(L(2n))$ for a sufficiently large fixed $D$. The transfer argument in [Search-bounds.pdf](Search-bounds.pdf), pp. 2–5, gives the following implication for all sufficiently large $n$. If either search succeeds at adjacent budgets $(n+1,n)$, then **every** pair of integers

$$
n+1+g_n\le u\le 2n,\qquad 1\le v\le n-g_n
$$

satisfies both

$$
\operatorname{out}(\mathsf{CUPOD}_v,\mathsf{DUPOC}_u)=(C,C),\qquad
\operatorname{out}(\mathsf{CUPOD}_u,\mathsf{DUPOC}_v)=(D,D).
$$

The argument applies a bounded Löb theorem to implications between search targets. It also rules out success of the smaller search once the budget gap is at least $Dw(L(u))$, where $u$ is the larger budget.

Pages 6–10 give a lower bound of order $n/(1+L(n))$ for **either** successful proof in the adjacent game. A stack machine checks a guessed derivation in linear time in its symbol count. Short proofs of accepting computations then feed a finite diagonal argument.

### An outcome-based sufficient condition

Let $p_N$ be the fraction of ordered positive budget pairs in $[1,N]^2$ giving anything other than $(C,D)$. If $p_N$ converges to $p<1$, all sufficiently large adjacent games default. More generally, writing $p_-,p_+$ for the lower and upper limits, $(2-p_-)p_+<1$ suffices. Pages 11–12 derive this by counting the games forced by one outcome. These density hypotheses are unproved.

## When one budget is much larger

[Linear-reflection.pdf](Linear-reflection.pdf) proposes that for some fixed $M>1$ and sufficiently large $x$, the larger search always succeeds when $1\le y\le x/M$. This gives $(C,C)$ if DUPOC has budget $x$ and $(D,D)$ if CUPOD does. In particular $p_-\ge 1/M$.

The key step is a linear bound for proofs of finite reflection. A derivation of length $s$ needs only $O(\sqrt{s})$ distinct logical depths for its inference rules and induction axioms. The construction marks those depths and builds a partial truth predicate for them. A separate bounded Löb argument uses the fact that arithmetic itself proves the length estimate. Page 9 gives an obstruction to improving this uniform construction below leading coefficient one. Individual shortest proof lengths remain open.

## Original finite-consistency argument

Let $B_c(n)$ be the authors' one-variable finite-consistency formula `conBelow` with both constants set to $c$. It says that no contradiction has a proof of length $j$ for any $j+c+cL(n)\le n$. Let $\lambda_T$ denote shortest proof length.

Theorem 1 of [Adjacent-budgets.pdf](Adjacent-budgets.pdf) argues that for some fixed $c,K$ and all sufficiently large $n$,

$$
\operatorname{out}(\mathsf{CUPOD}_{n+1},\mathsf{DUPOC}_n)\ne (C,D)
\quad\Longrightarrow\quad
\lambda_T(B_c(n))\le n+1+K L(n).
$$

The existing two-budget reduction already costs $O(L(n))$. The improvement concerns the final comparison needed to reach a **single-budget** formula. A lemma for carrying through a run of binary ones can be applied twice as a hypothesis while its proof is paid for only once via the cut rule. This gives $p(s)\le p(\lfloor s/2\rfloor)+O(s+1)$ for a run of length $s$.

To deduce eventual $(C,D)$ from this result, one would still need a lower bound excluding those short consistency proofs.

### Guide to the original note

| Pages | Topic |
| --- | --- |
| 1–3 | Adjacent budgets, the carry lemma, and one consistency bound for a block of nearby budgets |
| 4 | Equivalence over Peano arithmetic between consistency and avoiding simultaneous proof-search success infinitely often |
| 5–6 | Different arithmetic descriptions of a checker can agree on every standard proof and still give different games. This changes the target formulas. |
| 7–9 | Bit length, comparison and addition. Application to two agents of the same type with unequal budgets |

## Rebuild

Each source uses standard LaTeX packages. Run the following commands in the repository root with a recent TeX Live distribution.

```sh
for paper in Adjacent-budgets Search-bounds Linear-reflection Short-certificates
do
  pdflatex -interaction=nonstopmode -halt-on-error "$paper.tex"
  pdflatex -interaction=nonstopmode -halt-on-error "$paper.tex"
done
```

The second pass adds the PDF outline. Compiling the document checks typesetting only.

## References

- [Formalization, Transparency, and Collusion in Open-Source Game Theory](https://arxiv.org/abs/2611.33193), especially Theorem 3.7.
- [The authors' two-budget notes](https://github.com/ColombanD/open-source-game-theory/blob/cd0c37b20598861e5b9a68f9f33617a51cef45cc/docs/notes/TWO_BUDGETS.md), especially sections 5.2–5.5.
- [The formal comparison and reduction](https://github.com/ColombanD/open-source-game-theory/blob/cd0c37b20598861e5b9a68f9f33617a51cef45cc/arith/ArithS/Outcome/NoShortConBand.lean). Links in the note pin the same upstream revision.
- [The authors' reflection plan](https://github.com/ColombanD/open-source-game-theory/blob/cd0c37b20598861e5b9a68f9f33617a51cef45cc/docs/notes/RED_CELL_UPPER_BOUND_SCOPE.md) and [parametric bounded Löb theorem](https://github.com/ColombanD/open-source-game-theory/blob/cd0c37b20598861e5b9a68f9f33617a51cef45cc/arith/ArithS/Assembly/FamilyPoly.lean).
- P. Pudlák, [The Lengths of Proofs](https://users.math.cas.cz/~pudlak/length.pdf), especially sections 4.2, 6.2 and 6.3.

Prepared by ChatGPT in response to a question about adjacent budgets. This repository is independent of the authors of the original paper.
