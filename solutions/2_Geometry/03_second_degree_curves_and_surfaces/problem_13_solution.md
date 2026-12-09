# Exercise 13. Intersection of a Sphere and a Plane

## Question

Given the sphere

$$
x^2+y^2+z^2=25
$$

and the plane \(z=3\), find the equation of the intersection curve and its radius. Then describe what happens for \(z=c\) depending on \(c\).

## Solution

### Step 1. Identify the Sphere

The given equation is:

$$
x^2+y^2+z^2=25
$$

The standard equation of a sphere centered at the origin is:

$$
x^2+y^2+z^2=r^2
$$

Comparing the equations:

$$
r^2=25
$$

Therefore:

$$
\boxed{r=5}
$$

The sphere has its center at:

$$
C=(0,0,0)
$$

### Step 2. Substitute the Plane Equation

The given plane is:

$$
z=3
$$

Substitute this value into the sphere equation:

$$
x^2+y^2+3^2=25
$$

Simplify:

$$
x^2+y^2+9=25
$$

Move 9 to the right-hand side:

$$
\boxed{x^2+y^2=16}
$$

This is the equation of the intersection curve.

### Step 3. Find the Radius of the Intersection

The standard equation of a circle is:

$$
x^2+y^2=r^2
$$

Comparing with:

$$
x^2+y^2=16
$$

we obtain:

$$
r^2=16
$$

Therefore:

$$
\boxed{r=4}
$$

The intersection is a circle of radius 4.

Its center is:

$$
\boxed{C=(0,0,3)}
$$

### Step 4. Find the General Cross-Section at \(z=c\)

Now consider a general horizontal plane:

$$
z=c
$$

Substitute into the sphere equation:

$$
x^2+y^2+c^2=25
$$

Move the constant term:

$$
\boxed{x^2+y^2=25-c^2}
$$

This equation describes the intersection for different values of \(c\).

The radius is:

$$
\boxed{r=\sqrt{25-c^2}}
$$

### Step 5. Analyze Different Values of \(c\)

**Case 1: \(|c|<5\)**

In this case:

$$
25-c^2>0
$$

The intersection is a circle with radius:

$$
r=\sqrt{25-c^2}
$$

**Case 2: \(c=5\)**

Substitute:

$$
x^2+y^2=25-25
$$

$$
x^2+y^2=0
$$

The intersection is a single point:

$$
(0,0,5)
$$

**Case 3: \(c=-5\)**

Similarly:

$$
x^2+y^2=25-(-5)^2
$$

$$
x^2+y^2=0
$$

The intersection is a single point:

$$
(0,0,-5)
$$

**Case 4: \(|c|>5\)**

In this case:

$$
25-c^2<0
$$

There are no real solutions because the sum of two squares cannot be negative.

Therefore, the plane does not intersect the sphere.

### Step 6. Describe the Sketch

The sphere has radius 5 and is centered at the origin.

The plane \(z=3\) cuts through the upper part of the sphere.

The resulting intersection is a circle with radius 4.

As the plane moves toward the top or bottom of the sphere, the intersection circle becomes smaller.

At \(z=5\) and \(z=-5\), the circle becomes a single point.

## Final Answer

The intersection of the sphere and the plane \(z=3\) is:

$$
\boxed{x^2+y^2=16}
$$

The radius of the intersection circle is:

$$
\boxed{r=4}
$$

The center of the circle is:

$$
\boxed{C=(0,0,3)}
$$

For a general plane \(z=c\), the intersection equation is:

$$
\boxed{x^2+y^2=25-c^2}
$$

The radius is:

$$
\boxed{r=\sqrt{25-c^2}}
$$

The intersection is a circle for \(|c|<5\), a single point for \(c=\pm5\), and empty for \(|c|>5\).
