# Exercise 8 – Rationalizing a Square Root Expression

## Question

Compute the following limit:

$$
\lim_{x\to4}\frac{\sqrt{x}-2}{x-4}
$$

Use rationalization to simplify the expression.

Compare the rationalization method used in this exercise with the conjugate method used for sequences in Exercise 3. Explain how both methods use the difference-of-squares identity and how they resolve different indeterminate forms: infinity minus infinity in Exercise 3 and 0/0 in this exercise.

## Solution

We are given:

$$
\lim_{x\to4}\frac{\sqrt{x}-2}{x-4}
$$

**Step 1: Try direct substitution.**

Substitute x = 4:

$$
=\frac{\sqrt{4}-2}{4-4}
$$

$$
=\frac{2-2}{0}
$$

$$
=\frac{0}{0}
$$

This is an indeterminate form.

Therefore, we need to simplify the expression before evaluating the limit.

**Step 2: Identify the conjugate.**

The numerator is:

$$
\sqrt{x}-2
$$

Its conjugate is:

$$
\sqrt{x}+2
$$

**Step 3: Multiply by the conjugate.**

$$
=\lim_{x\to4}
\frac{\sqrt{x}-2}{x-4}
\cdot
\frac{\sqrt{x}+2}{\sqrt{x}+2}
$$

**Step 4: Apply the difference-of-squares identity.**

Recall:

$$
(a-b)(a+b)=a^2-b^2
$$

Therefore:

$$
=\lim_{x\to4}
\frac{x-4}{(x-4)(\sqrt{x}+2)}
$$

**Step 5: Cancel the common factor.**

For x not equal to 4:

$$
=\lim_{x\to4}\frac{1}{\sqrt{x}+2}
$$

**Step 6: Evaluate the limit.**

Substitute x = 4:

$$
=\frac{1}{\sqrt{4}+2}
$$

$$
=\frac{1}{2+2}
$$

$$
=\frac{1}{4}
$$

**Step 7: Compare with the conjugate method in Exercise 3.**

Both Exercise 3 and this exercise use the conjugate to apply the difference-of-squares identity.

In Exercise 3, the original expression had the indeterminate form:

$$
\infty-\infty
$$

Multiplying by the conjugate transformed the difference of two large expressions into a difference of squares. This allowed the large squared terms to cancel and simplified the expression.

In this exercise, direct substitution produces:

$$
\frac{0}{0}
$$

Multiplying by the conjugate transforms the numerator into:

$$
(\sqrt{x}-2)(\sqrt{x}+2)=x-4
$$

The factor x - 4 then cancels with the denominator, allowing us to evaluate the limit.

Therefore, both methods use the same algebraic identity, but they resolve different indeterminate forms. Exercise 3 resolves infinity minus infinity, while Exercise 8 resolves zero divided by zero.

### Final Answer

$$
\boxed{\frac{1}{4}}
$$

**Conclusion:**

Rationalization uses the conjugate and the difference-of-squares identity to simplify expressions containing square roots. The same algebraic technique can resolve different indeterminate forms, depending on the original limit.
