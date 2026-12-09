# Exercise 12. Recognizing a Surface from Cross-Sections

## Question

A certain surface has the following properties:

- The cross-section \(z=0\) is a point.
- For \(z>0\), the cross-sections \(z=\mathrm{const}\) are circles with increasing radius.
- Vertical cross-sections through the \(Oz\) axis are parabolas.

Propose a simple equation for such a surface and justify your choice.

## Solution

### Step 1. Analyze the Cross-Section at \(z=0\)

We are told that the cross-section at:

$$
z=0
$$

is a single point.

A simple equation that gives a point at \(z=0\) is:

$$
x^2+y^2=0
$$

Since both squares must equal zero:

$$
x=0,\qquad y=0
$$

Therefore, the cross-section consists only of the origin:

$$
\boxed{(0,0,0)}
$$

### Step 2. Analyze the Horizontal Cross-Sections

For \(z>0\), the cross-sections are circles with increasing radius.

The standard equation of a circle centered at the origin is:

$$
x^2+y^2=r^2
$$

To make the radius increase as \(z\) increases, we can choose:

$$
r^2=z
$$

Therefore:

$$
\boxed{x^2+y^2=z}
$$

The radius of each horizontal cross-section is:

$$
\boxed{r=\sqrt z}
$$

As \(z\) increases, the radius increases.

For example:

**When \(z=1\):**

$$
x^2+y^2=1
$$

$$
r=1
$$

**When \(z=4\):**

$$
x^2+y^2=4
$$

$$
r=2
$$

**When \(z=9\):**

$$
x^2+y^2=9
$$

$$
r=3
$$

This confirms that the circular cross-sections become larger as \(z\) increases.

### Step 3. Analyze the Vertical Cross-Sections

The problem states that vertical cross-sections through the \(Oz\) axis are parabolas.

To check this, consider the plane:

$$
y=0
$$

Substitute into the proposed equation:

$$
x^2+0^2=z
$$

Therefore:

$$
\boxed{z=x^2}
$$

This is an upward-opening parabola in the xz-plane.

Now consider the plane:

$$
x=0
$$

Substitute:

$$
0^2+y^2=z
$$

Therefore:

$$
\boxed{z=y^2}
$$

This is also an upward-opening parabola in the yz-plane.

Both vertical cross-sections are parabolas.

### Step 4. Identify the Surface

The proposed equation is:

$$
\boxed{z=x^2+y^2}
$$

It satisfies all the given conditions:

1. At \(z=0\), the cross-section is a single point.
2. For \(z>0\), the horizontal cross-sections are circles.
3. The radius increases as \(z\) increases.
4. The vertical cross-sections through the z-axis are parabolas.

Therefore, the equation correctly describes the required surface.

### Step 5. Describe the Sketch

The surface begins at the origin:

$$
(0,0,0)
$$

It opens upward along the positive z-direction.

Its horizontal cross-sections are circles, and its vertical cross-sections are upward-opening parabolas.

The sketch should show a bowl-shaped surface with its lowest point at the origin.

## Final Answer

A suitable equation is:

$$
\boxed{z=x^2+y^2}
$$

The horizontal cross-sections are:

$$
x^2+y^2=c
$$

Their radius is:

$$
\boxed{r=\sqrt c}
$$

The vertical cross-sections are:

$$
y=0\Rightarrow z=x^2
$$

$$
x=0\Rightarrow z=y^2
$$

At \(z=0\), the surface contains only the origin.

The equation satisfies all the conditions and represents an upward-opening circular paraboloid.
