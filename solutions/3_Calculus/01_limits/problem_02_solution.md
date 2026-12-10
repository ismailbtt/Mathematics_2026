# Exercise 2 – Comparing Polynomial Degrees

## Question

Compute the following limits:

**a)**

\[
\lim_{n\to\infty}\frac{3n+1}{n^2+4}
\]

**b)**

\[
\lim_{n\to\infty}\frac{2n^3-n}{5n^2+1}
\]

Compare the two cases by examining the degrees of the numerator and denominator.

After calculating both limits, formulate a general rule describing how the degrees of the numerator and denominator determine the limit of a rational function as \(n\to\infty\).

## Solution

### Part A

We are given:

\[
\lim_{n\to\infty}\frac{3n+1}{n^2+4}
\]

**Step 1: Identify the polynomial degrees.**

- The numerator has degree 1.
- The denominator has degree 2.

Since the denominator has a higher degree, the fraction approaches zero.

**Step 2: Divide every term by \(n^2\).**

\[
=\lim_{n\to\infty}
\frac{\frac{3}{n}+\frac{1}{n^2}}
{1+\frac{4}{n^2}}
\]

**Step 3: Apply the limit.**

As \(n\to\infty\):

\[
\frac{3}{n}\to0
\]

\[
\frac{1}{n^2}\to0
\]

\[
\frac{4}{n^2}\to0
\]

Therefore:

\[
=\frac{0+0}{1+0}
\]

\[
=0
\]

Thus:

\[
\boxed{0}
\]

### Part B

We are given:

\[
\lim_{n\to\infty}\frac{2n^3-n}{5n^2+1}
\]

**Step 1: Identify the polynomial degrees.**

- The numerator has degree 3.
- The denominator has degree 2.

Since the numerator has a higher degree, the fraction increases without bound in this example.

**Step 2: Divide every term by \(n^2\).**

\[
=\lim_{n\to\infty}
\frac{2n-\frac{1}{n}}
{5+\frac{1}{n^2}}
\]

**Step 3: Apply the limit.**

As \(n\to\infty\):

\[
\frac{1}{n}\to0
\]

\[
\frac{1}{n^2}\to0
\]

Therefore:

\[
=\lim_{n\to\infty}\frac{2n}{5}
\]

Since \(n\) approaches positive infinity:

\[
=+\infty
\]

Thus:

\[
\boxed{+\infty}
\]

### Step 4: Formulate a General Rule

Consider a rational function:

\[
\frac{P(n)}{Q(n)}
\]

where the degree of the numerator is \(m\), and the degree of the denominator is \(k\).

There are three possible cases:

**Case 1: The numerator has a lower degree than the denominator (\(m<k\)).**

The denominator grows faster than the numerator.

Therefore:

\[
\boxed{\lim_{n\to\infty}\frac{P(n)}{Q(n)}=0}
\]

**Case 2: The numerator and denominator have the same degree (\(m=k\)).**

The limit equals the ratio of their leading coefficients.

If the leading coefficients are \(a\) and \(b\), respectively:

\[
\boxed{\lim_{n\to\infty}\frac{P(n)}{Q(n)}=\frac{a}{b}}
\]

**Case 3: The numerator has a higher degree than the denominator (\(m>k\)).**

The numerator grows faster than the denominator.

The absolute value of the fraction increases without bound. The sign of the limit depends on the ratio of the leading coefficients:

\[
\boxed{
\lim_{n\to\infty}\frac{P(n)}{Q(n)}
=
\begin{cases}
+\infty,&a/b>0\\
-\infty,&a/b<0
\end{cases}
}
\]

### Final Answer

**Part A:**

\[
\boxed{0}
\]

**Part B:**

\[
\boxed{+\infty}
\]

**General Rule:**

- If the numerator has a lower degree than the denominator, the limit is zero.
- If both have the same degree, the limit is the ratio of their leading coefficients.
- If the numerator has a higher degree, the limit is positive or negative infinity, depending on the signs of the leading coefficients.

The highest-degree terms determine the behavior of a rational function as \(n\to\infty\) because lower-degree terms become negligible compared with them.
