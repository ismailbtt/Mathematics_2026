## Exercise 3 – Using the Conjugate

### Question

Compute the following limit:

$$
\lim_{n\to\infty}\left(\sqrt{n^2+5n}-n\right)
$$

Use the conjugate expression to simplify the expression before taking the limit.

### Solution

We are given:

$$
\lim_{n\to\infty}\left(\sqrt{n^2+5n}-n\right)
$$

Direct substitution is not useful because both terms become arbitrarily large.

We can simplify the expression by multiplying by its conjugate.

**Step 1: Identify the conjugate.**

The original expression is:

$$
\sqrt{n^2+5n}-n
$$

Its conjugate is:

$$
\sqrt{n^2+5n}+n
$$

**Step 2: Multiply by the conjugate.**

$$
=\lim_{n\to\infty}
\left(\sqrt{n^2+5n}-n\right)
\frac{\sqrt{n^2+5n}+n}
{\sqrt{n^2+5n}+n}
$$

**Step 3: Apply the difference of squares identity.**

Recall:

$$
(a-b)(a+b)=a^2-b^2
$$

Therefore:

$$
=\lim_{n\to\infty}
\frac{(n^2+5n)-n^2}
{\sqrt{n^2+5n}+n}
$$

Simplifying the numerator:

$$
=\lim_{n\to\infty}
\frac{5n}{\sqrt{n^2+5n}+n}
$$

**Step 4: Factor $n^2$ inside the square root.**

$$
\sqrt{n^2+5n}
=
\sqrt{n^2\left(1+\frac{5}{n}\right)}
$$

Since $n$ approaches positive infinity:

$$
=n\sqrt{1+\frac{5}{n}}
$$

Substitute this into the expression:

$$
=\lim_{n\to\infty}
\frac{5n}{n\sqrt{1+\frac{5}{n}}+n}
$$

**Step 5: Cancel the common factor $n$.**

$$
=\lim_{n\to\infty}
\frac{5}{\sqrt{1+\frac{5}{n}}+1}
$$

**Step 6: Evaluate the limit.**

As $n\to\infty$:

$$
\frac{5}{n}\to0
$$

Therefore:

$$
=\frac{5}{\sqrt{1+0}+1}
$$

$$
=\frac{5}{1+1}
$$

$$
=\frac{5}{2}
$$

### Final Answer

$$
\boxed{\frac{5}{2}}
$$

The conjugate method eliminates the difference between two large terms and transforms the original expression into a simpler fraction.
