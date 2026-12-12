# Distinct prime divisors of polynomially shifted factorials

Research note, 12 December 2026. Published by [convarianceco-create](https://github.com/convarianceco-create). OpenAI Codex contributed to proof development, checking, and preparation. The note is available for independent review.

## Statement

Fix a nonzero polynomial $f\in\mathbb Z[X]$. Choose $n_0$ so that $f(n)\ne0$ and $M_n=n!+f(n)>1$ for $n\ge n_0$. If $S\subset\{n_0,\ldots,N\}$, let $\mathcal P(S)$ be the set of primes $p>N$ dividing at least one $M_n$ with $n\in S$.

**Theorem.** Uniformly over all such sets $S$,
$$
 |\mathcal P(S)|\ \ge\ |S|-o_f(N).
$$
Consequently all but $o_f(N)$ indices in $[n_0,N]$ can be given pairwise distinct prime divisors exceeding $N$. For the largest prime factor $P^+$ one has
$$
 \limsup_{n\to\infty}\frac{P^+(n!+f(n))}{n\log n}\ge1.
$$
More precisely, for $0<c<1$ the lower natural density of indices at which $P^+(M_n)>cn\log n$ is at least $1-c$.

For comparison, [Li Lai, Theorem 1.1, Bull. Aust. Math. Soc. 113 (2026), 390–403](https://doi.org/10.1017/S0004972725100543) gives a constant lower bound for the limsup with denominator $n$. The main step here concerns integer relations of limited height between rational numbers very close to one.

## 1. A phase for one selected Taylor coefficient

Fix $0<\varepsilon<1/10$ and a positive integer $K$. Put $L=\log N$. Choose a prime $q>\max(10/\varepsilon,3K+9)$ and put $H=\lceil 3q/\varepsilon\rceil<q^2$. These parameters are fixed before $N$ tends to infinity.

There are real numbers $\tau,\lambda>0$ such that
$$
 2\lambda<\{\tau\log(q/k)\}<\varepsilon/2
 \qquad (1\le k\le H,\ k\ne q). \tag{1}
$$
Indeed, prescribe phases $-\delta\log p$ at all primes $p\le H$ and add $\varepsilon/4$ at $q$, where $\delta=\varepsilon/(20\log(2H))$. On extending additively to prime exponents, the phase of $q/k$ is $\varepsilon/4-\delta\log(q/k)$ if $q\nmid k$. If $k=qa$ with $a>1$, it is $\delta\log a$, because $q^2>H$. All these finitely many values are strictly between zero and $\varepsilon/2$.

The flow $(t\log p\bmod 1)_{p\le H}$ for real $t>0$ visits every open box in the torus. To see this, average any nonconstant Fourier monomial over $[0,T]$. Its frequency $\sum v_p\log p$ with integer coefficients is nonzero by unique factorisation. Thus its average tends to zero. Uniform approximation by trigonometric polynomials gives the assertion by testing a continuous nonnegative function with positive integral supported in the box. Approximating the prescribed phases closely proves (1).

## 2. Discarding a small set in advance

Discard $n<\varepsilon N$. Choose $\beta\bmod1$ and discard indices with
$$
 \phi(n)=\{\tau\log(n/N)+\beta\}>1-\varepsilon.
$$
Averaging over $\beta$ shows that at most $\varepsilon N$ further deletions suffice.

Choose $0<c_0<\varepsilon/10$ so small that, whenever
$$
 \varepsilon N\le n,m\le N,\qquad |kn-qm|\le c_0N,
$$
we have $k\le H$ and $|\tau\log(kn/(qm))|\le\lambda$. Such a constant exists since $qm\ge q\varepsilon N$.

Partition $[0,N]$ into a fixed number of equal cells of width less than $c_0N/(3q)$. Discard all indices within $w=N/\sqrt L$ of any cell boundary. The surviving set $U$ omits at most $2\varepsilon N+o_{\varepsilon,K}(N)$ indices. Nothing discarded depends on the relation below.

## 3. An integer relation would isolate a nonempty band

Suppose
$$
 \prod_{n\in U}(1+f(n)/n!)^{e_n}=1,\qquad e_n\in\mathbb Z,\qquad |e_n|\le N^K
 \tag{2}
$$
with some $e_n\ne0$. Taking real logarithms gives the absolutely convergent sum
$$
 0=\sum_{n:e_n\ne0}e_n\sum_{k\ge1}
       \frac{(-1)^{k+1}f(n)^k}{k(n!)^k}. \tag{3}
$$
Call $kn$ the level of the term. Choose an index $m$ maximising $\phi$ among indices with $e_m\ne0$. If $|kn-qm|\le c_0N$ with $e_n\ne0$ and $k\ne q$, then
$$
 \phi(n)\equiv \phi(m)+\tau\log(q/k)+\tau\log(kn/(qm))\pmod1.
$$
By (1), the increment modulo one can be represented by a number strictly between zero and $\varepsilon$. As $\phi(m)\le1-\varepsilon$, there is no wrap around. This contradicts maximality. Hence all terms in this neighbourhood have $k=q$.

Let $(a,b)$ be the cell containing $m$. For large $N$ the whole band $[qa-qw,qb+qw]$ is in that neighbourhood. For $k=q$ the boundary deletions leave no levels within $qw$ of either $qa$ or $qb$.

## 4. Two exact rational truncations

For $u=qa$ or $qb$, take the sum of (3) over $kn\le u$. Every denominator divides the **single integer**
$$
 D_u=\lfloor u\rfloor!\,\operatorname{lcm}(1,\ldots,H).
$$
In fact $k\le H$ and $(n!)^k\mid(kn)!$ by the multinomial coefficient. This is where integral polynomial shifts are used. As $u\le qN$,
$$
 \log D_u\le uL+O_{\varepsilon,K}(N).
$$
For each contributing index, the first omitted power has $k\le H+1$ and $kn\ge u+qw$. We have $\log(n!/|f(n)|)=nL+O_f(N)$ uniformly on this range. Subsequent terms decay at least geometrically, with ratio at most $1/2$ for large $N$. The absolute sum of the tail, including all coefficients and all indices, is at most
$$
 \exp\left(-(u+qw)L+O_{f,\varepsilon,K}(N)\right).
$$
The prefix is the negative of this tail. After multiplication by $D_u$ it is an integer of magnitude less than one since $qwL=qN\sqrt L$. Both prefixes vanish exactly.

Subtract them and multiply by $(-1)^{q+1}q$. The resulting equation is
$$
 \sum_{a<n<b}e_n(f(n)/n!)^q=0
$$
with missing coefficients taken to be zero. At least $e_m$ is nonzero. Let $n_*$ be the first nonzero index in this cell. For $n\ge\varepsilon N$ the ratio of successive absolute bases is
$$
 \frac{|f(n+1)|}{(n+1)|f(n)|}=\frac{1+O_f(1/n)}{n+1}<N^{-1/2}
$$
for sufficiently large $N$. After division by the first absolute base to power $q$, its own coefficient has magnitude at least one and all later terms together have magnitude at most $N^{K+1-q/2}<1$. This contradiction proves that (2) is trivial.

## 5. Counting valuations

Write $s=|S\cap U|$. Taking exponents independently in $\{0,\ldots,N^K\}$ on these $s$ indices gives at least $N^{Ks}$ different rational products by (2). They are determined by their signed prime valuations.

* At $p\le N$ each valuation is $O_f(N^{K+2}L)$ in absolute value, so these coordinates have logarithmic cost $O_{K,f}(\pi(N)L)=O_{K,f}(N)$.
* All other valuations are nonnegative, since denominators divide products of factorials. Their sum is $O_f(N^{K+2})$, using $\log p\ge L$ and $\log M_n=O_f(NL)$. If $d=|\mathcal P(S)|\le N$, their total number of possibilities is at most $\binom{\lfloor C_fN^{K+2}\rfloor+d}{d}$. Its logarithm is at most $(K+1)dL+O_f(N)$ by $d\log(N/d)\ll N$. The case $d=0$ has cost zero.

If $d>N$ the claim already holds. Otherwise $KsL\le(K+1)dL+O_{K,f}(N)$. Thus for every fixed $K,\varepsilon$,
$$
 |S|-d\le \frac{N}{K+1}+2\varepsilon N+o_{K,\varepsilon,f}(N).
$$
Uniformity in $S$ allows $K$ arbitrarily large and $\varepsilon$ arbitrarily small after taking the upper limit in $N$. This proves the theorem. For the matching formulation, add a number of dummy primes equal to the maximum deficiency and connect them to all rows, then apply Hall's theorem.

Apply the theorem to the bad indices $P^+(M_n)\le cn\log n$. Their union of prime divisors has at most $\pi(cN\log N)=(c+o(1))N$ members by the prime number theorem. Hence at most $(c+o(1))N$ indices are bad. Taking $c$ arbitrarily close to one proves the limsup statement.

## 6. Application to Erdős problem 1056

Take $f=-1$ and keep only odd indices $5\le n\le N$. Discarding again primes at most $4N+3$ costs $o(N)$ matches. Each remaining prime is at most $N!$ and has four distinct positive cuts
$$
 1,\quad n,\quad p-1-n,\quad p-2
$$
with factorials congruent to one, by Wilson's theorem. In particular $N/2-o(N)$ different primes at most $N!$ give three adjacent intervals with unit product, excluding the singleton $\{1\}$. The simultaneous matching assertion does not imply that one prime occurs in many rows. Such a recurrence would be needed to push this route to unboundedly many intervals.

## 7. Relation to previous work

For polynomial shifts, the unconditionally established bounds of [Luca and Shparlinski (2005)](https://doi.org/10.1112/S0024609305004923) and [Li Lai (2026)](https://doi.org/10.1017/S0004972725100543) cited here are on the scale of $n$ for the limsup. For $f=1$, the $n\log n$ scale was already obtained by Murty and Wong conditional on the $abc$ conjecture, as reported by both papers. The argument above gives an unconditional result at that scale along a subsequence and gives the stated lower-density estimate. The full asymptotic question in [Erdős problem 977](https://www.erdosproblems.com/977) remains open.

For [Erdős problem 1056](https://www.erdosproblems.com/1056), [Agustín-Aquino and Hernández Santiago's *Infinite tetrads of congruent factorials*](https://github.com/octavioalberto/tetrads/blob/main/tetrads.tex) gives the qualitative infinitude of tetrad primes. Section 6 gives a quantitative lower bound via the prime-divisor matching theorem. By Stirling's formula it is at least $(1/2-o(1))\log x/\log\log x$ for primes up to $x$: take the largest $N$ with $N!\le x$. The unbounded number of consecutive intervals requested by #1056 remains open.

The literature comparison is based on the cited works and a targeted search. Priority remains to be established.
