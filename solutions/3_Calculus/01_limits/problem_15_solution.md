# Exercise 15 – Numerical and Graphical Investigation of Limits

## Question

Choose one sequence and one function from this exercise set.

For each one:

1. Compute numerical values in a table.
2. For the function, investigate values from both the left and the right.
3. Sketch the behavior using actual graphs. Show the discrete sequence points for the sequence and the function graph with its missing point.
4. Compare the numerical and graphical observations with the analytical limit.
5. Explain why finite numerical observations and sketches are not mathematical proofs.

## Solution

For this exercise, we choose the following sequence and function.

**Chosen sequence:**

$$
a_n=\left(\frac{2}{3}\right)^n
$$

**Chosen function:**

$$
f(x)=\frac{x^2-4x+3}{x-3}
$$

### Part A: Investigating the Sequence

We have:

$$
a_n=\left(\frac{2}{3}\right)^n
$$

**Step 1: Calculate numerical values.**

| n | a_n |
|---:|---:|
| 1 | 0.666667 |
| 2 | 0.444444 |
| 3 | 0.296296 |
| 4 | 0.197531 |
| 5 | 0.131687 |
| 10 | 0.017342 |
| 20 | 0.000301 |

**Step 2: Analyze the numerical values.**

As n increases, the values become smaller and approach zero.

$$
\lim_{n\to\infty}\left(\frac{2}{3}\right)^n=0
$$

**Step 3: Analytical verification.**

Since:

$$
0<\frac{2}{3}<1
$$

a positive exponential sequence with a base between zero and one converges to zero.

Therefore:

$$
\lim_{n\to\infty}a_n=0
$$

**Step 4: Sketch the sequence.**

The graph consists of separate discrete points, not a continuous curve. Each point represents one term of the sequence. The points approach zero as n increases.

### Part B: Investigating the Function

We have:

$$
f(x)=\frac{x^2-4x+3}{x-3}
$$

We want to investigate the limit as x approaches 3.

**Step 1: Simplify the function.**

Factor the numerator:

$$
x^2-4x+3=(x-1)(x-3)
$$

Therefore:

$$
f(x)=\frac{(x-1)(x-3)}{x-3}
$$

For x not equal to 3:

$$
f(x)=x-1
$$

**Step 2: Calculate values from the left.**

We choose values smaller than 3.

| x | f(x) |
|---:|---:|
| 2.0 | 1.0 |
| 2.5 | 1.5 |
| 2.9 | 1.9 |
| 2.99 | 1.99 |
| 2.999 | 1.999 |

As x approaches 3 from the left, the function values approach 2.

**Step 3: Calculate values from the right.**

We choose values greater than 3.

| x | f(x) |
|---:|---:|
| 4.0 | 3.0 |
| 3.5 | 2.5 |
| 3.1 | 2.1 |
| 3.01 | 2.01 |
| 3.001 | 2.001 |

As x approaches 3 from the right, the function values also approach 2.

**Step 4: Calculate the analytical limit.**

We have:

$$
\lim_{x\to3}\frac{x^2-4x+3}{x-3}
$$

After simplification:

$$
=\lim_{x\to3}(x-1)
$$

Substitute x = 3:

$$
=3-1
$$

$$
=2
$$

Therefore:

$$
\lim_{x\to3}f(x)=2
$$

The function is not defined at x = 3, but its limit exists.

### Part C: Graphical Investigation

The simplified function is:

$$
f(x)=x-1,\qquad x\neq3
$$

Its graph is a straight line with a missing point at (3, 2).

The left and right branches approach the same height, 2, as x approaches 3.

The graph therefore confirms that:

$$
\lim_{x\to3}f(x)=2
$$

### Part D: Why Numerical and Graphical Evidence Is Not a Proof

Numerical tables and graphs are useful tools for understanding the behavior of sequences and functions.

However, they do not provide a complete mathematical proof.

There are several reasons:

- A numerical table contains only a finite number of values.
- A graph has limited visual accuracy and resolution.
- Values may appear to approach a particular number without proving that they actually converge to it.
- A mathematical proof must establish the behavior for all sufficiently large n or for all sufficiently small distances from the limiting point.

### Final Answer

For the chosen sequence:

$$
\lim_{n\to\infty}\left(\frac{2}{3}\right)^n=0
$$

For the chosen function:

$$
\lim_{x\to3}\frac{x^2-4x+3}{x-3}=2
$$

**Conclusion:**

Numerical calculations and graphical observations support our understanding of limits, but analytical reasoning is necessary to establish mathematical results rigorously.
## Sequence Graph

![Sequence graph](./exercise15_sequence_sketch.png)

## Function Graph

![Function graph](./exercise15_function_sketch.png)
