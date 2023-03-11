### Datawall Modules

Create A single image combining information from info modules, graphs and log analysis into a visual display. 

**Currently there are only two ugly datawalls in the system, anyone wanting to make or design their own i'd love to help, when we have more i'll make a repository and a system for users to upload their own easily with tools to allow others to import and customise them**

## Selflog 

**Preset: datawall_selflog.txt**

**Module: datawall_selflog.py**

A very basic display of information from selflog.txt created by [selflog.py](https://github.com/Pragmatismo/Pigrow/wiki/diagnostic-system-logs#selflogpy), designed to show basic system health at a glance. 

![datawall_selflog](https://user-images.githubusercontent.com/7447727/224096666-29e53bf1-0100-46c9-a44b-0babb4eb7bb1.png)

This can be used to spot over heating, running low on disk space, heavy system load (via load averages and memory available), system resets (every time uptime drops to zero it's a system reset) 

- Note the graph in the lower right corner is now obsolete as check_DHT is no longer used and will be switched out with a more useful one or with a box of text information soon.  


## Basic Growbox Information

Shows the most recent image, the on-off state of relays, temp and humid graphs, recent switch log activity and recent error log activity. Can be used with presets for showing the last day, week, or the entire log.

**Preset:**
 -   -   **datawall_basic_daily.txt**
 -   -   **datawall_basic_weekly.txt**
 -   -   **datawall_basic_all.txt**

**Module:datawall_basic_info.py** 

![datawall_basic_info](https://user-images.githubusercontent.com/7447727/224116771-e09ee05b-cf0a-4d90-9a63-ca02ec8c7f4e.png)

The preset expects a graph preset of temp_bme.txt, to use a different log edit the datawall preset text files to point your desired log file. 