- Tried out AForge blob detection. Seems significantly slower than OpenCV's.
- Seem to have sort of solved the memory issues with OpenCV blob detection, for now?? Weird...
- Performance is quite bad, because the images are picking up a huge amount of intermittent white noise.

After the room has been messed around in with an HTC Vive, blob detection picks up an extremely large number of blobs, because the screen seems to intermittently pick up a *huge* amount of white. This may have something to do with the lighting, the thresholds, or something else.

This has to be fixed before performance can be measured on blob detection & tracking again. Once tracking is performant, the next steps are as follows:

1) Write calibration app, to calibrate cameras to screen real-estate.
2) Write server-side multiplexer, to solve ambiguity that occurs when 2 or 3 cameras are picking up the same blob. See the Java multiplexer Mikkel wrote.
3) Run blobs through multiplexer before they are sent to client(s).
