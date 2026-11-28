# Problem 9 — Solution

## 1. Problem Statement

Classify the discontinuity at 0 for (a) $f(x)=\sin x/x$ for x≠0 and f(0)=0; (b) $g(x)=-1$ for x<0 and g(x)=1 for x≥0; (c) $h(x)=1/x^2$ for x≠0. Describe or sketch each graph near 0.

## 2. Theoretical Background and Concepts

A removable discontinuity occurs when a finite two-sided limit exists but the assigned value differs or is absent. A jump has unequal finite one-sided limits. An infinite discontinuity occurs when function values grow without bound near the point.

## 3. Detailed Step-by-Step Solution

(a) The standard sine limit gives $\lim_{x\to0}\sin x/x=1$, but f(0)=0. Thus f has a removable discontinuity (a hole at (0,1) and a filled point at (0,0)). Defining f(0)=1 would make it continuous.

(b) The left-hand limit is -1, while the right-hand limit is 1. They are finite but unequal, so there is a jump discontinuity of size 2. The graph is y=-1 to the left, and y=1 from 0 onward, including the filled point (0,1).

(c) As x approaches 0 from either side, x² is positive and tends to zero, so 1/x² tends to +∞. This is an infinite discontinuity, with vertical asymptote x=0 and two upward branches.

## 4. Verification and Consistency Checks

The three classifications follow from the actual limits: (a) finite common limit 1 but f(0)=0; (b) one-sided limits -1 and 1; (c) both one-sided limits are +∞. The sketches below show the hole, jump, and vertical asymptote.

![Sketches of the three discontinuities](figures/problem_09_discontinuities.svg)
