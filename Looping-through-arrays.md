Arrays and loops go hand-in-hand. Arrays have multiple values at sequential indices, and loops allow us to generate sequential numbers, perfect!

The following example uses a loop to generate an array index so that we can assign random locations to all of our targets.

    var targetX = new Array(20);
    var targetY = new Array(20);

    var setup() {
      for (var i = 0; i < targetX.length; i++) {
        targetX[i] = random(width);
        targetY[i] = random(height);
      }
    }

We can also use a loop to draw all of the targets:

    var draw() {
      for (var i = 0; i < targetX.length; i++) {
        ellipse(targetX[i],targetY[i], 40, 40);
      }      
    }

We could use additional arrays to store the size and colour of the targets allowing each target to be more individual.
