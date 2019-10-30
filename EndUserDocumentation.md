# End User Documentation

In this document, the different aspects of end user interaction with the program are described.

This includes printer, format and representation configuration files; the command line and input data specifications.

## Software Requirements
_Graßnick_

`BraillePlot` currently supports the following operating systems:
* Microsoft Windows 7 and newer (32bit/64bit)
* Apple MacOS High Sierra and newer (64bit)
* GNU/Linux (64bit)

As `BraillePlot` is a [Java](https://www.oracle.com/java/) application, a Java Runtime Environment is required.
The minimum supported Java version is Java 11, so make sure, your JRE supports it.

## Command Line Interface
_Graßnick_

To run the `BraillePlot` application, run the following command:

``` bash
java -jar ${path_to_BraillePlot.jar}
```


This will show all supported parameters:

``` java
usage: BraillePlot [-b <arg>] -c <arg> -d <arg> [-f <arg>] [-h] [-i] [-l
       <arg>] [-npw] -p <arg> [-s <arg>] -t <arg> [-v] [-x <arg>] [-y
       <arg>]
Convert csv into braille
 -b,--byte-dump <arg>             Base file path for print data byte dump
                                  file(s) (Omit '.bin' suffix)
 -c,--csv-path <arg>              Path to CSV
 -d,--diagram-type <arg>          Type of the diagram. Possible Values:
                                  [ScatterPlot, LineChart, BarChart]
 -f,--format <arg>                Name of predefined format from
                                  configuration (A4 portrait if not
                                  specified)
 -h,--help                        Print help and exit
 -i,--inhibit-print               Inhibit the printing process
 -l,--log-level <arg>             Logging output level. Possible Values:
                                  [All, Trace, Debug, Info, Warn, Error,
                                  Off] Defaults to 'Info'
 -npw,--no-print-workaround       Do not apply sleeptime workaround for
                                  printer communication. Only has effect
                                  on non-windows machines.
 -p,--printer-config-path <arg>   Path to printer configuration file
 -s,--svg-export <arg>            Base file path for export of svg file(s)
                                  (Omit '.svg' suffix)
 -t,--title <arg>                 Title of the diagram
 -v,--vertical-csv                Parse CSV in vertical instead of
                                  horizontal orientation (Only applicable
                                  for BarChart)
 -x,--xLabel <arg>                Label of X-axis including unit
 -y,--yLabel <arg>                Label of Y-axis including unit
```

In the following, there parameters will be described in detail.
`${arg}` evaluates to the parameter the user supplied.

|opt|long-opt|Has Argument|Required|Description|
|---|---|---|---|---|
|b|byte-dump|&#10004;|&#10006;|Write the final result (which can be send to the embosser) to a file. For each result page, a separate file with the name `${arg}_000.bin` to `${arg}_n.bin` will be created, where n is the number of result pages.|
|c|csv-path|&#10004;|&#10004;|The path to the CSV file, where the input data is stored (see [Input Data Files (CSV)](#input-data-files-(csv))).|
|d|diagram-type|&#10004;|&#10004;|The type of the diagram to generate. Possible values are `ScatterPlot`, `LineChart`, `BarChart`. Keep in mind that the CSV has to match the according specification as described in [Input Data Files (CSV)](#input-data-files-(csv)).|
|f|format|&#10004;|&#10006;|The name of the format to use. Must be defined in the format configuration (see [Configuration Files](#configuration-files)). Defaults to `A4`.|
|h|help|&#10006;|&#10006;|Print the included program usage information and terminate the program.|
|i|inhibit-print|&#10006;|&#10006;|Do not send any data to the embosser. Can be used for test runs when only creating previews via `--svg-export` or `--byte-dump`.|
|l|log-level|&#10004;|&#10006;|Set the logging level of the application. Possible values in increasing verbosity are: `Off`, `Error`, `Warn`, `Info`, `Debug`, `Trace`, `All`. Defaults to `Info`.|
|npw|no-print-workaround|&#10006;|&#10006;|Do not use the implemented workaround on GNU/Linux and MacOS. As currently there are some internal problems when sending multiple large documents to the embosser, the workaround includes a forced waiting time of 100 seconds between sending each page to the embosser. Disable at own risk, documents may be malformatted.|
|p|printer-config-path|&#10004;|&#10004;|The path to the root configuration file (see [Configuration Files](#configuration-files)).|
|s|svg-export|&#10004;|&#10006;|Export a [SVG](https://en.wikipedia.org/wiki/Scalable_Vector_Graphics) based preview of the final embosser output. For each result page, a separate file with the name `${arg}_000.svg` to `${arg}_n.svg` will be created, where n is the number of result pages.|
|t|title|&#10004;|&#10004;|The title which will be embossed to each page that was created in this print job.|
|v|vertical-csv|&#10006;|&#10006;|Parse CSV in vertical instead of horizontal orientation (see [Input Data Files (CSV)](#input-data-files-(csv))).|
|x|x-Label|&#10004;|&#10006;|The description of the x-axis.|
|y|y-Label|&#10004;|&#10006;|The description of the y-axis.|

## Configuration Files
_Kupper_

The configuration files specify the printers properties and a set of formats with their format specific properties. The files are of the type '.properties' (Java Properties Format).

The Java Properties Format holds properties in a tree-like structure of dot-separated namespaces. Values are assigned by a simple '='. The structure of the config files is the following:

![Configuration files hierarchy](img/config_files_hierarchy.svg)

### Properties

In the following a table with all available properties is presented. All distances are measured in milimetres.

| Prefix | Property | Content | Description | Required | Default |
| ------ | ------ | ------ | ------ | ------ | ------ |
| printer. ||||
|| name | string | The name/model of the printer. | &#10004; |
|| mode | enum | The modus operandi with which the printer should print. Not case-sensitive. Can be 'normalprinter' or name of concrete specialization in combination with the printers name(e.g. index_everest_d_v4_graphic_printer). | &#10004; | normalprinter
|| brailletable  | relative filename | A file containing a brailletable mapping for the exporter. | &#10004; | eurobraille.properties
|| floatingDot.support | true/false | The printers capability to print floating dots. | &#10004; | false
|| floatingDot.resolution | non-negative double | The minimum distance between two dot centres. | &#10004; if floating dot is supported | 
|| constraint.[top,left] | non-negative double | The printers base indentation of printing area.| &#10004; | 0
|| constraint.[width,height] | non-negative double | The printers hardware limitation of printing area.| |
|| raster.constraint.[top,left] | non-negative double | Further raster constraints: border from top or left raster edge. Difference to 'printer.constraint': measured in full cells instead of mm.| &#10004; | 0
|| raster.constraint.[width,height] | non-negative double | Further raster constraints: fixed char per line limit or line per page limit. Difference to 'printer.constraint': measured in full cells instead of mm.| |
|| raster.type | enum | The braille raster. Can be any of the following: '6-dot', '8-dot' | &#10004; | 6-dot
|| raster.cellDistance.horizontal | non-negative double | Horizontal distance between two consecutive braille characters. | &#10004; | 3.6
|| raster.cellDistance.vertical | non-negative double | Vertical distance between two braille lines. | &#10004; | 4.8
|| raster.dotDistance.horizontal | non-negative double | Horizontal distance between two dots inside a braille cell. | &#10004; | 2.5
|| raster.dotDistance.vertical | non-negative double | Vertical distance between two dots inside a braille cell. | &#10004; | 2.5
|| raster.dotDiameter | non-negative double | Diameter of a single dot. | &#10004; | 1.5
| format.[name]. ||||||
|| page.width | non-negative integer | Horizontal page size. | &#10004; | 210
|| page.height | non-negative integer | Vertical page size. | &#10004; | 297
|| margin.[top,left,bottom,right] | non-negative integer | Desired minimum margin from respective page border. (Can have greater size in real output, because it will be a multiple of the cell size.) | &#10004; | 10
| representation. ||||||
|| general.nonexistentDataText | string | The placeholder text inserted for missing data. | &#10004; | n/a
|| general.maxTitleHeight | non-negative non-zero integer | The maximum height of the diagram title bar in lines. | &#10004; | 2
|| rasterize.barChart.maxBarThickness | non-negative integer | The maximum thickness of bars in braille cells. | &#10004; | 3
|| rasterize.barChart.minBarThickness | non-negative integer | The minimum thickness of bars in braille cells. | &#10004; | 1
|| rasterize.barChart.padding.title | integer | Vertical padding between title bar and diagram area in braille cells. | &#10004; | 0
|| rasterize.barChart.padding.caption | integer | Horizontal padding between bar group cations and the bars in braille cells. | &#10004; | 1
|| rasterize.barChart.padding.groups | integer | Vertical padding between two groups of bars (excluding borders) in braille cells. | &#10004; | 2
|| rasterize.barChart.padding.bars | integer | Vertical padding between two bars in the same group (excluding borders) in braille cells. | &#10004; | 1
|| floatingDot.minBarWidth | non-negative double | The desired minimum bar width for bar charts. | &#10004; | 20
|| floatingDot.maxBarWidth | non-negative double | The desired maximum bar width for bar charts. | &#10004; | 30
|| floatingDot.minBarDist | non-negative double | The desired minimum distance between bars for bar charts. | &#10004; | 10
|| floatingDot.secondAxis | true/false | Decides wether a second y-axis will be plotted on the right side. | &#10004; | true
|| floatingDot.frames | true/false | Decides wether frames should be drawn around data points in line plots. | &#10004; | true
|| floatingDot.derivation | true/false | Decides wether numbered axes should be named with numbers or with letter derivations. | &#10004; | true
|| floatingDot.grid | true/false | Decides wether a grid should be drawn. | &#10004; | true
|| floatingDot.dotFrame | true/false | Decides wether only dot frames should be used for all data series for framed line plots. If floatingDot.frames is true, this attribute takes higher priority. | &#10004; | false
|| floatingDot.barAccumulation | true/false | Decides wether bar charts should be drawn as stacked bar charts (true) or grouped bar charts (false). | &#10004; | false

## Input Data Files (CSV)
_Graßnick_

We aim to support the same input data in CSV files as [SVG-Plott](https://github.com/TUD-INF-IAI-MCI/SVG-Plott) does.
This includes unique csv patterns for:
* Bar Charts
* Categorical Bar Charts
* Line/Scatter Plots

At the moment of writing, the following patterns are supported:

### Simple Bar Charts (no categories):

  #### Vertical
  `--vertical-csv --diagram-type BarChart`

  |Column 1|Column 2|
  |---|---|
  |${Name_of_sample_1}|${Value_for_sample_1}|
  |${Name_of_sample_2}|${Value_for_sample_2}|
  |...|...|
  |${Name_of_sample_n}|${Value_for_sample_n}|

  [Example File](../blob/master/src/main/resources/examples/csv/0_bar_chart.csv)


### Categorical Bar Charts

  #### Vertical
  `--vertical-csv --diagram-type BarChart`

  |Column 1|Column 2|Column 3|...|Column n|
  |---|---|---|---|---|
  ||${Name_of_category_1}|${Name_of_category_2}|...|${Name_of_category_n}
  |${Name_of_dataset_1}|${Value_1_for_dataset_1_in_category_1}|${Value_2_for_dataset_1_in_category_2}|...|${Value_n_for_dataset_1_in_category_n}|
  |${Name_of_dataset_2}|${Value_1_for_dataset_2_in_category_1}|${Value_2_for_dataset_2_in_category_2}|...|${Value_n_for_dataset_2_in_category_n}|
  |...|...|...|...|...|
  |${Name_of_dataset_n}|${Value_1_for_dataset_n_in_category_1}|${Value_2_for_dataset_n_in_category_2}|...|${Value_n_for_dataset_n_in_category_n}|

  [Example File](../blob/master/src/main/resources/examples/csv/0_bar_chart_categorical_vertical.csv)

### Scatter and Line Plots

  #### Horizontal
  `--diagram-type ScatterPlot` or `--diagram-type LineChart`

  |Column 1|Column 2|Column 3|...|Column n|
  |---|---|---|---|---|
  |${Name_of_dataset_1}|${XValue_1_for_dataset_1}|${XValue_2_for_dataset_1}|...|${XValue_n_for_dataset_1}
  ||${YValue_1_for_dataset_1}|${YValue_2_for_dataset_1}|...|${YValue_n_for_dataset_1}
  |${Name_of_dataset_2}|${XValue_1_for_dataset_2}|${XValue_2_for_dataset_2}|...|${XValue_n_for_dataset_2}
  ||${YValue_1_for_dataset_2}|${YValue_2_for_dataset_2}|...|${YValue_n_for_dataset_2}
  |...|...|...|...|...|
  |${Name_of_dataset_n}|${XValue_1_for_dataset_n}|${XValue_2_for_dataset_n}|...|${XValue_n_for_dataset_n}
  ||${YValue_1_for_dataset_n}|${YValue_2_for_dataset_n}|...|${YValue_n_for_dataset_n}


  [Example File](../blob/master/src/main/resources/examples/csv/1_scatter_plot.csv)

### Global rules for all CSV patterns
  * Each column has to be separated by the `,` character
  * Values need to be of numerical type
  * Fractional rational numbers, e.g. floats, have to be escaped by placing the `"` character at the beginning and and on the end of that number (e.g. `"3,5"`)
