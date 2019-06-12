antTracker.py is no longer the preferred method of running this code. You should use the [snakemake](https://snakemake.readthedocs.io/en/stable/) pipeline instead. Instructions on how to do that can be found [here](https://github.com/beelabhmc/ant_tracker/wiki/Snakemake-Pipeline).

# How to call it:
`python antTracker.py --f roi/roi_labels.txt`

# How does antTracker.py work?
1. getBBox - read ROI label data into a dictionary keyed by a tuple containing the path to the frame (without its ext) and the ROI label name. The values of the dictionary are the coordinates of the ROI labels.
2. cropTimeAndSpace - 
    - first, videos are split via a [python wrapper around ffmpeg](https://github.com/c0decracker/video-splitter)
    - then, the coordinates of each box in `roi_labels.txt` is used to crop each of the split videos. again, ffmpeg is called from python to achieve this
3. trackOneClip - uses [Matlab's motion based multiple object tracking](https://www.mathworks.com/help/vision/examples/motion-based-multiple-object-tracking.html) to generate a dataframe containing our results