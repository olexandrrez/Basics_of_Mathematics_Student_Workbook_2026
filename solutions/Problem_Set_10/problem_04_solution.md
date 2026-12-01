# Problem 4 — Solution

## 1. Problem Statement

Use de l'Hôpital's rule to find
(a) $\displaystyle\lim_{x\to0}\frac{e^x-1-x}{x^2}$,
(b) $\displaystyle\lim_{x\to\infty}\frac{\ln x}{x}$.
State the indeterminate form before using the rule.

## 2. Theoretical Background and Concepts

De l'Hôpital's rule: if $f(x)\to0$ and $g(x)\to0$ (or both $\to\pm\infty$), f and g are differentiable near the limit point with $g'(x)\neq0$ there, and $\lim f'/g'$ exists (finite or infinite), then
$$
\lim\frac{f(x)}{g(x)}=\lim\frac{f'(x)}{g'(x)}.
$$
The rule may be applied again only if the new quotient is still indeterminate.

## 3. Detailed Step-by-Step Solution

**(a)** At $x=0$: numerator $e^0-1-0=0$, denominator $0^2=0$. Form $\dfrac00$.

First application:
$$
\lim_{x\to0}\frac{e^x-1-x}{x^2}=\lim_{x\to0}\frac{e^x-1}{2x}.
$$
At $x=0$ this is again $\dfrac{1-1}{0}=\dfrac00$, so apply the rule a second time:
$$
\lim_{x\to0}\frac{e^x-1}{2x}=\lim_{x\to0}\frac{e^x}{2}=\frac12.
$$
Hence the limit is $\boxed{\tfrac12}$.

**(b)** As $x\to\infty$: $\ln x\to\infty$ and $x\to\infty$. Form $\dfrac{\infty}{\infty}$.
$$
\lim_{x\to\infty}\frac{\ln x}{x}=\lim_{x\to\infty}\frac{1/x}{1}=\lim_{x\to\infty}\frac1x=\boxed{0}.
$$

## 4. Verification and Consistency Checks

(a) The Maclaurin series $e^x=1+x+\frac{x^2}{2}+\frac{x^3}{6}+\dots$ gives $\dfrac{e^x-1-x}{x^2}=\dfrac12+\dfrac x6+\dots\to\dfrac12$. Numerically, at $x=0.01$: $\dfrac{1.0100502-1.01}{0.0001}\approx0.5017$.

(b) The result says the logarithm grows more slowly than x. Numerically, $\ln(1000)/1000\approx0.0069$ and $\ln(10^6)/10^6\approx0.0000138$, decreasing towards 0. In both parts the denominators' derivatives (2x, 2 and 1) are nonzero near the limit point, so the rule was applicable.
