This example demonstrates step-by-step how the [animation of a human cornea](https://www.youtube.com/watch?v=BBkxofiVFxk) is composed.

## Step 1: Find a nice starting transformation
The first step is to interactively rotate, translate and zoom to get a nice starting position. For the animation here, I chose a 10-degree rotation around both the x- and the y-axis, and zoomed out by a factor of 0.6 so that the entire object fits into the 3D panel.

One could now type in the corresponding lines into the Animation Editor:
```
At frame 0:
- rotate by 10 degrees vertically
- rotate by 10 degrees horizontally
- zoom by a factor of 0.6
```

Clicking on the “Run” button renders a single image:

![](images/3Dscript-wiki-cornea1.png)

Instead of typing the lines above manually, we can also select _>Record>Record transformation_ from the Animation Editor’s menu bar, which will insert these lines automatically.


## Step 2: Adding a full rotation
Next, we add a 360-degree rotation around the x-axis:
```
At frame 0:
- rotate by 10 degrees vertically
- rotate by 10 degrees horizontally
- zoom by a factor of 0.6

From frame 0 to frame 90 rotate by 180 degrees vertically
```

Clicking the “Run” button again now renders a movie with 90 frames. Starting from the initial orientation which we adjusted in the last paragraph, the cornea is now rotated around (the view’s) x-axis. Note that transformations (here rotations) are applied in the order they appear in the text. First, the 10-degree rotations are applied, and then the cornea is rotated around the (already rotated) x-axis. If we wanted the cornea to rotate around the original x-axis, we needed to reverse the order of the transformations:

```
From frame 0 to frame 90 rotate by 180 degrees vertically

At frame 0:
- rotate by 10 degrees vertically
- rotate by 10 degrees horizontally
- zoom by a factor of 0.6
```

