# Why the interval length matters

Fix $k\ge2$. Suppose $F\in\mathbb Z[X]$ has degree at most $k$, and no prime dividing the positive integer $q$ divides every coefficient. Is there a bound depending only on $k$ for the number of integers $x$ with $q\mid F(x)$ in any interval of length $q^{1/k}$?

## 1. Try to break it

For $F(X)=X^k$ and $q=r^k$, the roots are the multiples of $r$. A closed interval of length $r$ can contain both endpoints. Increasing the exponent by any fixed $\delta>0$ gives at least $\lfloor q^\delta\rfloor$ solutions in the longer interval starting at zero. Dropping the coefficient condition also breaks the statement, as $qX^k$ shows.

## 2. Find the failed implication

Interpolation gives at most $k$ occupied classes modulo $p^{\lceil e/k\rceil}$ for each $p^e\parallel q$. For $q=r^k$ the product of those smaller prime powers is $r$, exactly the length of the interval. A bound that requires a strictly smaller power of that product cannot yet be applied.

## 3. Check one reduction

With at least two solutions, take a root $x_0$ in the interval, divide all differences from it by their gcd $g$ and put $H(X)=F(x_0+gX)$. Let $c$ be the gcd of $q$ and the coefficients of $H$, and put $Q=q/c$. For every prime dividing $q$, translation leaves a unit coefficient of some degree $j\le k$. Scaling multiplies it by $g^j$, so $c\mid g^k$. The rescaled set therefore has diameter at most $Q^{1/k}$.

At each prime $p\mid Q$ there is a rescaled point $v$ distinct from zero modulo $p$. For every point $t$, one of $r=0,v$ makes $t-r$ a unit. Put $G=H/c$. The quotient $(G(X)-G(r))/(X-r)$ has degree at most $k-1$, is nonzero modulo $p$, and retains the required prime-power divisibility at $t$.

## 4. Name the remaining input

Interpolation on the two quotients gives at most $2(k-1)$ classes at each maximal prime power of $b=\prod_{p^e\parallel Q}p^{\lceil e/(k-1)\rceil}$. Now $Q^{1/k}\le b^{1-1/k}$. The missing strict saving has appeared. The remaining input is the uniform bound for sets in few residue classes, proved separately in the [preprint](https://doi.org/10.5281/zenodo.25710245). Treat the implication as conditional until you check that input. For $Q=1$ the diameter bound alone gives at most two points.

## 5. Check what others proved

[Nguyen-Dang, §3.4](https://hexagonmath.org/pdf/2612.10995v1#page=11) also uses normalization by differences and a local degree gain, with a different local argument. The preprint gives a stronger estimate for preimages of progressions. A meaningful comparison must distinguish that application from counting roots in arbitrary intervals. Publication dates alone do not settle priority.
