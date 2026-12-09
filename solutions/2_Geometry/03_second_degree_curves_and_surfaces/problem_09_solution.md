# Exercise 9. Ellipsoid and Its Cross-Sections

## Question

Consider

$$
\frac{x^2}{9}+\frac{y^2}{4}+\frac{z^2}{16}=1
$$

Give the semiaxis lengths, describe the cross-section \(z=0\), and explain how the cross-sections \(z=c\) change for \(|c|<4\).

## Solution

### Step 1. Identify the Standard Form

The standard equation of an ellipsoid is:

$$
\frac{x^2}{a^2}+\frac{y^2}{b^2}+\frac{z^2}{c^2}=1
$$

Comparing with the given equation:

$$
\frac{x^2}{9}+\frac{y^2}{4}+\frac{z^2}{16}=1
$$

we obtain:

$$
a^2=9
$$

$$
b^2=4
$$

$$
c^2=16
$$

Taking the square roots:

$$
a=3,\qquad b=2,\qquad c=4
$$

Therefore, the semiaxis lengths are:

- x-direction: 3
- y-direction: 2
- z-direction: 4

The longest semiaxis is along the z-axis.

### Step 2. Describe the Cross-Section at \(z=0\)

To find the cross-section in the xy-plane, substitute:

$$
z=0
$$

Into the original equation:

$$
\frac{x^2}{9}+\frac{y^2}{4}+\frac{0^2}{16}=1
$$

Simplify:

$$
\boxed{\frac{x^2}{9}+\frac{y^2}{4}=1}
$$

This is an ellipse in the xy-plane.

Its semiaxis lengths are:

$$
a=3,\qquad b=2
$$

Its intercepts are:

$$
(3,0),\quad(-3,0)
$$

$$
(0,2),\quad(0,-2)
$$

Therefore, the cross-section at \(z=0\) is a horizontally stretched ellipse.

### Step 3. Find the General Cross-Section at \(z=c\)

Now consider a horizontal plane:

$$
z=c
$$

Substitute into the ellipsoid equation:

$$
\frac{x^2}{9}+\frac{y^2}{4}+\frac{c^2}{16}=1
$$

Move the constant term to the right-hand side:

$$
\frac{x^2}{9}+\frac{y^2}{4}=1-\frac{c^2}{16}
$$

For the cross-section to exist as a non-degenerate ellipse, the right-hand side must be positive:

$$
1-\frac{c^2}{16}>0
$$

Therefore:

$$
|c|<4
$$

Divide both sides by the right-hand side:

$$
\boxed{
\frac{x^2}{9(1-c^2/16)}
+
\frac{y^2}{4(1-c^2/16)}
=1
}
$$

This is the equation of an ellipse.

### Step 4. Find the Semiaxis Lengths of the Cross-Section

The horizontal semiaxis is:

$$
\boxed{a_c=3\sqrt{1-\frac{c^2}{16}}}
$$

The vertical semiaxis is:

$$
\boxed{b_c=2\sqrt{1-\frac{c^2}{16}}}
$$

These formulas show that both semiaxis lengths depend on the value of \(c\).

### Step 5. Explain How the Cross-Sections Change

Consider different values of \(c\).

**Case 1: \(c=0\)**

$$
a_c=3\sqrt{1}=3
$$

$$
b_c=2\sqrt{1}=2
$$

The ellipse has its maximum size.

**Case 2: \(c=2\)**

$$
a_c=3\sqrt{1-\frac{4}{16}}
$$

$$
a_c=\frac{3\sqrt3}{2}
$$

And:

$$
b_c=2\sqrt{1-\frac{4}{16}}
$$

$$
b_c=\frac{\sqrt3}{1}
$$

Therefore, both semiaxes become smaller.

**Case 3: \(c=4\)**

$$
1-\frac{16}{16}=0
$$

The equation becomes:

$$
x^2+y^2=0
$$

The cross-section is a single point.

**Case 4: \(|c|>4\)**

The right-hand side becomes negative.

There are no real points in the cross-section.

### Step 6. Describe the Sketch

The ellipsoid is centered at the origin.

Its dimensions are:

- 6 units along the x-axis.
- 4 units along the y-axis.
- 8 units along the z-axis.

The horizontal cross-sections are ellipses.

The largest ellipse occurs at \(z=0\). As we move upward or downward along the z-axis, the ellipses become progressively smaller until they reach a single point at \(z=4\) and \(z=-4\).

## Final Answer

The given equation is:

$$
\boxed{\frac{x^2}{9}+\frac{y^2}{4}+\frac{z^2}{16}=1}
$$

The semiaxis lengths are:

$$
\boxed{a=3,\qquad b=2,\qquad c=4}
$$

The cross-section at \(z=0\) is:

$$
\boxed{\frac{x^2}{9}+\frac{y^2}{4}=1}
$$

For a general cross-section \(z=c\):

$$
\boxed{\frac{x^2}{9}+\frac{y^2}{4}=1-\frac{c^2}{16}}
$$

For \(|c|<4\), the cross-sections are ellipses.

As \(|c|\) increases, the ellipses become smaller. At \(c=\pm4\), they become single points, and for \(|c|>4\), no real cross-sections exist.
