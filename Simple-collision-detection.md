A common technique in game programming is collision detection, i.e. detecting if two objects have collided. Collision detection could be used to collect objects, prevent a car from driving off a road or through houses, or to cause an explosion.

Collision detection can be tricky when done well. We are going to use a simple technique based on the distance from the object.

We are going to presume that if two objects are within 20 pixels of each other then there is a collision.

We need to check each axis:

    if (dx < 20 && dy < 20) {
      // Collision
    }

# && - AND

In the above if statement we combined two conditions using the `&&` operator. `&&` simply means _and_. It means that we require both expressions to be true for the entire if statement to be true.

# dx, dy

We want the distance between the x positions and y positions to be less than a threshold. First we need to work out the distances.

Let's assume we are comparing the robot position with a target position. The difference in positions is simply the subtraction:

    var dx = robotX - targetX;
    var dy = robotY - targetY;

Can you see a problem here?

The problem is we may end up with a negative dx and/or dy which would always be less then 20.

We need to ensure that any negative values are always positive. In maths we call it the absolute value, and JavaScript provides a function for us to make the conversion: Math.abs().

We can rewrite our calculations as:

    var dx = Math.abs(robotX - targetX);
    var dy = Math.abs(robotY - targetY);

Note that it is also possible to perform an absolute calculation manually using the logic that if a negative value is encountered then make it positive, e.g.:

    if (dx < 0) {
      dx = -dx;
    }

But generally `Math.abs()` is used because it is shorter.

