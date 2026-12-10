# Exercise 6. Shifted Ellipse

## Question

Reduce

$$
4x^2+9y^2-16x+18y-11=0
$$

to canonical form. Give the center and semiaxis lengths. Check that substituting the coordinates of the center into the left-hand side gives a value consistent with the form you obtained.

## Solution

### Step 1. Group the Variables

Move the constant term to the right-hand side:

$$
4x^2+9y^2-16x+18y=11
$$

Group the x-terms and y-terms:

$$
4(x^2-4x)+9(y^2+2y)=11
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

### Step 3. Substitute the Completed Squares

Substitute both expressions into the equation:

$$
4[(x-2)^2-4]+9[(y+1)^2-1]=11
$$

Expand:

$$
4(x-2)^2-16+9(y+1)^2-9=11
$$

Move the constants to the right-hand side:

$$
4(x-2)^2+9(y+1)^2=11+16+9
$$

Simplify:

$$
4(x-2)^2+9(y+1)^2=36
$$

### Step 4. Obtain the Canonical Form

Divide both sides of the equation by 36:

$$
\frac{4(x-2)^2}{36}+\frac{9(y+1)^2}{36}=1
$$

Simplify each fraction:

$$
\boxed{\frac{(x-2)^2}{9}+\frac{(y+1)^2}{4}=1}
$$

This is the canonical form of the ellipse.

### Step 5. Find the Center and Semiaxis Lengths

The standard equation of a shifted ellipse is:

$$
\frac{(x-h)^2}{a^2}+\frac{(y-k)^2}{b^2}=1
$$

Comparing with:

$$
\frac{(x-2)^2}{9}+\frac{(y+1)^2}{4}=1
$$

we obtain:

$$
h=2,\qquad k=-1
$$

Therefore, the center is:

$$
\boxed{C=(2,-1)}
$$

The squared semiaxis lengths are:

$$
a^2=9,\qquad b^2=4
$$

Taking the square roots:

$$
a=3,\qquad b=2
$$

Therefore:

- Horizontal semiaxis: 3
- Vertical semiaxis: 2

Since the horizontal semiaxis is longer, the ellipse is stretched along the x-axis.

### Step 6. Check the Center in the Original Equation

The original left-hand side is:

$$
F(x,y)=4x^2+9y^2-16x+18y-11
$$

Substitute the center coordinates:

$$
x=2,\qquad y=-1
$$

We obtain:

$$
F(2,-1)=4(2)^2+9(-1)^2-16(2)+18(-1)-11
$$

Calculate each term:

$$
=16+9-32-18-11
$$

Simplify:

$$
\boxed{F(2,-1)=-36}
$$

This result is consistent with the completed-square form:

$$
4(x-2)^2+9(y+1)^2=36
$$

At the center, both squared terms become zero:

$$
4(2-2)^2+9(-1+1)^2=0
$$

The original equation can also be written as:

$$
F(x,y)=4(x-2)^2+9(y+1)^2-36
$$

At the center:

$$
F(2,-1)=0+0-36=-36
$$

Therefore, the center substitution is correct and agrees with the canonical form.

## Final Answer

The canonical form is:

$$
\boxed{\frac{(x-2)^2}{9}+\frac{(y+1)^2}{4}=1}
$$

The center is:

$$
\boxed{C=(2,-1)}
$$

The semiaxis lengths are:

$$
\boxed{a=3,\qquad b=2}
$$

The ellipse is stretched horizontally along the x-axis.

The verification gives:

$$
\boxed{F(2,-1)=-36}
$$

This confirms the completed-square expression and the calculated center.
