The pigrow has scripts designed to log system performance and health, these are run by cron at set intervals. Generally ever 15 min is suggested. 

### selflog.py

This is the more basic system logging tool it captures; 

                     st = os.statvfs("./")
     disk_total    - st.f_blocks * st.f_frsize
     disk_used     - (st.f_blocks - st.f_bfree) * st.f_frsize
     disk_free     - st.f_bavail * st.f_frsize
     disk_percent  - (used / total) * 100
     timenow       - datetime.datetime.now()
     uptime_sec    - /proc/uptime 
     uptime_str    - human readable uptime 
     load_ave1     - os.getloadavg()
     load_ave5     - os.getloadavg()
     load_ave15    - os.getloadavg()
     memtotal      - /proc/meminfo 
     memfree       - /proc/meminfo
     memavail      - /proc/meminfo
     cpu_temp      - /opt/vc/bin/vcgencmd measure_temp

it also checks if 'reddit_setings_ear.py' and 'checkDHT.py' are running using pidof and checking /proc/<pid>/status to return a count of the times it's running and it's status, though now checkDHT is obsolete this function will soon be changed to monitor the newer scripts. 

log is saved to '/home/<USER>/Pigrow/logs/selflog.txt' currently there are no command line arguments for this script beside -h and --help. 

### selflog_adv.py 

A more advanced system logging tool which captures more information. 

### selflog_netspeed.py 


### pi_eye_logger.py 

