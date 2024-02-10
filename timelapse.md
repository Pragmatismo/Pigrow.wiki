# Timelapse tools

Video guide on the timelapse tools - https://www.youtube.com/watch?v=nElWSF5i3jc 

![The Timelapse Tab](https://i.imgur.com/8pE1Pnc.png)

### Triggering camera using CRON 

## Creating Modular Tools




### Timelapse Set Analysis Tools 

Reads the currently selected image set and performs some form of analysis then creating a single image which displays the results. 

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

