# Exercise 5 – The Classical Limit and the Number e

## Question

Compute the following limit:

$$
\lim_{n\to\infty}\left(1+\frac{1}{n}\right)^n
$$

Calculate several values of the sequence numerically for increasing values of n. Compare these computed terms with the analytical limit e. Explain what the numerical values suggest about the behavior of the sequence and why numerical evidence alone is not a mathematical proof of convergence.

## Solution

We are given:

$$
a_n=\left(1+\frac{1}{n}\right)^n
$$

This is a classical limit in mathematics. It is closely related to the mathematical constant e.

**Step 1: Calculate the first values of the sequence.**

For n = 1:

$$
a_1=\left(1+\frac{1}{1}\right)^1=2
$$

For n = 2:

$$
a_2=\left(1+\frac{1}{2}\right)^2
$$

$$
a_2=1.5^2=2.25
$$

For n = 5:

$$
a_5=\left(1+\frac{1}{5}\right)^5
$$

$$
a_5=1.2^5=2.48832
$$

For n = 10:

$$
a_{10}=\left(1+\frac{1}{10}\right)^{10}
$$

$$
a_{10}\approx2.593742
$$

**Step 2: Calculate larger values.**

| n | Sequence value |
|---:|---:|
| 1 | 2.000000 |
| 2 | 2.250000 |
| 5 | 2.488320 |
| 10 | 2.593742 |
| 20 | 2.653298 |
| 50 | 2.691588 |
| 100 | 2.704814 |
| 1000 | 2.716924 |

**Step 3: Compare the numerical values with the analytical limit.**

The analytical limit is the mathematical constant:

$$
e\approx2.718281828
$$

Comparing the calculated terms with e:

- For n = 1, the value is 2.000000, which is relatively far from e.
- For n = 10, the value increases to approximately 2.593742.
- For n = 100, the value is approximately 2.704814, which is closer to e.
- For n = 1000, the value is approximately 2.716924, which is even closer to e.

The numerical values show that as n increases, the sequence approaches the value of e.

**Step 4: Identify the classical limit.**

The number e is defined by the following limit:

$$
e=\lim_{n\to\infty}\left(1+\frac{1}{n}\right)^n
$$

Therefore:

$$
\lim_{n\to\infty}\left(1+\frac{1}{n}\right)^n=e
$$

**Step 5: Explain why numerical evidence is not a mathematical proof.**

Calculating several terms helps us understand the behavior of a sequence and suggests that it approaches e.

However, numerical calculations alone cannot prove convergence because:

- We can calculate only a finite number of terms.
- Values may appear to approach a particular number but behave differently for much larger values of n.
- A mathematical limit requires establishing what happens as n approaches infinity, not simply observing a few numerical results.

The analytical definition of the classical limit establishes rigorously that the sequence converges to e.

### Final Answer

$$
\lim_{n\to\infty}\left(1+\frac{1}{n}\right)^n=e
$$

Where:

$$
e\approx2.718281828
$$

**Conclusion:**

The numerical calculations show that the sequence gets closer to e as n increases. However, these calculations provide evidence rather than proof. The classical limit establishes mathematically that the sequence converges to e.
