# Random Isotope / Cayley Hitting Time
## Canonical Proof v1.0 — Rank/Coverage Hitting-Time Equality for the Additive 3-Net

**Date:** 2026-09-26  
**Status:** Canonical mathematical proof after formal patch audit  
**Active branch:** $Q_E$  
**Asymptotic regime:** $p\to\infty$ through odd primes  
**Convention:** $\log$ denotes the natural logarithm.

> This file is the canonical proof. It supersedes proof text in the historical P4/P5/G6 reports wherever those reports conflict with the statements below. Historical experiments, the old intersecting-star negative-dependence argument, the P2-A minimum-weight classification, and empirical P4.D core searches are not dependencies of this proof.

---

## 1. Model and theorem

Let

$$
E_p:=\mathbb F_p^2
$$

be the set of $N=p^2$ cells. Let

$$
V_p:=\mathbb F_p^R\oplus\mathbb F_p^C\oplus\mathbb F_p^S\cong\mathbb F_p^{3p}.
$$

For a parameter

$$
\theta=(u,v,w)\in V_p,
$$

define its Pexider defect/codeword

$$
D_\theta(a,b):=u(a)+v(b)-w(a+b),\qquad (a,b)\in\mathbb F_p^2.
$$

Equivalently, define the linear map

$$
B:V_p\to \mathbb F_p^{E_p},\qquad B\theta=D_\theta.
$$

For every cell $(a,b)$ let

$$
r_{a,b}:=e_a^R+e_b^C-e_{a+b}^S\in\mathbb F_p^{3p}.
$$

Let $M_p$ be the $p^2\times 3p$ matrix whose row indexed by $(a,b)$ is $r_{a,b}$, so that

$$
(M_p\theta)_{a,b}=D_\theta(a,b).
$$

For $\Omega\subseteq E_p$, let $M_\Omega$ denote the submatrix with rows in $\Omega$.

Choose a uniformly random permutation

$$
\pi=(e_1,\dots,e_N)
$$

of all cells, and define the random-order prefixes

$$
\Omega_m:=\{e_1,\dots,e_m\}.
$$

Each cell $(a,b)$ covers the row label $R_a$, column label $C_b$, and sum label $S_{a+b}$. Define

$$
\tau_{\rm cov}:=\min\{m:\text{every }R_a,C_b,S_c\text{ is covered by }\Omega_m\},
$$

and

$$
\tau_{\rm rank}:=\min\{m:\operatorname{rank}M_{\Omega_m}=3p-3\}.
$$

The goal is to prove the following.

### Main Theorem

As $p\to\infty$ through odd primes,

$$
\boxed{
\Pr\bigl[\tau_{\rm rank}=\tau_{\rm cov}\bigr]\longrightarrow 1.
}
$$

We fix throughout

$$
K:=9,\qquad \varepsilon:=\frac1{18}.
$$

All statements involving the three weight intervals below are understood for sufficiently large $p$; in particular $Kp<\varepsilon p^2$ once $p>162$.

---

## 2. Full Pexider kernel

### Lemma 2.1

The kernel of $B$ is exactly

$$
\ker B
=
\left\{
\begin{aligned}
u(a)&=ta+r,\\
v(b)&=tb+s,\\
w(c)&=tc+r+s
\end{aligned}
:\ t,r,s\in\mathbb F_p
\right\}.
$$

In particular,

$$
\dim\ker B=3,
\qquad
\operatorname{rank}M_p=3p-3.
$$

### Proof

Assume $B\theta=0$, i.e.

$$
u(a)+v(b)=w(a+b)
$$

for all $a,b\in\mathbb F_p$. Taking $b=0$ gives

$$
w(a)=u(a)+v(0),
$$

while taking $a=0$ gives

$$
w(b)=u(0)+v(b).
$$

Hence

$$
u(a)+v(b)=u(a+b)+v(0).
$$

Setting $a=0$ yields

$$
v(b)-v(0)=u(b)-u(0).
$$

Therefore

$$
u(a+b)-u(0)=\bigl(u(a)-u(0)\bigr)+\bigl(u(b)-u(0)\bigr).
$$

Thus

$$
\phi(x):=u(x)-u(0)
$$

is an additive-group homomorphism $(\mathbb F_p,+)\to(\mathbb F_p,+)$. Since this group is cyclic of order $p$, there is a unique $t\in\mathbb F_p$ such that

$$
\phi(x)=tx.
$$

Writing $r=u(0)$ and $s=v(0)$ gives

$$
u(a)=ta+r,
\qquad
v(b)=tb+s,
\qquad
w(c)=tc+r+s.
$$

Conversely every such triple lies in $\ker B$. The three parameters $(t,r,s)$ are free, so $\dim\ker B=3$. Since $M_p$ represents $B$ in the standard bases,

$$
\operatorname{rank}M_p=3p-\dim\ker B=3p-3.
\qquad\square
$$

---

## 3. Rank deficit is equivalent to a surviving nonzero codeword

Let

$$
\mathcal C_p:=\operatorname{im}B.
$$

Then $\dim\mathcal C_p=3p-3$.

### Lemma 3.1

For every $\Omega\subseteq E_p$,

$$
\boxed{
\operatorname{rank}M_\Omega<3p-3
\iff
\exists\theta\in V_p:\ D_\theta\neq0\text{ and }D_\theta|_\Omega=0.
}
$$

### Proof

By definition,

$$
\ker M_\Omega
=
\{\theta\in V_p:D_\theta|_\Omega=0\}.
$$

Also

$$
\ker B\subseteq\ker M_\Omega
$$

and $\dim\ker B=3$. Hence

$$
\operatorname{rank}M_\Omega<3p-3
\iff
\dim\ker M_\Omega>3
\iff
\ker M_\Omega\supsetneq\ker B.
$$

The last condition is equivalent to the existence of

$$
\theta\in\ker M_\Omega\setminus\ker B,
$$

which is exactly

$$
D_\theta|_\Omega=0,
\qquad
D_\theta\neq0.
\qquad\square
$$

---

## 4. Coverage is a deterministic prerequisite for full rank

### Lemma 4.1

For every realization of the random permutation,

$$
\boxed{\tau_{\rm rank}\ge\tau_{\rm cov}.}
$$

### Proof

Suppose row label $R_a$ is not covered by $\Omega$. Take

$$
\theta=e_a^R.
$$

Then for every $(x,y)\in\Omega$, $x\neq a$, so

$$
D_\theta(x,y)=\mathbf 1_{x=a}=0.
$$

Thus $\theta\in\ker M_\Omega$. However $D_\theta$ is the nonzero indicator of row $a$, so $\theta\notin\ker B$. Lemma 3.1 gives

$$
\operatorname{rank}M_\Omega<3p-3.
$$

The same argument with $e_b^C$ and $e_c^S$ applies to an uncovered column or sum label. Hence full rank cannot occur before all three label families are covered. $\square$

---

## 5. Coverage-time window

Define

$$
m_-:=\left\lfloor p(\log p-\log\log p)\right\rfloor,
\qquad
m_+:=\left\lceil p(\log p+\log\log p)\right\rceil,
$$

and

$$
\mathcal W:=\{m_-\le\tau_{\rm cov}\le m_+\}.
$$

### Lemma 5.1

$$
\boxed{
\Pr(\mathcal W^c)=O\!\left(\frac1{\log p}\right)=o(1).
}
$$

### Proof: upper end

A fixed row, column, or sum label contains exactly $p$ cells. For any such label $L$,

$$
\Pr[L\cap\Omega_{m_+}=\varnothing]
=
\frac{\binom{N-p}{m_+}}{\binom Nm_+}
=
\prod_{j=0}^{m_+-1}\left(1-\frac{p}{N-j}\right)
\le
\exp\left(-\frac{pm_+}{N}\right)
\le
\frac1{p\log p}.
$$

There are $3p$ labels, hence

$$
\Pr(\tau_{\rm cov}>m_+)\le\frac3{\log p}.
$$

### Proof: lower end

Let $X$ be the number of uncovered rows after $m_-$ steps. For a fixed row,

$$
q_1:=\Pr[R_a\cap\Omega_{m_-}=\varnothing]
=
\prod_{j=0}^{m_--1}\left(1-\frac{p}{N-j}\right).
$$

Since $m_-=O(p\log p)$,

$$
\sum_{j=0}^{m_--1}\frac{p}{N-j}
=
\frac{m_-}{p}+o(1)
=
\log p-\log\log p+o(1),
$$

and

$$
\sum_{j=0}^{m_--1}\left(\frac{p}{N-j}\right)^2=o(1).
$$

Therefore

$$
q_1=(1+o(1))\frac{\log p}{p},
$$

so

$$
\mathbb EX=pq_1=(1+o(1))\log p\to\infty.
$$

For two distinct rows,

$$
q_2:=\Pr[R_a,R_{a'}\text{ both uncovered}]
=
\prod_{j=0}^{m_--1}\left(1-\frac{2p}{N-j}\right).
$$

For sufficiently large $p$, every $x_j=p/(N-j)$ is less than $1/2$, and

$$
1-2x_j\le(1-x_j)^2.
$$

Hence $q_2\le q_1^2$, so the row-uncovered indicators have nonpositive pairwise covariance. Consequently

$$
\operatorname{Var}(X)
\le
pq_1
=
\mathbb EX.
$$

Chebyshev gives

$$
\Pr(X=0)
\le
\frac{\operatorname{Var}(X)}{(\mathbb EX)^2}
\le
\frac1{\mathbb EX}
=
O\!\left(\frac1{\log p}\right).
$$

If $X>0$, at least one row is still uncovered, so $\tau_{\rm cov}>m_-$. Combining the two tails proves the lemma. $\square$

---

## 6. External stability input: AHRS

We use the following theorem of Aumann, Håstad, Rabin, and Sudan, *Linear-Consistency Testing*, JCSS 62(4), 589–607 (2001), Theorem 2.

### AHRS Theorem 2

Let $G,H$ be finite Abelian groups and let $f_1,f_2,f_3:G\to H$. If

$$
\delta:=\Pr_{x,y\in G}[f_1(x)+f_2(y)\neq f_3(x+y)]<\frac29,
$$

then there are exactly linearly-consistent functions $g_1,g_2,g_3:G\to H$ satisfying

$$
g_1(x)+g_2(y)=g_3(x+y)
$$

for all $x,y$, and

$$
\Delta(f_i,g_i)\le\delta
$$

for $i=1,2,3$.

For our application $G=H=(\mathbb F_p,+)$ and

$$
\delta=\frac{\operatorname{wt}(D_\theta)}{p^2}.
$$

No uniqueness of the approximating triple is required below.

---

## 7. A common exceptional-label geometry

Suppose AHRS supplies an exact consistent triple $(g_R,g_C,g_S)$ for $\theta=(u,v,w)$. Put

$$
\alpha=u-g_R,
\qquad
\beta=v-g_C,
\qquad
\gamma=w-g_S,
$$

and

$$
A:=\operatorname{supp}\alpha,
\quad
B:=\operatorname{supp}\beta,
\quad
C:=\operatorname{supp}\gamma.
$$

Write

$$
a:=|A|,\quad b:=|B|,\quad c:=|C|,\quad r:=a+b+c.
$$

Since the $g$-triple is exactly consistent,

$$
D_\theta(x,y)=\alpha(x)+\beta(y)-\gamma(x+y).
$$

Define

$$
E_1(A,B,C):=
\{(x,y):\text{exactly one of }x\in A,\ y\in B,\ x+y\in C\text{ holds}\},
$$

and

$$
F(A,B,C):=
\{(x,y):\text{at least two of those three conditions hold}\}.
$$

### Lemma 7.1

$$
E_1(A,B,C)\subseteq\operatorname{supp}(D_\theta).
$$

### Proof

At a cell in $E_1$, exactly one of $\alpha(x),\beta(y),\gamma(x+y)$ is nonzero, so their signed sum cannot vanish. $\square$

### Lemma 7.2

Let

$$
h:=ab+ac+bc.
$$

Then

$$
|E_1|\ge rp-2h,
\qquad
|F|\le h.
$$

Moreover,

$$
h\le\frac{r^2}{3}.
$$

### Proof

Let $n_j$ be the number of cells incident to exactly $j$ exceptional labels. Counting incidences and exceptional-label pairs gives

$$
n_1+2n_2+3n_3=rp,
$$

and

$$
n_2+3n_3=ab+ac+bc=h.
$$

Therefore

$$
n_1=rp-h-n_2\ge rp-2h,
$$

while

$$
n_2+n_3\le n_2+3n_3=h.
$$

Finally,

$$
(a+b+c)^2-3(ab+ac+bc)
=
\frac12\bigl((a-b)^2+(b-c)^2+(c-a)^2\bigr)\ge0.
\qquad\square
$$

### Lemma 7.3: deterministic survival condition

If $D_\theta$ survives to $\tau_{\rm cov}$, i.e.

$$
D_\theta|_{\Omega_{\tau_{\rm cov}}}=0,
$$

then

$$
E_1\cap\Omega_{\tau_{\rm cov}}=\varnothing.
$$

All $r$ exceptional labels nevertheless must be covered at $\tau_{\rm cov}$, and every observed cell that covers an exceptional label must therefore lie in $F$. Since one cell covers at most three exceptional labels,

$$
|F\cap\Omega_{\tau_{\rm cov}}|
\ge
q:=\left\lceil\frac r3\right\rceil.
$$

On the window $\mathcal W$ this implies

$$
E_1\cap\Omega_{m_-}=\varnothing,
\qquad
|F\cap\Omega_{m_+}|\ge q.
\qquad\square
$$

---

## 8. Fixed-set random-permutation bound

Fix $A,B,C$, and put

$$
s:=|E_1|,
\qquad
f:=|F|,
\qquad
q:=\left\lceil\frac r3\right\rceil.
$$

### Lemma 8.1

$$
\Pr\bigl[E_1\cap\Omega_{m_-}=\varnothing,
\ |F\cap\Omega_{m_+}|\ge q\bigr]
\le
\frac{\binom{N-s}{m_-}}{\binom Nm_-}
\binom fq
\frac{(m_+)_q}{(N-s)_q}.
$$

Here $(x)_q=x(x-1)\cdots(x-q+1)$.

### Proof

The first factor is the exact probability that the first $m_-$ cells avoid $E_1$.

Condition on this avoidance event. Since $E_1\cap F=\varnothing$, all elements of $F$ lie in the complement of $E_1$. Conditional on the locations occupied by $E_1$, the relative order of the $N-s$ complement elements remains uniform. Among those complement positions, at most $m_+$ positions have global index at most $m_+$. Thus, for any fixed $Q\subseteq F$ of size $q$,

$$
\Pr[Q\subseteq\Omega_{m_+}\mid E_1\cap\Omega_{m_-}=\varnothing]
\le
\frac{(m_+)_q}{(N-s)_q}.
$$

If $|F\cap\Omega_{m_+}|\ge q$, some such $Q$ is contained in $\Omega_{m_+}$. Union bound over the $\binom fq$ choices of $Q$. $\square$

---

## 9. Low-weight layer

Define

$$
\mathcal E_{\rm low}
:=
\left\{
\exists\theta:\ D_\theta\neq0,
\ 0<\operatorname{wt}(D_\theta)\le Kp,
\ D_\theta|_{\Omega_{\tau_{\rm cov}}}=0
\right\}.
$$

### Proposition 9.1

For fixed $K=9$,

$$
\boxed{
\Pr(\mathcal E_{\rm low}\cap\mathcal W)
=O_K\!\left(\frac{(\log p)^4}{p}\right)
=o(1).
}
$$

### Proof

Let $W_D:=\operatorname{wt}(D_\theta)\le Kp$. For sufficiently large $p$,

$$
\delta:=\frac{W_D}{p^2}\le\frac Kp<\frac29,
$$

so AHRS applies. The exceptional sets satisfy

$$
a,b,c\le \delta p=\frac{W_D}{p}\le K,
$$

hence $1\le r\le3K$.

For fixed $A,B,C$, Lemma 7.2 gives

$$
s\ge rp-6K^2,
\qquad
f\le3K^2.
$$

If $r=1$, then $f=0$, while Lemma 7.3 would require at least one $F$-cell; hence survival on $\mathcal W$ is impossible.

Assume $r\ge2$ and put $q=\lceil r/3\rceil$. By Lemma 8.1, for fixed $A,B,C$,

$$
P_{A,B,C}
\le
\frac{\binom{N-s}{m_-}}{\binom Nm_-}
\binom fq
\frac{(m_+)_q}{(N-s)_q}.
$$

Because $K$ is fixed and $r\le3K$,

$$
\frac{\binom{N-s}{m_-}}{\binom Nm_-}
\le
\exp\left(-\frac{(rp-6K^2)m_-}{p^2}\right)
\le
C_K p^{-r}(\log p)^r
$$

for all sufficiently large $p$. Also $\binom fq=O_K(1)$, and

$$
\frac{(m_+)_q}{(N-s)_q}
\le
C_K\left(\frac{\log p}{p}\right)^q.
$$

Hence

$$
P_{A,B,C}
\le
C_K\frac{(\log p)^{r+q}}{p^{r+q}}.
$$

For fixed sizes $(a,b,c)$, the number of choices of $(A,B,C)$ is at most $p^r$. Therefore the contribution of total exceptional size $r$ is at most

$$
C_K\frac{(\log p)^{r+q}}{p^q}.
$$

There are only finitely many $r\in\{2,\dots,3K\}$. For $q=1$, only $r=2,3$ occur, giving respectively

$$
O_K\left(\frac{(\log p)^3}{p}\right),
\qquad
O_K\left(\frac{(\log p)^4}{p}\right).
$$

Every term with $q\ge2$ is $o((\log p)^4/p)$ because $K$ is fixed. Summing the finitely many terms proves the proposition. $\square$

---

## 10. Intermediate-weight layer: sharp entropy

Define

$$
\mathcal E_{\rm int}
:=
\left\{
\exists\theta:\ Kp<\operatorname{wt}(D_\theta)\le\varepsilon p^2,
\ D_\theta|_{\Omega_{\tau_{\rm cov}}}=0
\right\}.
$$

### Proposition 10.1

There are absolute constants $C_1,C_2>0$ such that, with

$$
B_p:=\frac{C_2(\log p)^{4/3}}{p^{2/9}},
$$

$$
\boxed{
\Pr(\mathcal E_{\rm int}\cap\mathcal W)
\le
O_K\bigl(\log p\,B_p^{K+1}\bigr)
=o(1).
}
$$

### Proof

Let $D_\theta$ be an intermediate-weight codeword. AHRS gives exceptional sets $A,B,C$ with

$$
a,b,c\le\delta p,
\qquad
\delta=\frac{\operatorname{wt}(D_\theta)}{p^2}\le\varepsilon.
$$

Thus

$$
r=a+b+c\le3\varepsilon p=\frac p6.
$$

Also $D_\theta$ vanishes outside the union of the $r$ exceptional stars, so

$$
\operatorname{wt}(D_\theta)\le rp.
$$

Since $\operatorname{wt}(D_\theta)>Kp$,

$$
r>K.
$$

By Lemma 7.2,

$$
s:=|E_1|\ge rp-\frac{2r^2}{3},
\qquad
f:=|F|\le\frac{r^2}{3}.
$$

Let $q=\lceil r/3\rceil$. Lemma 8.1 gives, for fixed $A,B,C$,

$$
P_{A,B,C}
\le
\frac{\binom{N-s}{m_-}}{\binom Nm_-}
\binom fq
\frac{(m_+)_q}{(N-s)_q}.
\tag{10.1}
$$

If $f<q$, the event is impossible and the bound is trivial. Assume $f\ge q$.

Because

$$
m_-\ge p(\log p-\log\log p-1),
$$

we have

$$
\frac{\binom{N-s}{m_-}}{\binom Nm_-}
\le
\exp\left(-\frac{s m_-}{N}\right)
\le
 e^r p^{-r+\frac{2r^2}{3p}}(\log p)^r.
\tag{10.2}
$$

Moreover,

$$
\binom fq
\le
\left(\frac{ef}{q}\right)^q
\le
(er)^q.
\tag{10.3}
$$

Since $s\le rp\le p^2/6$ and $q\le p/18+1$, for sufficiently large $p$,

$$
N-s-q\ge\frac34p^2,
$$

while $m_+\le2p\log p$. Hence

$$
\frac{(m_+)_q}{(N-s)_q}
\le
\left(3\frac{\log p}{p}\right)^q.
\tag{10.4}
$$

For fixed total exceptional size $r$, the total number of triples $(A,B,C)$ is exactly

$$
\sum_{a+b+c=r}\binom pa\binom pb\binom pc
=
\binom{3p}{r}
\le
\left(\frac{3ep}{r}\right)^r.
\tag{10.5}
$$

This is an upper bound even though AHRS additionally restricts $a,b,c\le\varepsilon p$.

Combining (10.1)--(10.5), the total contribution $T_r$ from all triples with total size $r$ satisfies

$$
T_r
\le
C_0^r r^{-r+q}
 p^{\frac{2r^2}{3p}-q}
(\log p)^{r+q}
$$

for an absolute constant $C_0>0$. Since

$$
r\le\frac p6,
\qquad
\frac r3\le q\le\frac r3+1,
$$

we have

$$
\frac{2r^2}{3p}-q
\le
-\frac{2r}{9},
$$

$$
-r+q\le-\frac{2r}{3}+1,
$$

and

$$
r+q\le\frac{4r}{3}+1.
$$

Therefore, after absorbing absolute constants,

$$
T_r
\le
C_1 r\log p
\left[
\frac{C_2(\log p)^{4/3}}
{p^{2/9}r^{2/3}}
\right]^r.
\tag{10.6}
$$

Since $B_p\to0$, for sufficiently large $p$ we have $B_p\le1/2$. Using $r^{-2/3}\le1$,

$$
\sum_{r=K+1}^{\lfloor p/6\rfloor}T_r
\le
C_1\log p
\sum_{r=K+1}^{\infty}rB_p^r
=
O_K(\log p\,B_p^{K+1})
=o(1).
$$

Every intermediate surviving codeword has at least one AHRS witness triple $(A,B,C)$, and the union above ranges over all such triples; no canonical AHRS witness is needed. Also, no factor counting coefficient values is needed: for fixed $A,B,C$, the geometric event in Lemma 7.3 is a necessary event for every possible nonzero assignment on those exceptional sets. $\square$

---

## 11. Far-weight layer: adaptive elimination in code space

Define the surviving-code subspace at time $k$ by

$$
\mathcal K_k
:=
\{D\in\mathcal C_p:D|_{\Omega_k}=0\}.
$$

### Lemma 11.1

$$
\dim\mathcal K_k
=3p-3-\operatorname{rank}M_{\Omega_k}.
$$

### Proof

Let $\rho_k:\mathcal C_p\to\mathbb F_p^{\Omega_k}$ be coordinate restriction. Since $B:V_p\to\mathcal C_p$ is surjective and

$$
\rho_k\circ B=M_{\Omega_k},
$$

we have

$$
\operatorname{rank}\rho_k=\operatorname{rank}M_{\Omega_k}.
$$

Because $\dim\mathcal C_p=3p-3$,

$$
\dim\ker\rho_k
=3p-3-\operatorname{rank}M_{\Omega_k}.
$$

But $\ker\rho_k=\mathcal K_k$. $\square$

Define

$$
T_{\rm far}
:=
\inf\left\{
k:\mathcal K_k\text{ contains no }D\text{ with }\operatorname{wt}(D)>\varepsilon p^2
\right\}.
$$

Since $\mathcal K_{k+1}\subseteq\mathcal K_k$, this is a stopping time for the natural filtration $\mathcal F_k:=\sigma(e_1,\dots,e_k)$.

Fix once and for all an arbitrary deterministic total order on the finite code space $\mathcal C_p$. Whenever $k<T_{\rm far}$, let $D_k$ be the first far codeword in $\mathcal K_k$ according to this order.

### Lemma 11.2: adaptive rank-drop probability

For $j\ge1$, on the event $T_{\rm far}\ge j$, define

$$
X_j:=\mathbf 1\{D_{j-1}(e_j)\neq0\}.
$$

Then

$$
\Pr[X_j=1\mid\mathcal F_{j-1}]
>
\varepsilon.
$$

Moreover, whenever $X_j=1$,

$$
\dim\mathcal K_j=\dim\mathcal K_{j-1}-1.
$$

### Proof

On $T_{\rm far}\ge j$, $D_{j-1}\in\mathcal K_{j-1}$ and

$$
\operatorname{wt}(D_{j-1})>\varepsilon p^2.
$$

Because $D_{j-1}$ vanishes on all previously revealed cells, its entire support lies among the $N-j+1$ unrevealed cells. The next cell is uniform among those cells, so

$$
\Pr[X_j=1\mid\mathcal F_{j-1}]
=
\frac{\operatorname{wt}(D_{j-1})}{N-j+1}
>
\varepsilon.
$$

If $X_j=1$, coordinate evaluation at $e_j$ is a nonzero linear functional on $\mathcal K_{j-1}$, because it is nonzero on $D_{j-1}$. Its kernel is exactly $\mathcal K_j$. Thus $\mathcal K_j$ is a codimension-one subspace of $\mathcal K_{j-1}$. $\square$

### Lemma 11.3: stopped Bernoulli domination

For every deterministic $m$,

$$
\boxed{
\Pr[T_{\rm far}>m]
\le
\Pr\bigl[\operatorname{Bin}(m,\varepsilon)\le3p-4\bigr].
}
$$

### Proof

Extend the process after stopping by defining

$$
X_j^*
:=
\begin{cases}
X_j,&T_{\rm far}\ge j,\\
1,&T_{\rm far}<j.
\end{cases}
$$

Because $\{T_{\rm far}<j\}\in\mathcal F_{j-1}$, $X_j^*$ is adapted. Put

$$
p_j:=\Pr[X_j^*=1\mid\mathcal F_{j-1}].
$$

Lemma 11.2 gives $p_j\ge\varepsilon$ on $T_{\rm far}\ge j$, while $p_j=1$ after stopping; hence always $p_j\ge\varepsilon$.

Let $U_1,U_2,\dots$ be iid $\operatorname{Unif}[0,1]$, independent of the permutation process, and define

$$
Y_j
:=
X_j^*\mathbf 1\left\{U_j\le\frac{\varepsilon}{p_j}\right\}.
$$

Let

$$
\mathcal G_j:=\mathcal F_j\vee\sigma(U_1,\dots,U_j).
$$

Since the auxiliary uniforms are independent of the original process,

$$
\Pr[X_j^*=1\mid\mathcal G_{j-1}]=p_j.
$$

Therefore

$$
\Pr[Y_j=1\mid\mathcal G_{j-1}]
=
\frac{\varepsilon}{p_j}p_j
=
\varepsilon.
$$

Thus, by the chain rule for conditional probabilities, $(Y_j)_{j\ge1}$ are iid Bernoulli$(\varepsilon)$.

On $\{T_{\rm far}>m\}$, we have $X_j^*=X_j$ for every $j\le m$, and $Y_j\le X_j$. Every $X_j=1$ causes one unit of dimension drop by Lemma 11.2. Since

$$
\dim\mathcal K_0=3p-3
$$

and $T_{\rm far}>m$ implies $\mathcal K_m$ contains a nonzero far codeword and hence has dimension at least one,

$$
\sum_{j=1}^mX_j
\le
3p-4.
$$

Consequently

$$
\sum_{j=1}^mY_j\le3p-4.
$$

The sum of the iid $Y_j$ is $\operatorname{Bin}(m,\varepsilon)$, proving the bound. $\square$

Define

$$
\mathcal E_{\rm far}
:=
\left\{
\exists\theta:\operatorname{wt}(D_\theta)>\varepsilon p^2,
\ D_\theta|_{\Omega_{\tau_{\rm cov}}}=0
\right\}.
$$

### Proposition 11.4

$$
\boxed{
\Pr(\mathcal E_{\rm far}\cap\mathcal W)
\le
\exp[-\Omega(p\log p)].
}
$$

### Proof

On $\mathcal W$, $m_-\le\tau_{\rm cov}$. If a far codeword survives at $\tau_{\rm cov}$, the same codeword vanishes on $\Omega_{m_-}$, so $\mathcal K_{m_-}$ still contains a far codeword. Hence

$$
\mathcal E_{\rm far}\cap\mathcal W
\subseteq
\{T_{\rm far}>m_-\}.
$$

By Lemma 11.3,

$$
\Pr[T_{\rm far}>m_-]
\le
\Pr[\operatorname{Bin}(m_-,\varepsilon)\le3p-4].
$$

The binomial mean is

$$
\mu=\varepsilon m_-=(1-o(1))\varepsilon p\log p.
$$

For sufficiently large $p$, $3p-4\le\mu/2$. The standard lower-tail Chernoff bound gives

$$
\Pr[\operatorname{Bin}(m_-,\varepsilon)\le3p-4]
\le
\Pr[\operatorname{Bin}(m_-,\varepsilon)\le\mu/2]
\le
\exp(-\mu/8)
=
\exp[-\Omega(p\log p)].
\qquad\square
$$

---

## 12. Assembly of the hitting-time theorem

For sufficiently large $p$,

$$
(0,p^2]
=
(0,Kp]
\sqcup
(Kp,\varepsilon p^2]
\sqcup
(\varepsilon p^2,p^2].
$$

Let

$$
\mathsf{Fail}:=\{\tau_{\rm rank}>\tau_{\rm cov}\}.
$$

By Lemma 4.1, $\tau_{\rm rank}\ge\tau_{\rm cov}$ pathwise. If $\mathsf{Fail}$ occurs, then

$$
\operatorname{rank}M_{\Omega_{\tau_{\rm cov}}}<3p-3.
$$

Lemma 3.1 therefore supplies a nonzero codeword $D_\theta$ that vanishes on $\Omega_{\tau_{\rm cov}}$. On $\mathcal W$, its weight belongs to exactly one of the three layers above. Hence

$$
\mathsf{Fail}
\subseteq
\mathcal W^c
\cup
(\mathcal E_{\rm low}\cap\mathcal W)
\cup
(\mathcal E_{\rm int}\cap\mathcal W)
\cup
(\mathcal E_{\rm far}\cap\mathcal W).
$$

Therefore Lemma 5.1 and Propositions 9.1, 10.1, and 11.4 give

$$
\Pr(\mathsf{Fail})
\le
O\!\left(\frac1{\log p}\right)
+
O_K\!\left(\frac{(\log p)^4}{p}\right)
+
o(1)
+
\exp[-\Omega(p\log p)]
=o(1).
$$

Thus

$$
\Pr[\tau_{\rm rank}=\tau_{\rm cov}]
=1-\Pr(\mathsf{Fail})
\longrightarrow1.
\qquad\blacksquare
$$

---

## 13. Dependency statement

The proof above depends only on:

1. elementary linear algebra and random-permutation/hypergeometric estimates;
2. AHRS Theorem 2 as stated in Section 6;
3. the additive 3-net geometry encoded by $D_\theta(a,b)=u(a)+v(b)-w(a+b)$.

It does **not** depend on:

- the P2-A minimum-weight classification or $H_{\min}^{\infty}$;
- classification of all weight-$2p-2$ supports;
- the old intersecting-star negative-dependence claim;
- the historical P4.D empirical hostile-core search;
- a Bernoulli or with-replacement replacement of the random-order process;
- any peeling or extension lemma.

The G2 novelty analysis is logically separate from this mathematical proof and is not re-adjudicated in this file.

---

## 14. Bibliographic external input

**[AHRS01]** Yonatan Aumann, Johan Håstad, Michael O. Rabin, and Madhu Sudan, “Linear-Consistency Testing,” *Journal of Computer and System Sciences* 62(4):589–607, 2001. Theorem 2 is the stability theorem used in Sections 6, 9, and 10.

