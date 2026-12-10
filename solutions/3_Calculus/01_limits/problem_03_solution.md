# Exercise 3. A Square Root and Removing an Indeterminate Form

## Question

Compute the following limit:

$$
\lim_{n\to\infty}\left(\sqrt{n^2+5n}-n\right)
$$

Use the conjugate expression to simplify the expression and remove the indeterminate form.

Explain why multiplying by the conjugate works, how it eliminates the difference between two large expressions, and why this transformation makes it possible to calculate the limit.

## Solution

### Step 1. Identify the Indeterminate Form

We are given:

$$
\lim_{n\to\infty}\left(\sqrt{n^2+5n}-n\right)
$$

As n approaches infinity:

$$
\sqrt{n^2+5n}\to\infty
$$

and:

$$
n\to\infty
$$

Therefore, the expression has the indeterminate form:

$$
\infty-\infty
$$

Direct substitution does not allow us to determine the limit.

### Step 2. Multiply by the Conjugate

The conjugate of the expression is:

$$
\sqrt{n^2+5n}+n
$$

Multiply the original expression by this conjugate divided by itself:

$$
=\lim_{n\to\infty}
\left(\sqrt{n^2+5n}-n\right)
\frac{\sqrt{n^2+5n}+n}
{\sqrt{n^2+5n}+n}
$$

### Step 3. Apply the Difference of Squares Identity

Recall the identity:

$$
(a-b)(a+b)=a^2-b^2
$$

Using this identity:

$$
=\lim_{n\to\infty}
\frac{(\sqrt{n^2+5n})^2-n^2}
{\sqrt{n^2+5n}+n}
$$

Simplify the numerator:

$$
=\lim_{n\to\infty}
\frac{n^2+5n-n^2}
{\sqrt{n^2+5n}+n}
$$

Therefore:

$$
=\lim_{n\to\infty}
\frac{5n}{\sqrt{n^2+5n}+n}
$$

### Step 4. Divide by n

Divide both the numerator and denominator by n:

$$
=\lim_{n\to\infty}
\frac{5}
{\sqrt{1+\frac{5}{n}}+1}
$$

### Step 5. Calculate the Limit

As n approaches infinity:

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

The final result is:

$$
\boxed{\frac{5}{2}}
$$

### Step 6. Explain Why Multiplication by the Conjugate Works

Multiplication by the conjugate removes the square root difference in the numerator by using the difference of squares identity.

The original expression contains two large quantities:

$$
\sqrt{n^2+5n}
$$

and:

$$
n
$$

Both approach infinity, so their difference has the indeterminate form infinity minus infinity.

Multiplying by the conjugate transforms the difference into a difference of squares:

$$
(\sqrt{n^2+5n}-n)(\sqrt{n^2+5n}+n)
$$

This simplifies to:

$$
n^2+5n-n^2=5n
$$

The two large squared terms cancel each other.

As a result, the numerator becomes a much simpler expression, 5n, instead of a difference between two large quantities.

After dividing by n, the expression becomes:

$$
\frac{5}{\sqrt{1+\frac{5}{n}}+1}
$$

Now the limit can be calculated directly because the indeterminate form has been removed.

### Final Answer

$$
\boxed{\lim_{n\to\infty}\left(\sqrt{n^2+5n}-n\right)=\frac{5}{2}}
$$

The conjugate technique works because it converts a difference involving square roots into a difference of squares, allowing the large terms to cancel and making the limit easier to evaluate.
