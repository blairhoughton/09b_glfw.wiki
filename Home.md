09b_glfw is a demonstration app for GLFW and OpenGL. It opens a window containing a large number of rotating pyramids and animates them. The psychedelic effect is purely serendipitous but makes it one of my favorite pieces of code.

I wrote it as part of a sequence of self-defined exercises while noodling around with OpenGL (hence the weird name), and it is by far the prettiest result, both internally and on the screen.

I had started by trying to make SFML work, but it was a non-starter. SDL went a little farther, but soon showed its limitations. GLFW worked out nicely as a framework. I was able to arrange the code to be object-oriented, something few online examples of OpenGL coding had tried to do. This should allow modification of the program to do other things fairly simply.

The underlying OpenGL version is 2.x, which is old-school procedural and treats the graphics engine as a black box. That made it fairly simple to use, but of course means it has no future in this form, since OpenGL2 has been thoroughly replaced by later versions that are more intimate with the graphics hardware and therefore perform much better. I've been intending to convert it to WebGL so that it can be demonstrated in a browser.

The code tree includes a [5-second video](https://github.com/blairhoughton/09b_glfw/blob/master/video/09b_glfw_video.mp4) showing what the result looks like. Unfortunately the tool used to record the video makes it look a bit dull and washed out; and also it's not a perfect loop; and also github doesn't just serve the video and requires you to download it to run it...