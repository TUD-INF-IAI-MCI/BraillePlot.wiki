Since the application developed in this project is a command line tool, we want to integrate it into the existing GuiSvgPlot tool. For this purpose, we will work on a GuiSvgPlot project fork. There the brailleplot app will be presented as selectable output device, enabling the direct creation of braille diagrams via the GUI. Additionally to listing it as available output device, some extending changes to GuiSvgPlot are required. Here is an overview of the integration doals:

* list brailleplot as output device
* show brailleplot svg exporter output in preview
* ...

### Diagram creation in GuiSvgPlot

The original current approach to build a svg diagram via SvgPlot looks like this:

```
String tempPath = this.guiSvgOptions.getCsvPath();
File tempCSV = new File(tempPath);
File newCsv = new File(file.getAbsolutePath().replaceAll(".svg", ".csv"));
if (tempCSV.exists())
    Files.copy(tempCSV.toPath(), newCsv.toPath(), StandardCopyOption.REPLACE_EXISTING);

this.guiSvgOptions.setOutput(file.getAbsolutePath());
this.svgOptionsService.buildSVG(guiSvgOptions.getOptions());
this.popOver_infos.hide();
this.popOver_warnings.hide();
GuiSvgPlott.getInstance().closeWizard(true);
```

The `guiSvgOptions` variable holds an instance of `SvgOptionsService` which is GuiSvgPlots own model class holding all data and properties of the chart. Essentially it wraps an instance of `SvgPlotOptions`, which comes directly from the `tud.tangram.svgplot.options` package.

This data which was accumulated during the plot creation process in the graphical user interface is then passed to the `buildSvg()` method of the `SvgOptionsService`, which is a controller class doing the invokation of SvgPlot.

