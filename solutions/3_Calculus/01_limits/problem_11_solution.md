# Exercise 11 – Limit of an nth Root

## Question

Compute the following limit:

$$
\lim_{n\to\infty}\sqrt[n]{5^n+2^n}
$$

Identify which exponential term dominates as n approaches infinity and explain why the other term becomes negligible.

Compare the method of extracting the dominant exponential term from an nth root with the method used for rational functions in which we divide the numerator and denominator by the highest power. Explain what stays similar and what changes between these two methods.

## Solution

We are given:

$$
\lim_{n\to\infty}\sqrt[n]{5^n+2^n}
$$

**Step 1: Identify the dominant exponential term.**

The expression contains two exponential terms:

$$
5^n \quad \text{and} \quad 2^n
$$

Since:

$$
5>2
$$

the term \(5^n\) grows faster than \(2^n\).

Therefore, \(5^n\) is the dominant term as n approaches infinity.

**Step 2: Factor out the dominant term.**

We factor \(5^n\) from the expression inside the root:

$$
=\lim_{n\to\infty}
\sqrt[n]{5^n\left(1+\frac{2^n}{5^n}\right)}
$$

Rewrite the fraction:

$$
=\lim_{n\to\infty}
\sqrt[n]{5^n\left(1+\left(\frac{2}{5}\right)^n\right)}
$$

**Step 3: Simplify using the properties of roots.**

Using the property:

$$
\sqrt[n]{ab}=\sqrt[n]{a}\sqrt[n]{b}
$$

we obtain:

$$
=\lim_{n\to\infty}
\sqrt[n]{5^n}
\sqrt[n]{1+\left(\frac{2}{5}\right)^n}
$$

Since:

$$
\sqrt[n]{5^n}=5
$$

we get:

$$
=5\lim_{n\to\infty}
\sqrt[n]{1+\left(\frac{2}{5}\right)^n}
$$

**Step 4: Evaluate the remaining root using inequalities.**

Since:

$$
0<\frac{2}{5}<1
$$

we know that:

$$
\lim_{n\to\infty}\left(\frac{2}{5}\right)^n=0
$$

For every positive integer n:

$$
0<\left(\frac{2}{5}\right)^n<1
$$

Adding 1 to all parts gives:

$$
1<1+\left(\frac{2}{5}\right)^n<2
$$

Taking the nth root:

$$
1<
\sqrt[n]{1+\left(\frac{2}{5}\right)^n}
<
\sqrt[n]{2}
$$

As n approaches infinity:

$$
\lim_{n\to\infty}1=1
$$

and:

$$
\lim_{n\to\infty}\sqrt[n]{2}
=
\lim_{n\to\infty}2^{1/n}
=1
$$

By the squeeze theorem:

$$
\lim_{n\to\infty}
\sqrt[n]{1+\left(\frac{2}{5}\right)^n}
=1
$$

Therefore:

$$
=5\cdot1
$$

**Step 5: Compare with the dominant-power method for polynomial quotients.**

In a rational function, such as:

$$
\frac{3x^2-x+1}{5x^2+4x-2}
$$

we divide every term in the numerator and denominator by the highest power of x. The lower-degree terms then approach zero, and the leading coefficients determine the limit when the degrees are equal.

In this exercise, we also identify and extract the dominant term. However, instead of dividing a polynomial numerator and denominator by a power of x, we factor out the largest exponential term, \(5^n\), from inside the nth root.

The difference is what happens after extracting the dominant term:

- **Polynomial quotient:** Dividing by the highest power simplifies the numerator and denominator, leaving the leading coefficients to determine the limit.
- **Nth root:** Extracting \(5^n\) from the root produces the dominant base 5. The remaining root approaches 1, as shown using the squeeze theorem.

Both methods rely on identifying the dominant term and showing that the smaller terms become negligible.

### Final Answer

$$
\boxed{5}
$$

**Conclusion:**

The term \(5^n\) dominates because its base is greater than 2. After factoring it out, the remaining nth root approaches 1. Therefore, the original limit is 5.
