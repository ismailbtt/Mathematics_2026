## Exercise 9 – One-Sided Limits and Vertical Asymptotes

### Question

Analyze the left-hand and right-hand limits of the following function as $x$ approaches $2$:

$$
f(x)=\frac{1}{x-2}
$$

Determine whether the two-sided limit exists and explain the vertical asymptote.

### Solution

We are given:

$$
f(x)=\frac{1}{x-2}
$$

We need to calculate two one-sided limits:

1. The left-hand limit as $x\to2^-$.
2. The right-hand limit as $x\to2^+$.

### Step 1: Calculate the left-hand limit.

The notation $x\to2^-$ means that $x$ approaches $2$ from values smaller than $2$.

For example:

$$
x=1.9,\quad x=1.99,\quad x=1.999
$$

In these cases, $x-2$ is negative and approaches zero.

Therefore:

$$
\lim_{x\to2^-}\frac{1}{x-2}=-\infty
$$

### Step 2: Calculate the right-hand limit.

The notation $x\to2^+$ means that $x$ approaches $2$ from values greater than $2$.

For example:

$$
x=2.1,\quad x=2.01,\quad x=2.001
$$

In these cases, $x-2$ is positive and approaches zero.

Therefore:

$$
\lim_{x\to2^+}\frac{1}{x-2}=+\infty
$$

### Step 3: Determine whether the two-sided limit exists.

For a two-sided limit to exist as a finite real number, the left-hand and right-hand limits must be equal.

However:

$$
\lim_{x\to2^-}\frac{1}{x-2}=-\infty
$$

and:

$$
\lim_{x\to2^+}\frac{1}{x-2}=+\infty
$$

The two sides approach different infinities.

Therefore, the two-sided limit does not exist as a finite real number.

### Step 4: Identify the vertical asymptote.

The denominator becomes zero when:

$$
x-2=0
$$

Solving:

$$
x=2
$$

Since the function becomes unbounded near $x=2$, the vertical asymptote is:

$$
x=2
$$

### Final Answer

**Left-hand limit:**

$$
\boxed{\lim_{x\to2^-}\frac{1}{x-2}=-\infty}
$$

**Right-hand limit:**

$$
\boxed{\lim_{x\to2^+}\frac{1}{x-2}=+\infty}
$$

**Two-sided limit:**

$$
\boxed{\lim_{x\to2}\frac{1}{x-2}\text{ does not exist}}
$$

**Vertical asymptote:**

$$
\boxed{x=2}
$$
