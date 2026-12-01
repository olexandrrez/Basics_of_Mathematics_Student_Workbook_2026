# Problem 2 — Solution

## 1. Problem Statement

Apply Lagrange's mean value theorem to $f(x)=\ln x$ on $[1,e]$. Find the point c and check that it lies in the required interval.

## 2. Theoretical Background and Concepts

Lagrange's mean value theorem: if f is continuous on $[a,b]$ and differentiable on $(a,b)$, then there exists $c\in(a,b)$ such that
$$
f'(c)=\frac{f(b)-f(a)}{b-a}.
$$
The tangent at c is parallel to the secant through $(a,f(a))$ and $(b,f(b))$.

## 3. Detailed Step-by-Step Solution

**Hypotheses.** $\ln x$ is defined, continuous and differentiable for every $x>0$. Since $[1,e]\subset(0,\infty)$, f is continuous on $[1,e]$ and differentiable on $(1,e)$ with $f'(x)=1/x$.

**Secant slope.**
$$
\frac{f(e)-f(1)}{e-1}=\frac{\ln e-\ln 1}{e-1}=\frac{1-0}{e-1}=\frac{1}{e-1}.
$$

**Finding c.**
$$
f'(c)=\frac1c=\frac{1}{e-1}\quad\Longrightarrow\quad \boxed{c=e-1\approx1.718}.
$$

**Interval check.** Since $e\approx2.718$, we have $1<e-1<e$: indeed $e-1>1$ because $e>2$, and $e-1<e$ trivially. So $c\in(1,e)$.

## 4. Verification and Consistency Checks

Substituting back: $f'(e-1)=\dfrac{1}{e-1}\approx0.582$, which equals the secant slope $\dfrac{1}{1.718}\approx0.582$. Because $f'(x)=1/x$ is strictly decreasing, the equation $1/c=1/(e-1)$ has exactly one solution, so c is unique.
