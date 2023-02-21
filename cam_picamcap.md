# picamcap.py

This is a tool that uses the python module picamera to take a photo using a camera attached to the raspberry pi's CSI port (the ribbon cable), it loads settings from a config file created in the pigrow gui, takes an image and saves to the given folder with the name cap_\<TIMESTAMP>.jpg  

- this script currently doesn't write to the error log.

This script will not take an image if more than 95% of the storage space is being used, this is to protect the rest of the system and allow normal operation to continue.

## Setting up a Camera to use picamcap.py 

## picamcap.py Command line

picamcap.py is a command line tool designed to be called by cron, used over SSH, or called by the GUI and other scripts.

A typical cron line using picamcap.py is; 

    */5 * * * * /home/pi/Pigrow/scripts/cron/camcap.py set=picam_fluro.txt

### settings file

specify which settings file to use;

    set=/home/<USERNAME>/Pigrow/config/picam_settings.txt
    set=picam_settings.txt

### captured images folder 

The folder to save captured images

    caps=/home/<USERNAME>/Pigrow/caps/

### filename 

set a full path and filename to output the image to

    filename=/home/<USERNAME>/images/testimage.jpg 

 