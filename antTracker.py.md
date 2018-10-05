# How to call it:
`python antTracker.py roi/roi_labels.txt`

# How does antTracker.py work?
1. getBBox - read ROI label data into a dictionary keyed by a tuple containing the path to the frame (without its ext) and the ROI label name. The values of the dictionary are the coordinates of the ROI labels.
2. cropTimeAndSpace - 
    - first, videos are split via a [python wrapper around ffmpeg](https://github.com/c0decracker/video-splitter)