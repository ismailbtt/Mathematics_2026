# Exercise 15. Recognition and Sketch Without a Given Name

## Question

Consider the two equations:

\[
4x^2+9y^2-8x+36y+4=0
\]

\[
4x^2+y^2=z^2
\]

For the first equation, reduce it to canonical form, recognize the curve, give its most important features, and make a sketch.

For the second equation, do not begin by using a ready-made name for the surface. First describe the cross-sections \(z=c\) and the cross-sections by the planes \(x=0\) and \(y=0\), paying attention to the different scales along the axes. Only then identify the surface and make a sketch.

---

# Solution

## Part A. First Equation

Given:

\[
4x^2+9y^2-8x+36y+4=0
\]

### Step 1. Group the Variables

Group the terms containing the same variables:

\[
4(x^2-2x)+9(y^2+4y)+4=0
\]

### Step 2. Complete the Square

First, consider the x-terms:

\[
x^2-2x
\]

Take half of the coefficient of x and square it:

\[
\left(\frac{-2}{2}\right)^2=1
\]

Therefore:

\[
x^2-2x=(x-1)^2-1
\]

Now consider the y-terms:

\[
y^2+4y
\]

Take half of the coefficient of y and square it:

\[
\left(\frac{4}{2}\right)^2=4
\]

Therefore:

\[
y^2+4y=(y+2)^2-4
\]

### Step 3. Substitute the Completed Squares

Substitute both expressions into the original equation:

\[
4[(x-1)^2-1]+9[(y+2)^2-4]+4=0
\]

Expand:

\[
4(x-1)^2-4+9(y+2)^2-36+4=0
\]

Simplify the constants:

\[
4(x-1)^2+9(y+2)^2-36=0
\]

Move the constant term to the right-hand side:

\[
4(x-1)^2+9(y+2)^2=36
\]

### Step 4. Obtain the Canonical Form

Divide both sides by 36:

\[
\boxed{
\frac{(x-1)^2}{9}+
\frac{(y+2)^2}{4}=1
}
\]

This is the canonical equation of an ellipse.

### Step 5. Find the Center and Semiaxis Lengths

The standard equation of an ellipse is:

\[
\frac{(x-h)^2}{a^2}+
\frac{(y-k)^2}{b^2}=1
\]

Comparing the equations:

\[
h=1,\qquad k=-2
\]

\[
a^2=9,\qquad b^2=4
\]

Taking the square roots:

\[
a=3,\qquad b=2
\]

Therefore, the center is:

\[
\boxed{C=(1,-2)}
\]

The semiaxis lengths are:

\[
\boxed{a=3,\qquad b=2}
\]

The ellipse is stretched more along the x-axis because the horizontal semiaxis is longer.

### Step 6. Find the Vertices

The horizontal vertices are found by moving 3 units left and right from the center.

Right vertex:

\[
(1+3,-2)=(4,-2)
\]

Left vertex:

\[
(1-3,-2)=(-2,-2)
\]

The vertical vertices are found by moving 2 units up and down from the center.

Upper vertex:

\[
(1,-2+2)=(1,0)
\]

Lower vertex:

\[
(1,-2-2)=(1,-4)
\]

Therefore, the four vertices are:

\[
\boxed{
(4,-2),\quad(-2,-2),\quad(1,0),\quad(1,-4)
}
\]

### Step 7. Sketch the Shifted Ellipse

The ellipse is centered at \(C=(1,-2)\). Its horizontal semiaxis is 3, and its vertical semiaxis is 2.

The ellipse is shifted one unit to the right and two units downward from the origin.

The following sketch shows the center and all four vertices:

```text
                    y
                    ↑
                    |
                    |       ● (1,0)
                    |     .-|-.
                    |   .'  |  '.
--------------------O--/----|----\----------→ x
                    | /     |     \
                    |/      |      \
              ●-----+-------C-------+-----●
           (-2,-2)          (1,-2)        (4,-2)
                    \       |       /
                     '.     |     .'
                       '-.__|__.-'
                          ● (1,-4)
                    |
```

The sketch represents a horizontally stretched ellipse centered at \((1,-2)\), with horizontal radius 3 and vertical radius 2.

---

## Part B. Second Equation

Given:

\[
4x^2+y^2=z^2
\]

We will first examine its cross-sections before identifying the surface.

### Step 1. Find the Horizontal Cross-Sections at \(z=c\)

Substitute:

\[
z=c
\]

Into the original equation:

\[
4x^2+y^2=c^2
\]

Therefore:

\[
\boxed{4x^2+y^2=c^2}
\]

For \(c\neq0\), divide both sides by \(c^2\):

\[
\boxed{
\frac{x^2}{c^2/4}+
\frac{y^2}{c^2}=1
}
\]

This is an ellipse.

Its semiaxis lengths are:

\[
\boxed{a_x=\frac{|c|}{2}}
\]

and:

\[
\boxed{a_y=|c|}
\]

The ellipse is twice as long along the y-direction as along the x-direction.

### Step 2. Analyze Different Values of \(c\)

**Case 1: \(c=0\)**

Substitute:

\[
4x^2+y^2=0
\]

Since both squared terms are nonnegative, the only solution is:

\[
x=0,\qquad y=0
\]

Therefore, the cross-section is a single point:

\[
\boxed{(0,0,0)}
\]

**Case 2: \(c=2\)**

Substitute:

\[
4x^2+y^2=4
\]

Divide by 4:

\[
x^2+\frac{y^2}{4}=1
\]

The semiaxis lengths are:

\[
a_x=1,\qquad a_y=2
\]

**Case 3: \(c=4\)**

Substitute:

\[
4x^2+y^2=16
\]

Divide by 16:

\[
\frac{x^2}{4}+\frac{y^2}{16}=1
\]

The semiaxis lengths are:

\[
a_x=2,\qquad a_y=4
\]

As the absolute value of \(c\) increases, both semiaxis lengths increase.

### Step 3. Find the Cross-Section at \(x=0\)

Substitute:

\[
x=0
\]

Into the original equation:

\[
4(0)^2+y^2=z^2
\]

Simplify:

\[
y^2=z^2
\]

Taking the square root:

\[
\boxed{y=\pm z}
\]

This cross-section consists of two intersecting straight lines in the yz-plane.

### Step 4. Find the Cross-Section at \(y=0\)

Substitute:

\[
y=0
\]

Into the original equation:

\[
4x^2+(0)^2=z^2
\]

Simplify:

\[
4x^2=z^2
\]

Taking the square root:

\[
2x=\pm z
\]

Therefore:

\[
\boxed{z=\pm2x}
\]

This cross-section consists of two intersecting straight lines in the xz-plane.

### Step 5. Analyze the Different Scales Along the Axes

The horizontal cross-sections are ellipses with semiaxis lengths:

\[
a_x=\frac{|c|}{2}
\]

\[
a_y=|c|
\]

This means that the surface expands at different rates along the x and y directions.

The y-direction expands twice as fast as the x-direction.

The vertical cross-sections also show this difference:

- In the yz-plane, the lines are \(y=\pm z\).
- In the xz-plane, the lines are \(z=\pm2x\).

Therefore, the surface is not circularly symmetric around the z-axis.

### Step 6. Identify and Describe the Surface

The equation is:

\[
4x^2+y^2=z^2
\]

The horizontal cross-sections are ellipses, and the vertical cross-sections are pairs of intersecting straight lines.

The surface has a single vertex at the origin and expands in both positive and negative z-directions.

Therefore, it represents an elliptic double cone.

### Step 7. Sketch the Elliptic Double Cone

The cone has its vertex at the origin.

Its horizontal cross-sections are ellipses with semiaxis lengths:

\[
a_x=\frac{|c|}{2},\qquad a_y=|c|
\]

The y-semiaxis is twice the x-semiaxis. Therefore, the cone is wider along the y-direction.

The following sketch shows the two connected parts of the cone:

```text
                         z
                         ↑
                        /|\
                       / | \
                      /  |  \
                     /   |   \
                    /    |    \
                   /     |     \
                  /      |      \
                 /       |       \
                /        |        \
               /         |         \
              /          O          \
             /         / | \          \
            /        /   |   \         \
           /       /     |     \        \
          /      /       |       \       \
         /_____/_________|________\______\
                    y ↔
                      \
                       \
                        x

```

The cone consists of two connected halves meeting at the origin. Its elliptical horizontal sections are wider along the y-axis than along the x-axis.

---

# Final Answer

## First Equation

The canonical form is:

\[
\boxed{
\frac{(x-1)^2}{9}+
\frac{(y+2)^2}{4}=1
}
\]

The curve is an ellipse.

Its center is:

\[
\boxed{C=(1,-2)}
\]

Its semiaxis lengths are:

\[
\boxed{a=3,\qquad b=2}
\]

Its four vertices are:

\[
\boxed{
(4,-2),\quad(-2,-2),\quad(1,0),\quad(1,-4)
}
\]

The ellipse is stretched along the x-axis.

## Second Equation

The original equation is:

\[
\boxed{4x^2+y^2=z^2}
\]

The horizontal cross-sections are:

\[
\boxed{z=c\Rightarrow4x^2+y^2=c^2}
\]

Their semiaxis lengths are:

\[
\boxed{a_x=\frac{|c|}{2},\qquad a_y=|c|}
\]

The vertical cross-sections are:

\[
\boxed{x=0\Rightarrow y=\pm z}
\]

\[
\boxed{y=0\Rightarrow z=\pm2x}
\]

At \(z=0\), the cross-section is a single point at the origin.

The surface is an elliptic double cone. Its cross-sections are wider along the y-direction than along the x-direction.
