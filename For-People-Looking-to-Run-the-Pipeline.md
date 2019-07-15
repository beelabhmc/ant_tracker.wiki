## Executing on Purves
Currently, the code is setup on purves, and people in the bee lab should be able to just execute the code directly on purves by logging in via ssh.

The pipeline code, and some input and output videos, is currently stored in `/data/donaldson/ants/ant_tracker`. To execute the code, navigate to that directory and run `python3.7 -m snakemake -pk --cores=<num-cores> <output-files>`, where `<num-cores>` are the number of cores on purves which you are willing to use (there are 64, I usually go use 24 if there aren't a lot of other people using it, use the `w` command to check that), and `<output-files>` is a list of the files which you wish to output.

For the output files, provide the following files:
 * `output/<video-name>/labels.png` to produce an image which labels the input video with the regions of interest.
 * `output/<video-name>/edges.csv` to produce a CSV file that contains the edge crossings and timestamps for each detected track.

[Shell Brace Expansion](https://www.gnu.org/software/bash/manual/html_node/Brace-Expansion.html) may be useful for listing the output files.

You should run the code in a [screen](https://www.gnu.org/software/screen/) session to enable it to continue running in case your session ends, and you should give it a positive nice value to allow other users of the computer to work with the system. To handle both of those, run `nice -n 4 screen`, then execute the snakemake commands in the screen session. You can then press Ctrl+a, then d to detach the session from your terminal to do other things on purves, run screen -r from within your terminal to 

To upload videos to purves, and to download the results from the pipeline, I recommend using [scp](https://en.wikipedia.org/wiki/Secure_copy#Secure_Copy_(remote_file_copy_program)).

If some error occurs in the execution of the pipeline, then you need to delete all of the files which it writes into the `intermediate` directory for the video (the files should be the `intermediate/split/<video-name>`, `intermediate/crop/<video-name>`, `intermediate/track/<video-name>`, and `intermediate/aggregate/<video-name>` directories, and the `intermediate/rois/<video-name>.txt` file.

For downloading the videos onto purves, I recommend using the [gddown.py](https://github.com/JarredAllen/gddown.py) script which I wrote to easily specify mass downloads.

## Executing on Another Machine
If you want to execute this code on another machine, then you'll need to clone this repository onto the computer you want to run it on. Once you've done that, install all the required dependencies (the check-dependencies.py script will be very helpful here), and then make a folder named `input/` in the root of this repository.

After those two steps, you should be able to execute the pipeline using the same commands as you would on purves.

## Executing on a Cluster
Most of the workflow will be the same, but you can tell Snakemake to execute on a cluster. The instructions are [here](https://snakemake.readthedocs.io/en/stable/executable.html#cluster-execution), and you can figure that out if you want.