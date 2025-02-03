Graph and Datawall Presets in Pigrow

Pigrow includes a powerful system for preconfiguring the creation of graphs and datawalls via “presets.” These presets let you easily re-create visualizations and dashboards by simply selecting a preset name. Two main types of presets are available:

    Graph Presets – Define how sensor data (or other datasets) is processed and displayed in a graph.
    Datawall Presets – Define a composite “infographic” that combines text, images, raw data, and graphs into a single output (typically one image) to display on a screen or webpage.

Graph Presets

A graph preset is stored as a JSON file (located in the ./graph_presets/ folder) that includes two main sections:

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
Datawall Presets

Datawall presets are simple text files (located in the ./datawall_presets/ folder) that allow you to mix several types of content into one cohesive output. In a datawall preset, each line defines an action. For example, a typical preset file might contain:

info_read = sensor_status
picture_path = plant_image
graph_preset = 1weektemp
log_preset = temp_bme

Each option is interpreted as follows:

    info_read:
    Tells Pigrow to run a designated info module. This module queries a remote Raspberry Pi for a block of text (such as sensor status or system information) and returns it. The returned text is stored under the “info” key in the data package.

    picture_path:
    Tells Pigrow to load an image. The system checks whether the requested image is already available locally; if not, it downloads the image from the remote source. The local file path is then stored under the “images” key in the data package.

    graph_preset:
    Tells Pigrow to load a graph preset by name, generate the corresponding graph image, and then store the image’s file path under the “graphs” key in the data package.

    log_preset:
    Tells Pigrow to load the dataset(s) defined in a graph preset (from the corresponding JSON file) without creating a graph. This allows you to use the raw data later (for example, to display tabular data or perform further analysis). The dataset is stored under the “data” key in the data package.

Data Package Sent to the Datawall Module

Once a datawall preset is loaded, Pigrow builds a data package that is passed on to a datawall module. A datawall module is a Python script that receives the data package and generates a composite “datawall” image (or output file). The data package is a dictionary with the following keys:

    info:
    Contains text strings returned by various info modules. For each info module requested (via an info_read line), there is an entry in this dictionary.

    images:
    Contains file paths to images that were loaded or downloaded (via a picture_path line). These images can be embedded in the final datawall.

    data:
    Contains the raw datasets loaded from logs. When you use a log_preset option, Pigrow loads the dataset(s) from the corresponding graph preset JSON file and packages them as a list of dataset dictionaries. Each dataset dictionary includes the key name, trimming mode, start/end times (if applicable), and the actual data points.

    graphs:
    Contains file paths to graph images generated from a graph preset (via the graph_preset line). Each graph image shows processed data according to the graph preset options.

A typical data package might look like this (represented in JSON-like format):

{
  "info": {
    "sensor_status": "All sensors operating normally. Battery level: 92%."
  },
  "images": {
    "plant_image": "/local/path/to/plant_image.jpg"
  },
  "data": {
    "temp_bme": [
      {
        "key": "temp_bme",
        "trim_mode": "none",
        "start_datetime": "2024-01-01T00:00:00",
        "end_datetime": "2024-01-31T23:59:59",
        "data": [
          ["2024-01-01T00:00:00", 21.5],
          ["2024-01-01T01:00:00", 21.3],
          ...
        ]
      }
    ]
  },
  "graphs": {
    "1weektemp": "/local/path/to/graph_1weektemp_graph.png"
  }
}

This complete package is handed to your datawall module, which then uses the provided text, images, data, and graphs to produce a single, unified datawall image. The module simply returns the file path of the final image.
Creating Your Own Datawall Module

If you’re a developer looking to create your own datawall module, you now have all the information you need. Your module will receive a data package with the keys described above. You can access:

    Info text to display as status or commentary,
    Images for visual content,
    Raw datasets if you want to create custom charts or tables,
    Graph images that have already been generated.

Your module’s task is to take these components and assemble them into a single visual output. Typically, your module will perform some layout calculations and then output a composite image file. Once created, your module simply returns the path to this final image.

With these presets and data packaging mechanisms, Pigrow gives you a flexible way to automate not only the creation of graphs but also the assembly of comprehensive datawalls for easy-to-read visual reporting.