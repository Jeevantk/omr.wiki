Welcome to the **omr** wiki!

I have started by removing text in the Sheet Music with the help of tesseract.


A note on detecting bar lines
The source image
![](https://github.com/Jeevantk/omr/blob/master/stave_samples/1.jpg?raw=true)
I used vertical line detection for detecting bar-lines along with other stems of other notes

It outputted all the stems of various notes along with bar-lines .I thought of applying distance transform to get detect the heads of various notes so as to remove them from the group and to get the only the bar lines.

I had to draw filled contours for it to work on half notes and full notes.The draw contour function did not work as I expected and I got results like this
![](https://github.com/Jeevantk/omr/blob/master/show.jpg?raw=true)
This was because there were many internal connections and the program detected all of them as a big contour
So I thought on dividing the Image based on the X-coordinates obtained above into smaller images and then draw closed contours on that image.Finally we can obtain the initial image by merging all those small images together.Distance transform on this Image works and we can use that to get the bar-lines.
![](https://github.com/Jeevantk/omr/blob/master/dist.png?raw=true)
The final detected bar lines are

![](https://github.com/Jeevantk/omr/blob/master/vertical.jpg?raw=true)

I 