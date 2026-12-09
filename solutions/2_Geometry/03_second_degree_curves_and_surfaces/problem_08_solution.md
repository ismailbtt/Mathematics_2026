# Exercise 8. Sphere

## Question

Reduce

$$
x^2+y^2+z^2-4x+2y-6z-2=0
$$

to canonical form. Find the center and radius. Give two points on the sphere and check them in the equation.

## Solution

### Step 1. Group the Variables

Move the constant term to the right-hand side:

$$
x^2+y^2+z^2-4x+2y-6z=2
$$

Group the terms containing the same variables:

$$
(x^2-4x)+(y^2+2y)+(z^2-6z)=2
$$

### Step 2. Complete the Square

First, consider the x-terms:

$$
x^2-4x
$$

Take half of the coefficient of x and square it:

$$
\left(\frac{-4}{2}\right)^2=4
$$

Therefore:

$$
x^2-4x=(x-2)^2-4
$$

Now consider the y-terms:

$$
y^2+2y
$$

Take half of the coefficient of y and square it:

$$
\left(\frac{2}{2}\right)^2=1
$$

Therefore:

$$
y^2+2y=(y+1)^2-1
$$

Finally, consider the z-terms:

$$
z^2-6z
$$

Take half of the coefficient of z and square it:

$$
\left(\frac{-6}{2}\right)^2=9
$$

Therefore:

$$
z^2-6z=(z-3)^2-9
$$

### Step 3. Substitute the Completed Squares

Substitute all three expressions:

$$
(x-2)^2-4+(y+1)^2-1+(z-3)^2-9=2
$$

Move the constants to the right-hand side:

$$
(x-2)^2+(y+1)^2+(z-3)^2=2+4+1+9
$$

Simplify:

$$
\boxed{(x-2)^2+(y+1)^2+(z-3)^2=16}
$$

This is the canonical equation of a sphere.

### Step 4. Find the Center and Radius

The standard equation of a sphere is:

$$
(x-a)^2+(y-b)^2+(z-c)^2=r^2
$$

Comparing the equations:

$$
a=2,\qquad b=-1,\qquad c=3
$$

Therefore, the center is:

$$
\boxed{C=(2,-1,3)}
$$

The radius satisfies:

$$
r^2=16
$$

Taking the square root:

$$
\boxed{r=4}
$$

### Step 5. Verify the First Point

Choose the point:

$$
P_1=(6,-1,3)
$$

Substitute into the canonical equation:

$$
(6-2)^2+(-1+1)^2+(3-3)^2=16
$$

Simplify:

$$
4^2+0^2+0^2=16
$$

$$
16=16
$$

Now check the point in the original equation:

$$
6^2+(-1)^2+3^2-4(6)+2(-1)-6(3)-2=0
$$

$$
36+1+9-24-2-18-2=0
$$

$$
46-46=0
$$

Therefore:

$$
0=0
$$

The first point belongs to the sphere.

### Step 6. Verify the Second Point

Choose another point:

$$
P_2=(2,3,3)
$$

Substitute into the canonical equation:

$$
(2-2)^2+(3+1)^2+(3-3)^2=16
$$

Simplify:

$$
0^2+4^2+0^2=16
$$

$$
16=16
$$

Now check the point in the original equation:

$$
2^2+3^2+3^2-4(2)+2(3)-6(3)-2=0
$$

$$
4+9+9-8+6-18-2=0
$$

$$
22-22=0
$$

Therefore:

$$
0=0
$$

The second point also belongs to the sphere.

## Final Answer

The canonical equation is:

$$
\boxed{(x-2)^2+(y+1)^2+(z-3)^2=16}
$$

The center is:

$$
\boxed{C=(2,-1,3)}
$$

The radius is:

$$
\boxed{r=4}
$$

The two verified points are:

$$
\boxed{P_1=(6,-1,3)}
$$

$$
\boxed{P_2=(2,3,3)}
$$

Both points satisfy the original equation and the canonical equation.
