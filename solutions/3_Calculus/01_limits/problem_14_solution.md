## Exercise 14 – Limit Involving Cosine

### Question

Compute the following limit:

$$
\lim_{x\to0}\frac{1-\cos x}{x^2}
$$

Use a trigonometric identity and the fundamental trigonometric limit. Do not use L'Hôpital's rule.

### Solution

We are given:

$$
\lim_{x\to0}\frac{1-\cos x}{x^2}
$$

**Step 1: Use a trigonometric identity.**

Recall the identity:

$$
1-\cos x=2\sin^2\left(\frac{x}{2}\right)
$$

Substitute this identity:

$$
=\lim_{x\to0}
\frac{2\sin^2\left(\frac{x}{2}\right)}{x^2}
$$

**Step 2: Rewrite the denominator.**

We can write:

$$
x^2=4\left(\frac{x}{2}\right)^2
$$

Therefore:

$$
=\lim_{x\to0}
\frac{2\sin^2\left(\frac{x}{2}\right)}
{4\left(\frac{x}{2}\right)^2}
$$

Simplifying:

$$
=\frac{1}{2}
\lim_{x\to0}
\frac{\sin^2\left(\frac{x}{2}\right)}
{\left(\frac{x}{2}\right)^2}
$$

**Step 3: Rewrite as a squared fraction.**

$$
=\frac{1}{2}
\lim_{x\to0}
\left(
\frac{\sin(x/2)}{x/2}
\right)^2
$$

**Step 4: Apply the fundamental trigonometric limit.**

We know that:

$$
\lim_{u\to0}\frac{\sin u}{u}=1
$$

Let:

$$
u=\frac{x}{2}
$$

As $x\to0$, $u\to0$.

Therefore:

$$
=\frac{1}{2}\cdot1^2
$$

$$
=\frac{1}{2}
$$

### Final Answer

$$
\boxed{\frac{1}{2}}
$$

The result is obtained using a trigonometric identity and the fundamental trigonometric limit, without applying L'Hôpital's rule.
