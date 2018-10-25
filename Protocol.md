1. Split videos into directories by colony and experiment
2. Make directories for `split`, `crop`, and `result` steps. Create constants.py with variable constants set equal to the names of the directories. Optionally create a `frame` directory for storing first frames and a `roi` directory for storing ROI labels and sessions.
3. Rename video files so they might be stored in the same directory. The script rename.py will use the following format: `C<exp_num><colony_name>-seg<seg_num>.mp4`
4. Get a representative frame of each video using getFirstFrame.py.
5. Select ROI labels in each image using the MATLAB command `ROI_selector` in ROI_selector.m. When exporting, name the object ROI, then run the MATLAB command `trainingImageLabeler` to save the ROI labels in a txt file. 
6. Run [antTracker.py](https://github.com/beelabhmc/ant_tracker/wiki/antTracker.py) to save resulting files in results dir and as tracking_results.csv.