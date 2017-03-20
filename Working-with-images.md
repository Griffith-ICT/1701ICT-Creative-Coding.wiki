Drawing images is similar to drawing shapes. However there are a few extra steps. To draw an image we need to do three things:

1. Upload/store the image
2. Load the image
3. Draw the image

# 1. Upload/store the image

Before we can load the image we need to make sure the image is in our project, similar to how we would place an image in our `images` directory in a HTML web page project.

In the [p5.js web editor](https://alpha.editor.p5js.org) we can see the files in our project by clicking on the `>` in the top left of the project. You should see the following files:

![](https://github.com/Griffith-ICT/1701ICT-Creative-Coding/blob/master/Screenshots/Project%20listing.png)

We can upload our image file directly into the project folder however it is best to keep images together, so create a new folder called `images`, by selecting the arrow to the right of the `project-folder` and selecting `Add folder`.

![](https://github.com/Griffith-ICT/1701ICT-Creative-Coding/blob/master/Screenshots/Add%20folder.png)

![](https://github.com/Griffith-ICT/1701ICT-Creative-Coding/blob/master/Screenshots/Add%20folder%20images.png)

Now click on the arrow next to the newly created `images` directory and select `Add file`:

![](https://github.com/Griffith-ICT/1701ICT-Creative-Coding/blob/master/Screenshots/Add%20file.png)

We will use the option to add files using drag and drop:

![](https://github.com/Griffith-ICT/1701ICT-Creative-Coding/blob/master/Screenshots/Add%20file%20drop.png)

Your uploaded file should now appear in the project (in this case `robot.jpg`):

![](https://github.com/Griffith-ICT/1701ICT-Creative-Coding/blob/master/Screenshots/Image%20file%20uploaded.png)

# 2. Load the image

Loading the image is simple just call the `loadImage()` function with the path to the image file. It will return an image object containing the image data which will need to be stored in a variable that we can access later, e.g.:

    var img;
  
    void setup() {
      img = loadImage("images/robot.jpg");
    }

We should load our images in setup because we only want to do it once (unless the image is dynamically loaded). We then assign it to the image variable.

## A note on variable scope





