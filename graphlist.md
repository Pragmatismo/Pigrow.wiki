# List of Graph Modules 

## Basic

### Line

A simple line graph, will overlay and create a ledger if more than one log is supplied. 

![line_graph](https://user-images.githubusercontent.com/7447727/223803143-61eb41eb-91f9-450a-8b59-2b86fdf4df95.png)

### Bar

![bar_graph](https://user-images.githubusercontent.com/7447727/223805351-0f77bcbe-62c8-4984-9a3c-4a6035ee1931.png)

### Histogram

Shows the quantity of similar values for hourly or daily averages. 

![histogram_graph](https://user-images.githubusercontent.com/7447727/223805688-95ce229c-e8d4-4cee-83ed-4462aad3392f.png)

### Day Range

Bar chart showing the minimum daily value in blue and the maximum in red.

![day_range_graph](https://user-images.githubusercontent.com/7447727/223805936-8267ffca-9442-431f-8d00-3a7574daffd3.png)

### Overlaid Days

Line graph of each day's values overlaid in a different colour, useful for spotting trends and deviations. 

![overlaid_days_graph](https://user-images.githubusercontent.com/7447727/223806237-55bb58fa-f9bf-4e2a-9139-8570725813f8.png)

### Averages 

![averages_graph](https://user-images.githubusercontent.com/7447727/223806721-2e8ed13d-8188-4359-9ba2-187d8f78761b.png)

With only the daily average shown;

![averages_graph](https://user-images.githubusercontent.com/7447727/223807157-b5d40a2d-a62c-45b5-b933-ef6b8e398af8.png)

### Day Night 

A line graph overlaid on the day-night graphic which shows either sunset-sunrise or lamp on / lamp off

![day_night_graph](https://user-images.githubusercontent.com/7447727/223809534-52995ac8-3739-4743-8cc8-9bb2b44cfc72.png)

To set the light period to be between 7:00 and 22:00

    use_time=lamp
    light_on_time_hour=7
    light_on_time_min=0
    light_off_time_hour=22
    light_off_time_min=00

To display use the daily sunset and sunrise times based on global location;

    use_time=sun
    latitude=51.50
    longitude=0.12

Default location is London, UK. To change this you can look up your own latitude and longitude. 

For location based sunset/sunrise times this uses the python module suntime which can be installed using;

    pip3 install suntime

or using the gui install dialogue. 


### Cumulative 

Adds the sum of all prior values to each data point.

![cumulative_graph](https://user-images.githubusercontent.com/7447727/223855776-41d201f9-5ef1-4ee1-a764-58870f51f1ca.png)

(graphing temp like this makes no sense but I didn't have anything that does)


### Colourful 

Each day is given it's own colour to help see daily patterns. 

 ![colorful_graph](https://user-images.githubusercontent.com/7447727/223807902-f281a784-4c02-4553-9e92-0d9e15cfaf75.png)

## Threshold Values

Graphs that show use the extremely low, low, high, extremely high values. 

### Thresholds Hourly

The count of value readings that are outside the ideal window.

![thresholds_hourly_graph](https://user-images.githubusercontent.com/7447727/223847173-7ce55023-ff16-4107-9283-9d934ca2dabf.png)


### Thresholds Pie

The percentage of values in each threshold window.

![thresholds_pie_graph](https://user-images.githubusercontent.com/7447727/223846933-179d163f-6cc4-484c-96f2-24ef71b4d7ba.png)


### Median Hour

The values split into hour bins and coloured based on threshold values
 
![median_hour_graph](https://user-images.githubusercontent.com/7447727/223846730-e499c4cf-cda3-49d8-85bc-50ffdde745eb.png)

## Multiple Log Graphs 

### Two Axis

Must have exactly two logs loaded, gives each their own axis. Useful for comparing trends.

![twoaxis_graph](https://user-images.githubusercontent.com/7447727/223850129-874cc7c9-2ce6-4b87-9edf-599e020b4c8f.png)

### Compare 

Must have exactly two logs loaded, finds the closest data points and compares the values.

When logs are recording with different durations between values this is will visible in the 'Time Difference Between closest log value' section. The following graph shows ambient air temperature recorded with a BME280 every 1 min compared with the CPU temperature recorded every 15 min. 

![compare_graph](https://user-images.githubusercontent.com/7447727/223851853-ac12a6a0-9787-46a9-864e-4ea3115a9d25.png)

(Currently you might need to have the more fine grained dataset as the first one loaded) 


## Log Analysis 

### Time Difference 

calculates the time difference between log entries, useful for check for intermittent sensors.

![difference_time_graph](https://user-images.githubusercontent.com/7447727/223812132-1872bd6b-7ae2-45aa-8d08-81566f754649.png)

### Value Difference 

the difference in values between each log entry 

![difference_values_graph](https://user-images.githubusercontent.com/7447727/223812837-f28857dd-1b12-4428-bcd3-fcfd02910e30.png)

### Rate of Change

This is not a very good graph, it needs reworking but it can be useful in select situations. 

It attempts to detect the positive and negative movements in the value and mark the change of the value per hour, the value change per period of change, and the duration of the period of change. 

Changed the log_window_size option will help tune results depending on the log size and granularity required. 

![rate_of_change_graph](https://user-images.githubusercontent.com/7447727/223820795-807882b0-74ac-4823-8f09-2ee6b5ea7873.png)

## Graphical 

### picture bar

A bar graph using pictures, this takes an image (pic_to_use=flower.png) and divides it into three sections repeating or stretching the middle section to fill the bar. These are set with top_cut_location and bottom_cut_location which are the amount of pixels down from the top. 

    use_val_set= day average 
                 day min
                 day max 
                 day range
                 last

    middle_method = repeat
                    stretch  

![picture_bar_graph](https://user-images.githubusercontent.com/7447727/223823812-5e1c1b6b-0050-4aed-8f40-8d5fcca6e68e.png)

## Animation

### Icon

Draws a bar on a supplied image, when animated can be overlaid onto a video to provide a graphical display. 

![ani_icon_1677702121](https://user-images.githubusercontent.com/7447727/223841286-f7149eb4-96be-4fc7-87c1-592ce1ebfdca.png)

Set an image with an area to be replaced by the value display bar

    pic_to_use=thermometer.png

Located the maximum size of the value bar

    bar_bottom_x=62
    bar_bottom_y=350
    bar_height=334
    bar_width=87

The value labels on the image can be set using the 'Y axis Minimum' and 'Y axis Maximum' settings.  

   
 
