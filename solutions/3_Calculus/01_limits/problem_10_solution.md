## Exercise 10 – Continuity of a Piecewise Function

### Question

Find the value of $a$ that makes the following function continuous at $x=2$:

$$
f(x)=
\begin{cases}
ax+1, & x<2\\
x^2-1, & x\geq2
\end{cases}
$$

Compare the left-hand limit, the right-hand limit, and the function value.

### Solution

We are given:

$$
f(x)=
\begin{cases}
ax+1, & x<2\\
x^2-1, & x\geq2
\end{cases}
$$

For a function to be continuous at $x=2$, the following condition must hold:

$$
\lim_{x\to2}f(x)=f(2)
$$

This means that the left-hand limit, right-hand limit, and function value must be equal.

### Step 1: Calculate the left-hand limit.

For $x<2$, the function is:

$$
f(x)=ax+1
$$

Therefore:

$$
\lim_{x\to2^-}f(x)=2a+1
$$

### Step 2: Calculate the right-hand limit.

For $x\geq2$, the function is:

$$
f(x)=x^2-1
$$

Therefore:

$$
\lim_{x\to2^+}f(x)=2^2-1
$$

$$
=4-1
$$

$$
=3
$$

### Step 3: Calculate the function value at $x=2$.

Since the second expression applies when $x\geq2$, we use:

$$
f(2)=2^2-1
$$

$$
f(2)=4-1
$$

$$
f(2)=3
$$

### Step 4: Apply the continuity condition.

For continuity:

$$
\lim_{x\to2^-}f(x)
=
\lim_{x\to2^+}f(x)
=
f(2)
$$

Substituting the calculated values:

$$
2a+1=3
$$

Solve for $a$:

$$
2a=3-1
$$

$$
2a=2
$$

$$
a=1
$$

### Step 5: Verify the result.

Substitute $a=1$ into the left-hand expression:

$$
\lim_{x\to2^-}f(x)=2(1)+1
$$

$$
=3
$$

The right-hand limit is:

$$
\lim_{x\to2^+}f(x)=3
$$

The function value is:

$$
f(2)=3
$$

All three values are equal.

Therefore, the function is continuous at $x=2$.

### Final Answer

$$
\boxed{a=1}
$$

**Continuity verification:**

| Condition | Value |
|---|---:|
| Left-hand limit | 3 |
| Right-hand limit | 3 |
| Function value $f(2)$ | 3 |

Since all three values are equal, the function is continuous at $x=2$.
