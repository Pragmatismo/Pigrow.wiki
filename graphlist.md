# List of Graph Modules 

## Basic

### Line

![line_graph](https://user-images.githubusercontent.com/7447727/223803143-61eb41eb-91f9-450a-8b59-2b86fdf4df95.png)

### Bar

![bar_graph](https://user-images.githubusercontent.com/7447727/223805351-0f77bcbe-62c8-4984-9a3c-4a6035ee1931.png)

### Histogram

![histogram_graph](https://user-images.githubusercontent.com/7447727/223805688-95ce229c-e8d4-4cee-83ed-4462aad3392f.png)

### Day Range

![day_range_graph](https://user-images.githubusercontent.com/7447727/223805936-8267ffca-9442-431f-8d00-3a7574daffd3.png)

### Overlaid Days

![overlaid_days_graph](https://user-images.githubusercontent.com/7447727/223806237-55bb58fa-f9bf-4e2a-9139-8570725813f8.png)

### Averages 

![averages_graph](https://user-images.githubusercontent.com/7447727/223806721-2e8ed13d-8188-4359-9ba2-187d8f78761b.png)

With only the daily average shown;

![averages_graph](https://user-images.githubusercontent.com/7447727/223807157-b5d40a2d-a62c-45b5-b933-ef6b8e398af8.png)

### Day Night 

For location based sunset/sunrise times this uses the python module suntime which can be installed using;

    pip3 install suntime

or using the gui install dialogue. 

![day_night_graph](https://user-images.githubusercontent.com/7447727/223809534-52995ac8-3739-4743-8cc8-9bb2b44cfc72.png)

### Colourful 

Each day is given it's own colour to help see daily patterns. 

 ![colorful_graph](https://user-images.githubusercontent.com/7447727/223807902-f281a784-4c02-4553-9e92-0d9e15cfaf75.png)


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

 
