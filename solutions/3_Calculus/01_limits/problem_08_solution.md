## Exercise 8 – Rationalizing a Square Root Expression

### Question

Compute the following limit:

$$
\lim_{x\to4}\frac{\sqrt{x}-2}{x-4}
$$

Use rationalization to simplify the expression.

### Solution

We are given:

$$
\lim_{x\to4}\frac{\sqrt{x}-2}{x-4}
$$

**Step 1: Try direct substitution.**

Substitute $x=4$:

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

Therefore, we need to simplify the expression.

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

**Step 4: Apply the difference of squares identity.**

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

For $x\neq4$:

$$
=\lim_{x\to4}\frac{1}{\sqrt{x}+2}
$$

**Step 6: Evaluate the limit.**

Substitute $x=4$:

$$
=\frac{1}{\sqrt{4}+2}
$$

$$
=\frac{1}{2+2}
$$

$$
=\frac{1}{4}
$$

### Final Answer

$$
\boxed{\frac{1}{4}}
$$

Rationalization removes the square root from the numerator and allows us to simplify the expression before evaluating the limit.
