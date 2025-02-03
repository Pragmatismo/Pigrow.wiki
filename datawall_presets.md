 THIS DATA IS NOW OBSOLETE WITH THE NEW IMPROVED DATAWALL IN THE NEW GUI, IF YOU STUMBLE ON IT THEN DISREGARD AND LOOK AT THE NEW ONE


# Datawall Presets 

The datawall preset is a key=value text file containing a list of operations and settings, it's able to read info modules and create graphs with the output bundled for the info module. 

This system makes it easy to use a single datawall module to create different outputs - for example selflog_daily, selflog_weekly, and selflog_all vary which time period the logs display. It also makes it easy to use the same module with different sensors, the basic grow display datawall for example loads temperature data using a log preset called temp_bme.txt to use the same datawall module with a dht22 sensor we would create a log preset loading from the dht log called something like temp_dht.txt and simply change the log_preset=temp_bme.txt line to point to temp_dht.txt instead. 

Currently there available datawalls are very limited but I, and hopefully other contributors, will be working on creating a wide range of new ones including various simple displays as well as more complex dynamic structures that will display whatever information they're handed. 

## Structure of a datawall preset 

The preset is read line by line.

### Info Modules 

    info_read=boxname

runs the info module of that name on the raspberry pi, in this example info_boxname.py which returns the name of the pigrow. 

    picture=recent

runs the picture info module on the raspberry pi, e.g. picture_recent.py which returns the path address of the most recent image capture. 

(note, the old gui will save this image into your caps folder when making the datawall - when using more complex picture scripts that create edited images this behaviour may be annoying though won't cause any problems, you'll need to delete them before making a timelapse though)  

### New Graph

First the graph must be initiated and named, 

    graph_name = temp

### Loading logs 

before making a graph you need to load the log, logs can also be passed to the datawall module for further processing if required. 

The data for the graph is loaded using a log preset, data extraction settings can then be changed if required, see [log preset](link to that here) for more information. Finally the log must be loaded which is called by a line reading 'load_log'.  

    log_preset = temp_bme.txt
    log_setting = limit_date:week
    load_log   

### Graph Settings 

once the log has been loaded the graph module must be selected 

    graph_module = line

graph settings can then be selected, including standard settings such as width and height 

    graph_setting = size_h:6
    graph_setting = size_v:3

most graph modules also have their own unique settings, for example the line graph module allows us to disable the datapoint marker, or set it to a circle.  

    graph_setting = marker:
    graph_setting = marker:o

to create the graph and package it for the datawall the line must read 

    make_graph

We can make as many graphs as we like, to make a humid graph we might add

    graph_name = humid
    log_preset = temp_bme.txt
    log_setting = key_pos:humid
    log_setting = label:Humidity
    load_log
    graph_module = line
    graph_setting = size_h:6
    graph_setting = size_v:3
    make_graph

### The Datawall 

If no datawall module is selected you can use the datawall preset to simple make a list of graphs, when a datawall module is selected it will be imported and handed a list of information. 

    make_datawall(made_graph_list, datawall_path, list_of_datasets, infolist=info_text_dict) 

made_graph_list - a list of the created graphs, currently this is a list in the order they were created but i'm going to change it to be a dict graph_name = graph path

datawall_path - the output file path, e.g. selflog_display.png 

list_of_datasets - any loaded logs that have been passed to the module for processing, for example when seeking high/low values or similar. 

infolist - a dict containing all the output from the info modules, infolist[info_module_name] = output 

