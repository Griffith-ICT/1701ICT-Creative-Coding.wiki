Drawing images is similar to drawing shapes. However there are a few extra steps. To draw an image we need to do three things:

1. Load the image
2. Store the image
3. Draw the image

# 1. Load the image

Images consist of data containing the colour information of every pixel. We need to load the pixel data first before we can display it. 

## Where is the image located?

p5.js allows the image to be located in two locations:

* absolute path
* relative path

An image with an absolute path is generally not stored on your server or inside your project, instead it is available on another server. The advantage with using an image hosted elsewhere is that you don't need to worry about storing it in your project. However, there are risks in that the image may not be available in the future.

An image with a relative path is assumed to be in the same directory structure as your project. 

