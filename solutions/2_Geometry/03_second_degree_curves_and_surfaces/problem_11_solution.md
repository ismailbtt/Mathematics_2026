# Exercise 11. Two Similar Surfaces

## Question

Compare

\[
x^2+y^2-z^2=1
\]

and

\[
x^2+y^2-z^2=-1
\]

For several values \(z=c\), check whether the cross-section exists and what its radius is. Based on this, describe qualitatively the difference between the surfaces and make sketches.

## Solution

### Part A. First Surface

Given:

\[
x^2+y^2-z^2=1
\]

### Step 1. Find the Cross-Section at \(z=c\)

Substitute:

\[
z=c
\]

Into the equation:

\[
x^2+y^2-c^2=1
\]

Move the constant term to the right-hand side:

\[
\boxed{x^2+y^2=1+c^2}
\]

This is the equation of a circle centered at the origin in the \(xy\)-plane.

The radius of the circle is:

\[
\boxed{r=\sqrt{1+c^2}}
\]

Since \(1+c^2\) is always positive, a circular cross-section exists for every real value of \(c\).

### Step 2. Check Several Values of \(c\)

**Case 1: \(c=0\)**

\[
x^2+y^2=1+0^2
\]

\[
x^2+y^2=1
\]

The radius is:

\[
\boxed{r=1}
\]

**Case 2: \(c=1\)**

\[
x^2+y^2=1+1^2
\]

\[
x^2+y^2=2
\]

The radius is:

\[
\boxed{r=\sqrt{2}}
\]

**Case 3: \(c=2\)**

\[
x^2+y^2=1+2^2
\]

\[
x^2+y^2=5
\]

The radius is:

\[
\boxed{r=\sqrt{5}}
\]

**Case 4: \(c=-2\)**

\[
x^2+y^2=1+(-2)^2
\]

\[
x^2+y^2=5
\]

The radius is:

\[
\boxed{r=\sqrt{5}}
\]

### Step 3. Describe the First Surface

The first surface has the following properties:

- A circular cross-section exists for every real value of \(c\).
- Every horizontal cross-section is a circle centered at the origin.
- The radius is \(r=\sqrt{1+c^2}\).
- The smallest radius is \(1\), occurring at \(c=0\).
- The radius increases as \(|c|\) increases.
- The surface is connected and consists of one continuous piece.

Therefore, the first surface is a **one-sheet hyperboloid**.

### Part B. Second Surface

Given:

\[
x^2+y^2-z^2=-1
\]

### Step 1. Find the Cross-Section at \(z=c\)

Substitute:

\[
z=c
\]

Into the equation:

\[
x^2+y^2-c^2=-1
\]

Move the constant term to the right-hand side:

\[
\boxed{x^2+y^2=c^2-1}
\]

This equation determines whether a circular cross-section exists.

When the right-hand side is positive, the radius is:

\[
\boxed{r=\sqrt{c^2-1}}
\]

### Step 2. Check Several Values of \(c\)

**Case 1: \(c=0\)**

\[
x^2+y^2=0^2-1
\]

\[
x^2+y^2=-1
\]

Since the sum of two squares cannot be negative, there are no real points.

**Case 2: \(c=1\)**

\[
x^2+y^2=1^2-1
\]

\[
x^2+y^2=0
\]

Therefore:

\[
x=0,\qquad y=0
\]

The cross-section is a single point:

\[
\boxed{(0,0,1)}
\]

**Case 3: \(c=-1\)**

\[
x^2+y^2=(-1)^2-1
\]

\[
x^2+y^2=0
\]

Therefore:

\[
x=0,\qquad y=0
\]

The cross-section is a single point:

\[
\boxed{(0,0,-1)}
\]

**Case 4: \(c=2\)**

\[
x^2+y^2=2^2-1
\]

\[
x^2+y^2=3
\]

The radius is:

\[
\boxed{r=\sqrt{3}}
\]

**Case 5: \(c=-2\)**

\[
x^2+y^2=(-2)^2-1
\]

\[
x^2+y^2=3
\]

The radius is:

\[
\boxed{r=\sqrt{3}}
\]

### Step 3. Analyze All Possible Values of \(c\)

There are three possible cases.

**Case 1: \(|c|>1\)**

\[
c^2-1>0
\]

The cross-section is a circle centered at the origin with radius:

\[
\boxed{r=\sqrt{c^2-1}}
\]

**Case 2: \(|c|=1\)**

\[
c^2-1=0
\]

The cross-section is a single point.

These points are:

\[
\boxed{(0,0,1)\text{ and }(0,0,-1)}
\]

**Case 3: \(|c|<1\)**

\[
c^2-1<0
\]

There are no real points because the sum of two squares cannot be negative.

Therefore, the second surface has circular cross-sections only when:

\[
\boxed{|c|>1}
\]

### Step 4. Describe the Second Surface

The second surface has the following properties:

- Circular cross-sections exist only for \(|c|>1\).
- The radius is \(r=\sqrt{c^2-1}\).
- At \(c=1\) and \(c=-1\), the cross-sections reduce to single points.
- There are no real points between \(z=-1\) and \(z=1\).
- The surface consists of two disconnected parts.
- One sheet lies above \(z=1\), and the other lies below \(z=-1\).

Therefore, the second surface is a **two-sheet hyperboloid**.

### Part C. Comparison of the Two Surfaces

| Feature | First Surface | Second Surface |
|---|---|---|
| Equation | \(x^2+y^2-z^2=1\) | \(x^2+y^2-z^2=-1\) |
| Surface type | One-sheet hyperboloid | Two-sheet hyperboloid |
| Circular sections | For every real \(c\) | Only when \(|c|>1\) |
| Radius | \(\sqrt{1+c^2}\) | \(\sqrt{c^2-1}\) |
| At \(c=0\) | Circle, radius 1 | No real points |
| At \(c=\pm1\) | Circle, radius \(\sqrt{2}\) | Single points |
| At \(c=\pm2\) | Circle, radius \(\sqrt{5}\) | Circle, radius \(\sqrt{3}\) |
| Connectivity | One connected surface | Two disconnected sheets |

The first surface is connected because it has circular cross-sections at every height. Its narrowest cross-section occurs at \(z=0\).

The second surface consists of two disconnected sheets because there are no points for \(-1<z<1\). The upper sheet starts at \(z=1\), and the lower sheet ends at \(z=-1\).

### Part D. Qualitative Sketches

**1. One-Sheet Hyperboloid**

\[
x^2+y^2-z^2=1
\]

The surface is connected and has its narrowest circular cross-section at \(z=0\). It expands continuously in both vertical directions.

```text
                    z
                    ^
                    |
             \             /
              \           /
               \         /
                \       /
                 \     /
                  \   /
                   \ /
                   / \
                  /   \
                 /     \
                /       \
               /         \
              /           \
             /             \
            /               \
           /                 \
          /                   \
         /                     \
        /                       \
       /                         \
      /                           \
      \                           /
       \                         /
        \                       /
         \                     /
          \                   /
           \                 /
            \               /
             \             /
              \           /
               \         /
                \       /
                 \     /
                  \   /
                   \ /
                    O
```

**2. Two-Sheet Hyperboloid**

\[
x^2+y^2-z^2=-1
\]

The surface consists of two separate sheets. The upper sheet begins at \(z=1\), and the lower sheet ends at \(z=-1\).

```text
                    z
                    ^
                    |
                 _____
              .-'     '-.
            .'           '.
           /               \
          /                 \
         /                   \
        /                     \
       /                       \
      /                         \
     /                           \
    /                             \
                  |
                  |
                  |
                  |
                  |
                  |
                  |
                  |
    \                             /
     \                           /
      \                         /
       \                       /
        \                     /
         \                   /
          \                 /
           \               /
            '.           .'
              '-._____.-'
```

### Final Answer

The first surface,

\[
\boxed{x^2+y^2-z^2=1}
\]

is a **one-sheet hyperboloid**. Its horizontal cross-sections are circles for every real value of \(c\), with radius:

\[
\boxed{r=\sqrt{1+c^2}}
\]

For example, when \(c=-2\):

\[
\boxed{r=\sqrt{5}}
\]

The second surface,

\[
\boxed{x^2+y^2-z^2=-1}
\]

is a **two-sheet hyperboloid**. Its horizontal cross-sections are circles only when \(|c|>1\), with radius:

\[
\boxed{r=\sqrt{c^2-1}}
\]

At \(c=\pm1\), the cross-sections are single points, and for \(|c|<1\), there are no real points.

The main difference is that the first surface is one connected piece, whereas the second surface consists of two disconnected sheets separated by the region \(-1<z<1\).
