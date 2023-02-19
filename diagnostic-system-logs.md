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

    timenow            - datetime.datetime.now()
    mem_avail
    mem_free
    mem_total 
    ps_all_info
    ps_all_threads
    ps_all_users
    ps_for_root
    ps_for_user
    ps_sshd
    uptime_seconds
    cpu_ctx_switches
    cpu_frequency
    cpu_interrupts
    cpu_max_frequency
    cpu_min_frequency
    cpu_soft_interrupts
    cpu_temp_cpu_thermal
    disk_busy_time
    disk_free
    disk_read_bytes
    disk_read_count
    disk_read_merged_count
    disk_read_time
    disk_usage_pcent
    disk_used
    disk_write_bytes
    disk_write_count
    disk_write_merged_count
    disk_write_time
    load_ave1
    load_ave15
    load_ave5
    net_bytes_recv
    net_bytes_sent
    net_dropin
    net_dropout
    net_errin
    net_errout
    net_packets_recv
    net_packets_sent
    swap_in
    swap_out
    swap_pcent
    vmem_active
    vmem_available
    vmem_free
    vmem_pcent
    vmem_total
    vmem_used
    clock_H264
    clock_arm
    clock_audio
    clock_core
    clock_dpi
    clock_emmc
    clock_hdmi
    clock_isp
    clock_pixel
    clock_uart
    clock_v3d
    clock_vec
    display_power
    get_throttled = 0x0
    lb_fails
    lcd_info
    libcam_interfaces
    oom_events
    oom_lifesize
    oom_maxtime
    oom_totaltime
    picam_detected
    picam_supported
    vc4_alloc_fail
    vc4_compactions
    volts_core
    volts_sdram_c
    volts_sdram_i
    volts_sdram_p


### selflog_netspeed.py 


### pi_eye_logger.py 

