1. Define the ROIs, either automatically or manually
2. Split the videos into 10 minute segments to paralellize processing and allow the code to lose less on an unexpected shutdown.
3. Crop the video to just the ROIs defined in step #1
4. Track ants moving across each ROI and export to a file.
5. Recombine the different tracks into one file