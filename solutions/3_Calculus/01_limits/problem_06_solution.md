# Exercise 6 – Limit of a Rational Function at Infinity

## Question

Compute the following limit:

$$
\lim_{x\to\infty}\frac{3x^2-x+1}{5x^2+4x-2}
$$

Compare the method used in this exercise with Exercise 1. Explain what changes when moving from a sequence indexed by natural numbers n to a function with a real variable x, and what remains the same. In particular, discuss how the dominant-power method is used in both cases.

## Solution

We are given:

$$
\lim_{x\to\infty}\frac{3x^2-x+1}{5x^2+4x-2}
$$

**Step 1: Identify the highest-degree terms.**

The numerator is:

$$
3x^2-x+1
$$

Its highest-degree term is:

$$
3x^2
$$

The denominator is:

$$
5x^2+4x-2
$$

Its highest-degree term is:

$$
5x^2
$$

Both the numerator and denominator have degree 2.

**Step 2: Divide every term by x².**

Divide the numerator and denominator by the highest power, x²:

$$
=\lim_{x\to\infty}
\frac{3-\frac{1}{x}+\frac{1}{x^2}}
{5+\frac{4}{x}-\frac{2}{x^2}}
$$

**Step 3: Apply the limit.**

As x approaches infinity:

$$
\frac{1}{x}\to0
$$

and:

$$
\frac{1}{x^2}\to0
$$

Therefore:

$$
=\frac{3-0+0}{5+0-0}
$$

$$
=\frac{3}{5}
$$

**Step 4: Compare the method with Exercise 1.**

The dominant-power method used here is the same as the method used in Exercise 1.

In both exercises:

- We identify the highest-degree terms in the numerator and denominator.
- We divide every term by the highest power.
- The terms with lower powers approach zero.
- The limit is determined by the ratio of the leading coefficients when the degrees are equal.

The main difference is the variable and its domain.

In Exercise 1, the expression involved a sequence indexed by natural numbers n. We considered its values as n increased through:

$$
1,2,3,4,\ldots
$$

In this exercise, x is a real variable. It can take any sufficiently large real value, not only integer values.

However, this difference does not change the dominant-power method. In both cases, the lower-order terms become negligible as the variable approaches infinity.

### Final Answer

$$
\boxed{\frac{3}{5}}
$$

**Conclusion:**

The dominant-power method remains unchanged when moving from sequences to functions. The difference is that a sequence uses natural-number indices, while a function with a real variable is evaluated for all sufficiently large real x. In both cases, the highest-degree terms determine the limit.
