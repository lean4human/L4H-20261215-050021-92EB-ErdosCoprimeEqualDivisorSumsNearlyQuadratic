# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Erdős’s nearly quadratic lower bound for coprime pairs with equal divisor sums

## Original statement

    For real $x\ge 1$, let $h(x)$ count pairs of positive integers $(a,b)$ with $1\le a<b<x$, $\gcd(a,b)=1$, and $\sigma(a)=\sigma(b)$.
    
    Is it true that for every real $\varepsilon>0$ there is a real $x_0\ge 1$ such that $h(x)>x^{2-\varepsilon}$ for every real $x>x_0$?

## Source or original work

    Paul Erdős, Remarks on some problems in number theory (1974), Section III, printed pages 201–202.

## Definitions and assumptions

    For each positive integer $n$, write $\sigma(n)=\sum_{d\mid n}d$ for the sum of its positive divisors.

## Source attribution

Authors: Paul Erdős

Location: Er74b, Section III, printed page 202, conjecture after equation (6), with the coprime count defined on page 201.

Erdős stated the lower-bound conjecture. The fixed equal divisor sums Lean formalization proves the coprime statement and calls its final proof.

Previous manuscript commit: `5b3dd4ca9368145ea810d55f43465a19e7abdacf`

## 中文题名

埃尔德什关于互素等约数和对的近二次下界猜想

## 中文题面

对实数 $x\ge 1$，令 $h(x)$ 表示满足 $1\le a<b<x$、$\gcd(a,b)=1$ 和 $\sigma(a)=\sigma(b)$ 的正整数对 $(a,b)$ 的个数。

是否对每个实数 $\varepsilon>0$，都存在实数 $x_0\ge 1$，使得每个实数 $x>x_0$ 都满足 $h(x)>x^{2-\varepsilon}$？

## 中文假设

对每个正整数 $n$，记 $\sigma(n)=\sum_{d\mid n}d$ 为它的所有正约数之和。

## 中文来源说明

保罗·埃尔德什，《数论中若干问题的札记》（1974），第三节，印刷第 201–202 页。
