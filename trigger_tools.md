# Trigger Tools 

### Write Log
 Script for writing to a log file, by default to the trigger_log.txt log.
 
    log=/home/pi/Pigrow/logs/trigger_log.txt
 
    script="text with spaces"
        
    message="text with spaces"
        
Note: to include spaces ensure the text is in "speech marks"

    ./write_log.py script="testing" message="a test of the log tool"

 will write the line

    testing@2023-03-11 20:49:01.167654@a test of the log tool

