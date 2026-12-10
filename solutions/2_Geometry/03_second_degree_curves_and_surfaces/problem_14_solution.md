

# Exercise 14. Cone and Cylinder

## Question

Compare

$$
x^2+y^2=z^2
$$

and

$$
x^2+y^2=4
$$

For each surface, describe the cross-sections \(z=c\), \(x=0\), and \(y=0\), make a sketch, and explain why the radius of the cross-section depends on \(z\) in the first case but is constant in the second.

## Solution

### Part A. First Surface: Double Cone

Given:

$$
x^2+y^2=z^2
$$

### Step 1. Cross-Section at \(z=c\)

Substitute \(z=c\) into the equation:

$$
x^2+y^2=c^2
$$

This is the equation of a circle in the horizontal plane \(z=c\).

Its radius is:

$$
\boxed{r=|c|}
$$

The absolute value is necessary because a radius cannot be negative.

Consider some examples.

**When \(c=0\):**

$$
x^2+y^2=0
$$

The cross-section is a single point at the origin.

**When \(c=2\):**

$$
x^2+y^2=4
$$

The radius is:

$$
r=2
$$

**When \(c=-3\):**

$$
x^2+y^2=9
$$

The radius is:

$$
r=3
$$

Therefore, the radius increases as the absolute value of \(z\) increases.

### Step 2. Cross-Section at \(x=0\)

Substitute \(x=0\) into the original equation:

$$
0^2+y^2=z^2
$$

Therefore:

$$
y^2=z^2
$$

Taking the square root gives:

$$
\boxed{y=\pm z}
$$

This cross-section consists of two intersecting straight lines in the \(yz\)-plane.

### Step 3. Cross-Section at \(y=0\)

Substitute \(y=0\):

$$
x^2+0^2=z^2
$$

Therefore:

$$
x^2=z^2
$$

Taking the square root gives:

$$
\boxed{x=\pm z}
$$

This cross-section also consists of two intersecting straight lines, now in the \(xz\)-plane.

### Step 4. Describe and Sketch the First Surface

The horizontal cross-sections are circles with radius:

$$
r=|z|
$$

The vertical cross-sections are pairs of intersecting straight lines.

The surface has its vertex at the origin and expands in both the positive and negative \(z\)-directions.

Therefore, it forms a **double cone**.

**Sketch of the double cone:**

```text
                    z
                    ^
                    |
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
         /          |          \
        /___________O___________\  -> x
        \           |           /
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
```

The upper and lower parts meet at the origin. The cone becomes wider as the absolute value of \(z\) increases.

---

### Part B. Second Surface: Circular Cylinder

Given:

$$
x^2+y^2=4
$$

### Step 1. Cross-Section at \(z=c\)

The equation does not contain \(z\).

Therefore, substituting \(z=c\) does not change the equation:

$$
\boxed{x^2+y^2=4}
$$

This is a circle in the horizontal plane \(z=c\), with radius:

$$
\boxed{r=2}
$$

The radius remains constant for every value of \(c\).

### Step 2. Cross-Section at \(x=0\)

Substitute \(x=0\) into the equation:

$$
0^2+y^2=4
$$

Simplifying:

$$
y^2=4
$$

Taking the square root gives:

$$
\boxed{y=\pm2}
$$

This cross-section consists of two parallel vertical lines in the \(yz\)-plane.

### Step 3. Cross-Section at \(y=0\)

Substitute \(y=0\):

$$
x^2+0^2=4
$$

Simplifying:

$$
x^2=4
$$

Taking the square root gives:

$$
\boxed{x=\pm2}
$$

This cross-section consists of two parallel vertical lines in the \(xz\)-plane.

### Step 4. Describe and Sketch the Second Surface

The horizontal cross-sections are circles with constant radius:

$$
r=2
$$

The vertical cross-sections consist of pairs of parallel straight lines.

The surface extends infinitely in both directions along the \(z\)-axis without changing its radius.

Therefore, it forms a **circular cylinder**.

**Sketch of the circular cylinder:**

```text
                  z
                  ^
                  |
             .---------.
           .'           '.
          /               \
         |                 |
         |                 |
         |                 |
         |                 |
         |                 |
         |                 |
          \               /
           '.           .'
             '---------'
                  |
                  O--------------> x
```

The cylinder has the same circular cross-section at every height. Its radius is always 2.

---

### Step 5. Compare the Two Surfaces

| Feature | First Surface | Second Surface |
|---|---|---|
| Equation | \(x^2+y^2=z^2\) | \(x^2+y^2=4\) |
| Cross-section \(z=c\) | Circle | Circle |
| Radius | \(|c|\) | \(2\) |
| Cross-section \(x=0\) | \(y=\pm z\) | \(y=\pm2\) |
| Cross-section \(y=0\) | \(x=\pm z\) | \(x=\pm2\) |
| Shape | Double cone | Circular cylinder |

### Step 6. Explain the Difference in Radius

For the first surface:

$$
x^2+y^2=z^2
$$

The value of \(z\) directly determines the radius:

$$
\boxed{r=|z|}
$$

Therefore, the radius changes with height. At \(z=0\), the radius is zero, and it increases as the surface moves away from the origin.

For the second surface:

$$
x^2+y^2=4
$$

The equation does not contain \(z\). Therefore, the radius is always:

$$
\boxed{r=2}
$$

This is why the first surface expands as it moves away from the origin, while the second surface maintains a constant width.

## Final Answer

The first surface is a **double cone**:

$$
\boxed{x^2+y^2=z^2}
$$

Its cross-sections are:

$$
z=c\Rightarrow x^2+y^2=c^2
$$

$$
x=0\Rightarrow y=\pm z
$$

$$
y=0\Rightarrow x=\pm z
$$

Its horizontal cross-sections have radius:

$$
\boxed{r=|z|}
$$

The second surface is a **circular cylinder**:

$$
\boxed{x^2+y^2=4}
$$

Its cross-sections are:

$$
z=c\Rightarrow x^2+y^2=4
$$

$$
x=0\Rightarrow y=\pm2
$$

$$
y=0\Rightarrow x=\pm2
$$

Its horizontal cross-sections always have radius:

$$
\boxed{r=2}
$$

The main difference is that the radius of the double cone depends on the height \(z\), whereas the radius of the cylinder remains constant at every height.


