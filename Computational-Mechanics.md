

### Paraview

To document the things I keep googling.

#### Videos

To convert videos nicely, just export the time series as `.png` with a nice resolution. Then convert to video using `ffmpeg` using the following command:

```
ffmpeg -r 4 -f image2 -s 1920x1080 -i output.%04d.png -vcodec libx264 -crf 25  -pix_fmt yuv420p test.mp4
```

`-r` is the frame rate. Look at the manpages for the other options.