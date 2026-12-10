# Exercise 10. Paraboloids

## Question

Compare

\[
z=x^2+y^2
\]

and

\[
z=x^2-y^2
\]

For each surface, describe the cross-sections \(x=0\), \(y=0\), and \(z=c\), then make a qualitative sketch.

## Solution

### Part A. First Surface: \(z=x^2+y^2\)

Given:

\[
z=x^2+y^2
\]

This equation describes an upward-opening circular paraboloid.

### Step 1. Cross-Section at \(x=0\)

Substitute \(x=0\) into the equation:

\[
z=0^2+y^2
\]

Therefore:

\[
\boxed{z=y^2}
\]

This is an upward-opening parabola in the \(yz\)-plane.

### Step 2. Cross-Section at \(y=0\)

Substitute \(y=0\):

\[
z=x^2-0^2
\]

Therefore:

\[
\boxed{z=x^2}
\]

This is an upward-opening parabola in the \(xz\)-plane.

### Step 3. Cross-Section at \(z=c\)

Substitute \(z=c\):

\[
c=x^2+y^2
\]

Therefore:

\[
\boxed{x^2+y^2=c}
\]

Consider three cases.

**Case 1: \(c>0\)**

The equation represents a circle centered at the origin with radius:

\[
\boxed{r=\sqrt{c}}
\]

**Case 2: \(c=0\)**

\[
x^2+y^2=0
\]

Since both squares must be zero:

\[
x=0,\qquad y=0
\]

The cross-section is a single point at the origin.

**Case 3: \(c<0\)**

The sum of two squares cannot be negative. Therefore, there are no real points in this cross-section.

### Step 4. Describe the First Surface

- Both vertical cross-sections are upward-opening parabolas.
- Horizontal cross-sections are circles.
- The radius of the circles increases as \(c\) increases.
- The surface has its minimum point at \((0,0,0)\).
- The surface opens upward in every horizontal direction.

Therefore, the first surface is an **elliptic paraboloid**, specifically a circular paraboloid.

### Part B. Second Surface: \(z=x^2-y^2\)

Given:

\[
z=x^2-y^2
\]

This equation describes a hyperbolic paraboloid, commonly called a saddle surface.

### Step 1. Cross-Section at \(x=0\)

Substitute \(x=0\):

\[
z=0^2-y^2
\]

Therefore:

\[
\boxed{z=-y^2}
\]

This is a downward-opening parabola in the \(yz\)-plane.

The negative sign indicates that the parabola opens downward.

### Step 2. Cross-Section at \(y=0\)

Substitute \(y=0\):

\[
z=x^2-0^2
\]

Therefore:

\[
\boxed{z=x^2}
\]

This is an upward-opening parabola in the \(xz\)-plane.

### Step 3. Cross-Section at \(z=c\)

Substitute \(z=c\):

\[
c=x^2-y^2
\]

Therefore:

\[
\boxed{x^2-y^2=c}
\]

Consider three cases.

**Case 1: \(c>0\)**

The equation represents a hyperbola opening along the positive and negative \(x\)-directions.

Its standard form is:

\[
\frac{x^2}{c}-\frac{y^2}{c}=1
\]

**Case 2: \(c<0\)**

Rearrange the equation:

\[
y^2-x^2=-c
\]

Since \(-c>0\), the equation represents a hyperbola opening along the positive and negative \(y\)-directions.

Its standard form is:

\[
\frac{y^2}{-c}-\frac{x^2}{-c}=1
\]

**Case 3: \(c=0\)**

The equation becomes:

\[
x^2-y^2=0
\]

Factor:

\[
(x-y)(x+y)=0
\]

Therefore:

\[
\boxed{y=x}
\]

or

\[
\boxed{y=-x}
\]

The cross-section consists of two intersecting straight lines.

### Step 4. Describe the Second Surface

- The cross-section at \(x=0\) is a downward-opening parabola.
- The cross-section at \(y=0\) is an upward-opening parabola.
- Horizontal cross-sections are hyperbolas when \(c\neq0\).
- At \(c=0\), the cross-section consists of two intersecting lines.
- The surface curves upward along the \(x\)-direction and downward along the \(y\)-direction.

Therefore, the second surface is a **hyperbolic paraboloid**, also known as a saddle surface.

### Step 5. Compare the Two Surfaces

| Feature | First Surface | Second Surface |
|---|---|---|
| Equation | \(z=x^2+y^2\) | \(z=x^2-y^2\) |
| Cross-section \(x=0\) | \(z=y^2\), upward parabola | \(z=-y^2\), downward parabola |
| Cross-section \(y=0\) | \(z=x^2\), upward parabola | \(z=x^2\), upward parabola |
| Cross-section \(z=c>0\) | Circle | Hyperbola opening along \(x\) |
| Cross-section \(z=c<0\) | No real points | Hyperbola opening along \(y\) |
| Cross-section \(z=0\) | Single point | Two intersecting lines |
| Surface type | Circular paraboloid | Hyperbolic paraboloid |

### Step 6. Qualitative Sketches

**A. First Surface: Upward-Opening Bowl**

Equation:

\[
z=x^2+y^2
\]

The surface has its lowest point at the origin and rises in every horizontal direction.

```text
                    z
                    ^
                    |
               .---------.
            .-'           '-.
          .'                 '.
         /                     \
        /                       \
       /                         \
      /                           \
     /                             \
    /                               \
   /                                 \
  /                                   \
  \                                   /
   \                                 /
    \                               /
     '----------- O --------------'
                  |
                  +------------------> x
                 /
                /
               y
```

This sketch represents a bowl-shaped surface that opens upward.

**B. Second Surface: Saddle**

Equation:

\[
z=x^2-y^2
\]

The surface curves upward along the \(x\)-direction and downward along the \(y\)-direction.

```text
                     z
                     ^
                     |
          \          |          /
           \         |         /
            \        |        /
             \       |       /
              \      |      /
               \     |     /
                \    |    /
                 \   |   /
                  \  |  /
                   \ | /
                    \|/
                     O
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
          y           |           x
```

This sketch represents a saddle-shaped surface. It rises in the \(x\)-direction and falls in the \(y\)-direction.

### Final Answer

The first surface,

\[
\boxed{z=x^2+y^2}
\]

is an upward-opening circular paraboloid. Its vertical cross-sections are upward-opening parabolas, and its horizontal cross-sections are circles for \(c>0\).

The second surface,

\[
\boxed{z=x^2-y^2}
\]

is a hyperbolic paraboloid. Its vertical cross-sections are parabolas opening in opposite directions, while its horizontal cross-sections are hyperbolas for \(c\neq0\) and two intersecting lines for \(c=0\).

The main difference is that the first surface curves upward in every horizontal direction, whereas the second surface curves upward along the \(x\)-direction and downward along the \(y\)-direction.
