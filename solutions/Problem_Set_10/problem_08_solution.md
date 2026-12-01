# Problem 8 — Solution

## 1. Problem Statement

Find all vertical and oblique asymptotes of $f(x)=\dfrac{x^2+1}{x-1}$.

## 2. Theoretical Background and Concepts

The line $x=a$ is a vertical asymptote if at least one one-sided limit of f at a is infinite; for a rational function this happens at a zero of the denominator that is not cancelled by the numerator. The line $y=mx+b$ is an oblique asymptote at $\pm\infty$ if
$$
m=\lim\frac{f(x)}{x},\qquad b=\lim\bigl(f(x)-mx\bigr)
$$
are finite (with $m\ne0$). For a rational function whose numerator degree exceeds the denominator degree by one, polynomial division gives it directly.

## 3. Detailed Step-by-Step Solution

**Domain.** $x\neq1$.

**Polynomial division.** $x^2+1=(x-1)(x+1)+2$, hence
$$
f(x)=x+1+\frac{2}{x-1}.
$$

**Vertical asymptote.** At $x=1$ the numerator is $1+1=2\ne0$ while the denominator tends to 0:
$$
\lim_{x\to1^-}f(x)=-\infty,\qquad \lim_{x\to1^+}f(x)=+\infty.
$$
So $\boxed{x=1}$ is a vertical asymptote, and it is the only one.

**Oblique asymptote.**
$$
m=\lim_{x\to\pm\infty}\frac{x^2+1}{x(x-1)}=1,\qquad
b=\lim_{x\to\pm\infty}\Bigl(\frac{x^2+1}{x-1}-x\Bigr)=\lim_{x\to\pm\infty}\frac{x+1}{x-1}=1.
$$
So $\boxed{y=x+1}$ is the oblique asymptote at both $+\infty$ and $-\infty$. There is no horizontal asymptote since $f(x)\to\pm\infty$.

## 4. Verification and Consistency Checks

The division form confirms both results: $f(x)-(x+1)=\dfrac{2}{x-1}\to0$ as $x\to\pm\infty$, and $\dfrac{2}{x-1}$ blows up at $x=1$. The sign of $\dfrac2{x-1}$ also shows the graph lies above the oblique asymptote for $x>1$ and below it for $x<1$. Check: $(x-1)(x+1)+2=x^2-1+2=x^2+1$.
