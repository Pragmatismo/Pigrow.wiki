# Timelapse tools

Video guide on the timelapse tools - https://www.youtube.com/watch?v=nElWSF5i3jc 

![The Timelapse Tab](https://i.imgur.com/8pE1Pnc.png)

### Image Path

Allows you to load an image set. 

'open caps folder' will open the currently connected Pigrow's local caps folder. 

'select caps set' opens all images in the selected file that start with the same name, for example selection caps_<timestamp>.jpg will open all images starting with caps_. 

select caps folder' opens all images in the same folder, this will combine sets starting the the alphabetically first set - note if image sets have different image resolutions you will not be able to render a video, though you might be able to use other tools. 

### Frame Select

Use Every - allows you to skip frames to speed up the rate the video plays, using every 3rd frame for example will skip two frames out of every three. The frame selection mode allows you how to select which frame out of the group to use, this can help remove bad or erratic frames to cut down flickering.

    strict            - uses every Nth frame 
    average           - uses the frame that's filesize is closest to the average file size.
    rolling average   - uses the frame that's filesize is most average within each set of every N frames. 

This is a modular tool, for information on writing your own script see lower on the page. 

Last - 

Min File Size -

Clip Before - 

Clip After 

### Video Settings

### Render

### Info Box

### Analyse Set 

### Create Image Set 



## Capture 

### Triggering camera using CRON 

A tool to automatically add and edit a timelapse cronjob will be added into the camera tab in a future version, hopefully at that point i'll remember to come back here and change this to explain it. 

### Quick Capture Tool

The prior quick capture tool is being upgraded with a much better one and will be documented here soon. 

## Creating Modular Tools

Several of the tools are modular and import a simple python function to perform the task, these scripts are found in the timelapse_modules folder. The GUI will automatically read the scripts in this folder using a set naming structure consisting of the type of module followed by an underscore then the module name without any space or special characters, it must saved as a .py file.

    .../timelapse_modules/analyse_time.py

for example is loaded into the 'Image Set Analyse' tool drop-down as 'time', this is handed the currently selected set of timelapse images from which it reads the timestamp stored in the file name and creates a graph of how many seconds have elapsed since the first image was taken. The graph is then saved to the output location provided. 

While primarily designed to work in the timelapse tab of the gui the tools are also designed to work in the datawall system and other display features so should output an image file rather than display using a gui tool such as matplotlib.show() - though when making a custom script for personal use doing this can work and provide useful functionality. 


### Timelapse Set Analysis Tools 

Reads the currently selected image set and performs some form of analysis then creates a single image which displays the results. 

Module naming structure; 

    .../timelapse_modules/analyse_<name>.py 


### Timelapse Stylize Set 

This takes a timelapse image set and processes each frame to create another set of images which have gone through some form of processing or stylization. 

Module naming structure; 

    .../timelapse_modules/stylize_<name>.py 


### Frame Select Mode 

The intended use for this is to remove flickering or bad frames, it can also be used for more complex or obscure frame selection requirements. 

Module naming structure; 

    .../timelapse_modules/selmode_<name>.py 


### Credits 

Creates a list of extra frames to add to the end of the timelapse, the box next to it sets the time in seconds to show the credits, this results in FPS x Seconds extra frames being added. 

Some file formats like mp4 might miss the final frames in a video so to ensure it shows the last moments it can be useful to freeze the final frame for a second or two. 'Freeze' will do this and has no module.

Module naming structure; 

    .../timelapse_modules/credits_<name>.py 

