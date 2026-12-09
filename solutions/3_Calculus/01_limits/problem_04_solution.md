## Exercise 4 – Convergence, Divergence and Oscillation

### Question

For each of the following sequences, determine whether it converges or diverges. If it converges, find its limit. If it diverges, explain why.

**a)**

$$
a_n=\left(\frac{2}{3}\right)^n
$$

**b)**

$$
b_n=\left(\frac{3}{2}\right)^n
$$

**c)**

$$
c_n=(-1)^n
$$

**d)**

$$
d_n=\frac{(-1)^n}{n}
$$

### Solution

### Part A

We have:

$$
a_n=\left(\frac{2}{3}\right)^n
$$

**Step 1: Identify the base.**

The base is:

$$
\frac{2}{3}
$$

Since:

$$
0<\frac{2}{3}<1
$$

a positive exponential sequence with a base between 0 and 1 approaches zero.

**Step 2: Calculate the limit.**

$$
\lim_{n\to\infty}\left(\frac{2}{3}\right)^n=0
$$

Therefore, the sequence converges to zero.

### Part B

We have:

$$
b_n=\left(\frac{3}{2}\right)^n
$$

**Step 1: Identify the base.**

The base is:

$$
\frac{3}{2}>1
$$

When a positive number greater than 1 is raised to increasingly large powers, its value increases without bound.

**Step 2: Calculate the limit.**

$$
\lim_{n\to\infty}\left(\frac{3}{2}\right)^n=+\infty
$$

Therefore, the sequence diverges to positive infinity.

### Part C

We have:

$$
c_n=(-1)^n
$$

**Step 1: Examine the first terms.**

$$
c_1=-1
$$

$$
c_2=1
$$

$$
c_3=-1
$$

$$
c_4=1
$$

$$
c_5=-1
$$

The sequence alternates between -1 and 1.

**Step 2: Examine the even and odd terms.**

For even values of $n$:

$$
c_{2n}=1
$$

For odd values of $n$:

$$
c_{2n-1}=-1
$$

These two subsequences approach different values.

Therefore, the sequence does not have a single limit.

### Part D

We have:

$$
d_n=\frac{(-1)^n}{n}
$$

**Step 1: Examine the first terms.**

$$
d_1=-1
$$

$$
d_2=\frac{1}{2}
$$

$$
d_3=-\frac{1}{3}
$$

$$
d_4=\frac{1}{4}
$$

$$
d_5=-\frac{1}{5}
$$

The signs alternate, but the absolute values become smaller.

**Step 2: Use the absolute value.**

$$
|d_n|=\frac{1}{n}
$$

We know that:

$$
\lim_{n\to\infty}\frac{1}{n}=0
$$

By the Squeeze Theorem:

$$
-\frac{1}{n}
\leq
\frac{(-1)^n}{n}
\leq
\frac{1}{n}
$$

Since both bounds approach zero:

$$
\lim_{n\to\infty}\frac{(-1)^n}{n}=0
$$

Therefore, the sequence converges to zero.

### Final Answer

| Sequence | Behavior | Limit |
|---|---|---|
| $a_n=(2/3)^n$ | Convergent | 0 |
| $b_n=(3/2)^n$ | Diverges to infinity | $+\infty$ |
| $c_n=(-1)^n$ | Oscillating | Does not exist |
| $d_n=(-1)^n/n$ | Convergent | 0 |

**Conclusion:**

A sequence can alternate between positive and negative values and still converge to zero if its absolute values approach zero.
