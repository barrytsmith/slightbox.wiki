# How To Use Slightbox

## Step 1: Build your HTML

All you need to do is create a container element with `class="slightbox-container"`, then place all your images inside of that container. 

- Each image should be wrapped in a link that points to the image inside of it. 
- The title element of the image will become the caption in the lightbox. It is optional.
- Of course, every image should have alt text for accessibility.

A working slightbox implementation would look something like this:

     <div class="slightbox-container">
          <a href="image-1.jpg"><img src="image-1.jpg" alt="Picture of cats" title="This is the caption of this image."></a>
          <a href="image-2.jpg"><img src="image-2.jpg" alt="Picture of dogs" title="This is the caption of the next image."></a>
     </div>

All the styling for this gallery display is up to you ... slightbox only handles the lightbox portion. You can choose to display the images in any size or arrangement. See the "Why do it this way" section below for more.

## Step 2: Include the code

Slightbox requires both CSS and JavaScript to work. Because slightbox is so small, I recommend simply copying the CSS and JavaScript and pasting the code into your own CSS and JavaScript files. Otherwise, you'll need to put link the CSS file in the `<head>` of your HTML file like this:

    <link src="slightbox.css" rel="stylesheet" type="text/css">

Then you should include the Javascript in a `<script>` tag right before the closing `</body>` tag of your site like this:

    <script src="slightbox.js"></script>

## Step 3: Make a slightbox!

Somewhere after you include the script tag above, we need to initiate the slightbox function. You could either include this in your own JavaScript file, or you can add another `<script>` tag after the first that says this:

     <script>slightbox.make();</script>

And that's it! You should have a small and simple lightbox running.

### Why do it this way? It is loading all the images at full resolution on the page! 

Well, first of all, feel free to fork it and make it better! But I do plan to make it support some other implementations. But my recommendation from a performance perspective is to create a separate HTML page containing only the above gallery code, then load all those images into the main page on the user's request (via XMLHttpRequest ... actually surprisingly simple to do without jQuery). See my implementation near the bottom of my personal site at [barrytsmith.com](http://barrytsmith.com).

This does a few things:
- Your initial page stays small.
- Users load images if they choose, so the load is expected.
- If javascript is disabled, you can direct the user to the page of images to view in standard HTML. Each image is wrapped in a link to the full version that works without JavaScript in case your CSS is displaying it small.
- Images are focus-able when wrapped in a link
- All images are preloaded for when the user views the lightbox.



