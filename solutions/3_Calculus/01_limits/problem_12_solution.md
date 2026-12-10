# Exercise 12 – Exponential Limit

## Question

Compute the following limit:

$$
\lim_{x\to0}(1+3x)^{1/x}
$$

Connect the result with the classical limit from Exercise 5:

$$
\lim_{t\to0}(1+t)^{1/t}=e
$$

Show the appropriate substitution and explain how the original expression can be transformed into a power of the classical exponential limit.

## Solution

We are given:

$$
\lim_{x\to0}(1+3x)^{1/x}
$$

This limit is related to the classical exponential limit studied in Exercise 5:

$$
\lim_{t\to0}(1+t)^{1/t}=e
$$

**Step 1: Introduce a substitution.**

Let:

$$
t=3x
$$

Then:

$$
x=\frac{t}{3}
$$

As x approaches 0, t also approaches 0.

**Step 2: Rewrite the expression.**

Starting with:

$$
(1+3x)^{1/x}
$$

Using the substitution \(t=3x\):

$$
=(1+t)^{3/t}
$$

Using the exponent property:

$$
a^{3/t}=(a^{1/t})^3
$$

we obtain:

$$
=\left((1+t)^{1/t}\right)^3
$$

Therefore, the original limit becomes:

$$
\lim_{t\to0}\left((1+t)^{1/t}\right)^3
$$

**Step 3: Apply the classical limit from Exercise 5.**

From Exercise 5, we know that:

$$
\lim_{t\to0}(1+t)^{1/t}=e
$$

Using the limit rule for powers:

$$
\lim_{t\to0}\left((1+t)^{1/t}\right)^3
=
\left(\lim_{t\to0}(1+t)^{1/t}\right)^3
$$

Therefore:

$$
=e^3
$$

**Step 4: Explain the connection with Exercise 5.**

In Exercise 5, we studied the classical limit:

$$
\lim_{n\to\infty}\left(1+\frac{1}{n}\right)^n=e
$$

This result is connected to the exponential limit used here. By setting:

$$
t=\frac{1}{n}
$$

we obtain:

$$
\left(1+\frac{1}{n}\right)^n
=
(1+t)^{1/t}
$$

As n approaches infinity, t approaches zero. Thus, the classical limit from Exercise 5 corresponds to the exponential limit:

$$
\lim_{t\to0}(1+t)^{1/t}=e
$$

In this exercise, the substitution \(t=3x\) allows us to use the same classical limit, but the exponent introduces a third power. That is why the result is \(e^3\) instead of e.

### Final Answer

$$
\boxed{e^3}
$$

**Conclusion:**

The result follows from the classical exponential limit in Exercise 5. The substitution \(t=3x\) transforms the original expression into the third power of the classical limit, giving \(e^3\).
