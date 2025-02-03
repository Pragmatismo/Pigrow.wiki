Pigrow includes a powerful system for preconfiguring the creation of graphs and datawalls via “presets.” These presets let you easily re-create visualizations and dashboards by simply selecting a preset name. Two main types of presets are available:

    Graph Presets – Define how sensor data (or other datasets) is processed and displayed in a graph.

    Datawall Presets – Define a composite “infographic” that combines text, images, raw data, and graphs into a single output (typically one image) to display on a screen or webpage. When these include graphs or log data they will load it from a graph preset. 

The easiest and best way of making a graph preset is to design the graph in the graphs tab then press 'save' beside the preset dropdown, it will ask for a name and then you'll be able to use this in recreating the graph in the future or making datawall presets.


#Graph Presets

A graph preset is stored as a JSON file (located in the 'graph_presets' folder) that includes two main sections:

Datasets:

    Each dataset entry defines the source data to be graphed. Options include:

        key – The name or identifier of the dataset (for example, "temp_bme").
        trim_mode – Indicates how data is trimmed. Typical options are:
            none – Use the full dataset.
            custom – Use a user-selected time range.
            last:<unit>:<count> – Use the last n time units (e.g., last:Day:7).
            log:<index> – Use a reference log’s date range.
        Start/End Times: (For modes such as none or custom) These optional fields define the date range to use.
        Other Options: If the dataset comes from a “datasucker” module or a log file, additional settings such as file paths, split characters, or JSON keys are stored.

Graph Options:

    This section specifies the graph type (for example, “line”, “histogram”, etc.) and any additional plotting options such as:
        Y-Axis Minimum/Maximum
        Width/Height (which define the image size)
        Styling Options: Such as marker type, line style, color palettes, and legend positioning.

When you select a graph preset, Pigrow loads the JSON file, reconstructs the dataset(s) using the preset parameters, and then creates the graph (saving it as an image file). The graph’s file path is then stored for later use or display.
