## Exercise 5 – The Classical Limit and the Number e

### Question

Compute the following limit:

$$
\lim_{n\to\infty}\left(1+\frac{1}{n}\right)^n
$$

Calculate several values of the sequence numerically and explain why numerical evidence alone is not a mathematical proof.

### Solution

We are given:

$$
a_n=\left(1+\frac{1}{n}\right)^n
$$

This is a classical limit in mathematics. It is closely related to the mathematical constant $e$.

**Step 1: Calculate the first values of the sequence.**

For $n=1$:

$$
a_1=\left(1+\frac{1}{1}\right)^1=2
$$

For $n=2$:

$$
a_2=\left(1+\frac{1}{2}\right)^2
$$

$$
a_2=1.5^2=2.25
$$

For $n=5$:

$$
a_5=\left(1+\frac{1}{5}\right)^5
$$

$$
a_5=1.2^5=2.48832
$$

For $n=10$:

$$
a_{10}=\left(1+\frac{1}{10}\right)^{10}
$$

$$
a_{10}\approx2.593742
$$

**Step 2: Calculate larger values.**

| $n$ | $a_n=(1+1/n)^n$ |
|---:|---:|
| 1 | 2.000000 |
| 2 | 2.250000 |
| 5 | 2.488320 |
| 10 | 2.593742 |
| 20 | 2.653298 |
| 50 | 2.691588 |
| 100 | 2.704814 |
| 1000 | 2.716924 |

We can observe that the values gradually approach approximately 2.71828.

**Step 3: Identify the classical limit.**

The number $e$ is defined by the following limit:

$$
e=\lim_{n\to\infty}\left(1+\frac{1}{n}\right)^n
$$

Its approximate value is:

$$
e\approx2.718281828
$$

Therefore:

$$
\lim_{n\to\infty}\left(1+\frac{1}{n}\right)^n=e
$$

**Step 4: Explain why numerical evidence is not a proof.**

Calculating several terms helps us understand the behavior of a sequence.

However, numerical calculations alone cannot prove that a sequence converges to a particular value.

For example:

- We can calculate only a finite number of terms.
- The values may appear to approach a number but behave differently for larger values of $n$.
- A mathematical limit requires showing what happens as $n$ approaches infinity, not just observing a few terms.

The classical limit theorem establishes the result rigorously.

### Final Answer

$$
\boxed{\lim_{n\to\infty}\left(1+\frac{1}{n}\right)^n=e}
$$

Where:

$$
\boxed{e\approx2.718281828}
$$

**Conclusion:**

Numerical calculations suggest that the sequence approaches $e$, but the mathematical definition and proof of the classical limit establish the result.
