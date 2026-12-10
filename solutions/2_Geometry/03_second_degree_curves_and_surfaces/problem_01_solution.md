# Exercise 1. Recognizing Curves from Canonical Form

## Question

Recognize the curves:

$$
x^2+y^2=9
$$

$$
\frac{x^2}{16}+\frac{y^2}{9}=1
$$

$$
y^2=8x
$$

$$
\frac{x^2}{9}-\frac{y^2}{4}=1
$$

For each one, identify the most important features and make a sketch. Explain which parts of the equation let you recognize the type of curve.

## Solution

### 1. First Equation – Circle

Given:

$$
x^2+y^2=9
$$

The standard equation of a circle is:

$$
(x-h)^2+(y-k)^2=r^2
$$

Comparing the equations:

$$
h=0,\qquad k=0,\qquad r^2=9
$$

Therefore:

$$
r=3
$$

**Important features:**

- Type: Circle
- Center: (0,0)
- Radius: 3
- x-intercepts: (3,0), (-3,0)
- y-intercepts: (0,3), (0,-3)

The equation represents a circle because both squared variables have positive coefficients equal to 1.

**Sketch:**

```text
                  y
                  ^
                  |
              . (0,3) .
           .             .
         .                 .
(-3,0) *--------+--------* (3,0) ---> x
         .       |         .
           .     |       .
              . (0,-3) .
                  |
```

The sketch shows a circle centered at the origin with radius 3.

### 2. Second Equation – Ellipse

Given:

$$
\frac{x^2}{16}+\frac{y^2}{9}=1
$$

The standard equation of an ellipse is:

$$
\frac{x^2}{a^2}+\frac{y^2}{b^2}=1
$$

Comparing:

$$
a^2=16\Rightarrow a=4
$$

$$
b^2=9\Rightarrow b=3
$$

**Important features:**

- Type: Ellipse
- Center: (0,0)
- Horizontal semiaxis: 4
- Vertical semiaxis: 3
- Horizontal vertices: (4,0), (-4,0)
- Vertical vertices: (0,3), (0,-3)

Since 4 is greater than 3, the ellipse is stretched more along the x-axis.

We recognize an ellipse because both squared variables have positive coefficients, but their denominators are different.

**Sketch:**

```text
                    y
                    ^
                . (0,3) .
             .             .
          .                   .
(-4,0) *---------+-----------* (4,0) ---> x
          .       |           .
             .    |        .
                . (0,-3) .
                    |
```

The sketch shows an ellipse that is wider horizontally than vertically.

### 3. Third Equation – Parabola

Given:

$$
y^2=8x
$$

The standard equation of a parabola opening to the right is:

$$
y^2=4px
$$

Comparing:

$$
4p=8
$$

$$
p=2
$$

**Important features:**

- Type: Parabola
- Vertex: (0,0)
- Focus: (2,0)
- Directrix: x = -2
- Axis of symmetry: x-axis
- Opening direction: Positive x-direction

The parabola opens to the right because the coefficient of x is positive.

**Sketch:**

```text
                     y
                     ^
                     |
                     |              .
                     |          .
                     |      .
                     |   .
---------------------V----------------------> x
                   (0,0)   (2,0)
                     |   .
                     |      .
                     |          .
                     |              .
                     |
```

The vertex is at the origin, and the parabola opens toward the positive x-direction. It is symmetric about the x-axis.

### 4. Fourth Equation – Hyperbola

Given:

$$
\frac{x^2}{9}-\frac{y^2}{4}=1
$$

The standard equation of a horizontal hyperbola is:

$$
\frac{x^2}{a^2}-\frac{y^2}{b^2}=1
$$

Comparing:

$$
a^2=9\Rightarrow a=3
$$

$$
b^2=4\Rightarrow b=2
$$

**Important features:**

- Type: Hyperbola
- Center: (0,0)
- Horizontal parameter: 3
- Vertical parameter: 2
- Vertices: (3,0), (-3,0)
- Opening direction: Left and right

The asymptotes are calculated using:

$$
y=\pm\frac{b}{a}x
$$

Substitute the values:

$$
y=\pm\frac{2}{3}x
$$

Therefore
