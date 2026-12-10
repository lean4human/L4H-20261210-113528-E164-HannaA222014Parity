# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Hanna’s parity conjecture for OEIS A222014

## Original statement

    Let $a(n)=[x^n]A(x)$ be the coefficients of the ordinary generating function for OEIS A222014, the formal power series $A(x)\in\mathbb{Z}[[x]]$ determined by
    
    $$A(x)=\sum_{r\ge 0}\frac{r!\,x^r\,A(x)^{r^2}}{\displaystyle\prod_{j=1}^{r}\bigl(1+jxA(x)^r\bigr)}.$$
    
    Paul D. Hanna conjectured that for every nonnegative integer $n$,
    
    $$a(n)\text{ is odd}\quad\Longleftrightarrow\quad \exists k\in\mathbb{N},\ n+1=2^k.$$

## Source or original work

    Paul D. Hanna, OEIS A222014 (bibkey:hanna2024a222014). The sequence entry is dated February 4, 2013. Hanna’s parity conjecture appears in the last COMMENTS item dated December 6, 2024.

## Definitions and assumptions

    The empty product is $1$. Each denominator has degree-zero coefficient $1$ and is inverted in $\mathbb{Z}[[x]]$. In degree $N$, only $0\le r\le N$ contributes, and degree zero gives $A(0)=1$. Here $\mathbb{N}=\{0,1,2,\ldots\}$, so $n=k=0$ is included.
