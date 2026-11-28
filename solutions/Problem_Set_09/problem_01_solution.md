# Problem 1 — Solution

## 1. Problem Statement

Use the definition of derivative to find $f'(a)$ for $f(x)=x^2+2x$.

## 2. Theoretical Background and Concepts

The derivative at a is the limit of the difference quotient $\lim_{h\to0}[f(a+h)-f(a)]/h$, when this limit exists. It measures the instantaneous rate of change at x=a.

## 3. Detailed Step-by-Step Solution

First calculate:
$$
f(a+h)=(a+h)^2+2(a+h)=a^2+2ah+h^2+2a+2h,
\quad f(a)=a^2+2a.
$$
Therefore
$$
\frac{f(a+h)-f(a)}h
=\frac{2ah+h^2+2h}{h}=2a+h+2,\qquad h\ne0.
$$
Taking h to zero gives $f\'(a)=2a+2$.

## 4. Verification and Consistency Checks

The cancellation was performed only for h≠0, as required in the difference quotient. The result agrees with differentiating the polynomial generally, $f'(x)=2x+2$, then evaluating at a.
