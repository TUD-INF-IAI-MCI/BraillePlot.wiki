_Kupper_

Since the application developed in this project is a command line tool, we wanted to integrate it into the existing GuiSvgPlot tool. For this purpose, I worked on a GuiSvgPlot project fork.

The original plan was to include the brailleplot app as another selectable output device, enabling the direct creation of braille diagrams via the GUI. Additionally to listing it as alternative device, some extending changes to GuiSvgPlot were required. Here is an overview of the integration goals:

* list brailleplot as alternative output device
* show brailleplot svg exporter output in preview
* keep screen reader optimization
* offer different output actions: printing on device, svg export, text dump

A minor problem presented itself on the first integration try, which is that the integration of the brailleplot app cannot simply happen by adding it as a normal output device option, just as the other options (Standard, TigerEmbosser, Screen, PinDevice, ...), since these are just options handed over to SvgPlot, which then essentially treats them as different modes of operation. They are defined in an enum that comes from the SvgPlot package itself.

Our brailleplot application however is completely indepented from SvgPlot and rather serves as alternative plot generation process. So it will be necessary to extend the GuiSvgPlot structure to portray this relation. This will be done by extending the GUI to contain a new selection field for the diagram engine, which can either be "SvgPlot" or "Brailleplot". The field for the output device will be used for the available brailleplot configuration files, which represent real physical embossing devices.

The limitations of the braille plot usecase however will also limit the available options significantly, when brailleplot is used as diagram creation engine. Only a subset of the defined settings and parameters in the GUI can be passed to the application. This limitation of the controller must of course be represented in the GUI view. The resulting changes which were made to the GUI to achieve this are presented in the section [Restrictions](#restrictions).

## Diagram creation in GuiSvgPlot

The original current approach to build a svg diagram via SvgPlot is implemented in the `SvgOptionsService` controller and looks like this:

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

The `guiSvgOptions` variable holds an instance of `GuiSvgOptions` which is GuiSvgPlots own model class holding all data and properties of the chart. Essentially it wraps an instance of `SvgPlotOptions`, which comes directly from the `tud.tangram.svgplot.options` package.

This data which was accumulated during the plot creation process in the graphical user interface is then passed to the `buildSvg()` method of the `SvgOptionsService`, which is a controller class doing the invokation of SvgPlot.

## Extending the current approach

To use the options contained in the wrapped SvgPlotOptions object `options`, it must first be understood how its members are structured:

* `size :Point` = describes the paper format
* `xUnit :String` = information that the user entered as x-axis caption
* `yUnit :String` = information that the user entered as y-axis caption
* `title :String` = diagram title
* `output :File` = selected diagram output file (in our usecase maybe the svg export)
* `csvPath :String` = path of the diagram data csv
* `csvType :CsvType` = csv data alignment type enum
* `csvOrientation :String` = csv data orientation enum

This is the information which will be used to control the brailleplot application.

## Invokation of the brailleplot application

To use brailleplot functionality in GuiSvgPlot the packed brailleplot jar and liblouis were added as build depencies in GuiSvgPlots maven pom.xml (Project Object Model). Before they can be used, the brailleplot jar must be installed into the local maven repository.

```
        <dependency>
            <groupId>de.tudresden.inf.mci.brailleplot</groupId>
            <artifactId>brailleplot</artifactId>
            <version>2019-09-06</version>
        </dependency>

        <dependency>
            <groupId>org.liblouis</groupId>
            <artifactId>liblouis-java</artifactId>
            <version>4.2.0</version>
        </dependency>
```

Now that the brailleplot classes are available in GuiSvgPlot, the `SvgOptionsService` controller class implementation will be extended to behave differently when "Brailleplot" is selected as diagram creation engine. This is the code used for this purpose:

```
            // If BraillePlot is selected as generator
            if (guiSvgOptions.getOutputGenerator().equals(OutputGenerator.BraillePlot)) {
                logger.info(bundle.getString("info_functionality_restricted"));

                if (!brlplot.isInitialized()) {
                    brlplot.initialize();
                }

                if (!guiSvgOptions.getCsvPath().isEmpty()) {
                    if (!guiSvgOptions.getBrlPlotPrint() && !guiSvgOptions.getBrlPlotSvgExport() && !guiSvgOptions.getBrlPlotTextDump()) {
                        Alert missingPrinter = new Alert(Alert.AlertType.WARNING);
                        missingPrinter.setTitle(this.bundle.getString("brailleplot_no_action"));
                        missingPrinter.setHeaderText(this.bundle.getString("brailleplot_no_output_generated"));
                        missingPrinter.setContentText(this.bundle.getString("brailleplot_please_select_action"));
                        missingPrinter.getDialogPane().setMinHeight(Region.USE_PREF_SIZE);
                        missingPrinter.showAndWait();
                        return;
                    }
                    brlplot.configure(guiSvgOptions.getBrlPlotConfig().getAbsolutePath());
                    brlplot.processInput(svgPlotOptions);
                    if (guiSvgOptions.getBrlPlotPrint()) {
                        String targetDeviceName = brlplot.print();
                        logger.info(this.bundle.getString("brailleplot_print_message") + ": " + targetDeviceName);
                    }
                    FileChooser fc = new FileChooser();
                    File initialDir = new File(System.getProperty("user.home"));
                    String initialName = (guiSvgOptions.getTitle().isEmpty() ? "untitled" : guiSvgOptions.getTitle()).toLowerCase();
                    if (guiSvgOptions.getBrlPlotSvgExport()) {
                        fc.setInitialDirectory(initialDir);
                        fc.getExtensionFilters().add(new FileChooser.ExtensionFilter("Scalable Vector Graphics (SVG)", "*.svg"));
                        fc.setInitialFileName(initialName + ".svg");
                        File file = fc.showSaveDialog(GuiSvgPlott.getInstance().getPrimaryStage());
                        if (file != null) {
                            String svgPath = file.getAbsolutePath();
                            String svgLegendPath = svgPath.substring(0, svgPath.length() - 4) + "_legend.svg";
                            brlplot.svgExport(svgPath, svgLegendPath);
                            logger.info(this.bundle.getString("brailleplot_svg_export_message") + ": " + file.getAbsolutePath());
                            initialDir = file.getParentFile(); // save location for txt dump
                        }
                    }
                    if (guiSvgOptions.getBrlPlotTextDump()) {
                        fc.setInitialDirectory(initialDir);
                        fc.getExtensionFilters().add(new FileChooser.ExtensionFilter("Text Dump", "*.bin"));
                        fc.setInitialFileName(initialName + ".txt");
                        File file = fc.showSaveDialog(GuiSvgPlott.getInstance().getPrimaryStage());
                        if (file != null) {
                            String txtPath = file.getAbsolutePath();
                            String txtLegendPath = txtPath.substring(0, txtPath.length() - 4) + "_legend.txt";
                            logger.info(this.bundle.getString("brailleplot_text_dump_message") + ": " + file.getAbsolutePath());
                            brlplot.textDump(txtPath, txtLegendPath);
                        }
                    }
                }
            }
```

The concrete implementation of the calls to brailleplot were implemented in a separate new controller called `BraillePlotService`. It can be found in the `application.service` package.

The application model in the class `GuiSvgOptions` had to be extended with fields for:

* output generator: "SvgPlot", "BraillePlot"
* brailleplot configuration file (displayed in the output device selection)
* boolean fields for output actions: start print job, textdump, svg export

## Restrictions

The brailleplot application cannot handle every parameter that can be passed to SvgPlot. GuiSvgPlot however was specifically designed to control SvgPlot. Therefore it was required to restrict some GUI functionalities in the case of brailleplot being selected as the diagram engine. Some other GUI fields that were specifically added for brailleplot then again should not be visible when SvgPlot is selected.

This was done by registering an event handler for the engine selection field. Whenever the selections changes, the method deactivates or reactives, hides or shows the according fields in the GUI.

## Screenreader optimization

An important feature of GuiSvgPlot is that it is optimized for use with a screen reader. This is essential for the interface to be useable by visually impaired people. All extension were made in a way to keep this compatibility.

The GuiSvgPlot interface is implemented via JavaFX. The definiton of GUI controls is done in an external FXML file called `ChartWizardFrame.fxml`. All additionally defined fields were equipped with an `focusTraversable` and `accessibleHelp` attribute, which controls the text that the screen reader is reading whenever the control gets focused. For GUI tabs that are being disabled completely when brailleplot is selected, because of the necessary restrictions, normally no control can be focused. To still give an appropriate feedback, in this case I added a dummy text control which reads an information message telling the user that no settings in the selected tab can be applied to the brailleplot diagram creation process.

## Language localization

GuiSvgPlot loads different language text from a resource bundle for localization. Of course, this was regarded in the brailleplot integration. The resource bundle was extended accordingly:

*langBundle_de.properties*
```
# ...
label_output_generator=Diagrammerzeugung
label_brailleplot_actions=Aktionen w\u00E4hlen\nf\u00FCr "Erstellen"
outputGenerator_svgplot=SvgPlot
outputGenerator_brailleplot=BraillePlot
brlPlotMode_defaultprinter=Standarddrucker
brlPlotMode_textdump=Textdatei
brlPlotMode_svgexport=SVG Export
info_functionality_restricted=Der ausgew\u00E4hlte Generator unterst\u00FCtzt nicht alle Funktionen.
brailleplot_not_supported=Einstellungen in dieser Registerkarte werden von BraillePlot nicht unterst\u00FCtzt.
liblouis_missing=LibLouis Library nicht gefunden in
brailleplot_insufficient_area=Nicht gen\u00FCgend Platz
brailleplot_config_error=Ausgabeger\u00E4t-Konfiguration fehlerhaft
brailleplot_print_on_default=Druckauftrag erzeugen
brailleplot_textdump=Textdatei exportieren
brailleplot_svgexport=SVG exportieren
no_output_generated=Keine Daten. Es wird keine Ausgabe erzeugt.
brailleplot_print_message=Druckauftrag gestartet auf
brailleplot_svg_export_message=SVG exportiert
brailleplot_text_dump_message=Textdatei exportiert
brailleplot_printer_not_installed=Ger\u00E4t nicht gefunden
brailleplot_no_printer_with_name=Auf dem System ist kein Drucker mit folgendem Name installiert
brailleplot_check_config_printer_name=Bitte pr\u00FCfen Sie den Ger\u00E4tename (printer.name) in der Konfiguration
brailleplot_no_action=Nicht m\u00F6glich. Keine Ausgabeaktion gew\u00E4hlt!
brailleplot_no_output_generated=Es erfolgt keine Ausgabe.
brailleplot_please_select_action=Bitte w\u00E4hlen Sie mindestens eine Ausgabeaktion.
```

*langBundle_en.properties*
```
# ...
label_output_generator=Diagram Engine
label_brailleplot_actions=Select actions for "Create"
outputGenerator_svgplot=SvgPlot
outputGenerator_brailleplot=BraillePlot
brlPlotMode_defaultprinter=Default Printer
brlPlotMode_textdump=Text Dump
brlPlotMode_svgexport=SVG Export
info_functionality_restricted=The selected generator does not support all features.
brailleplot_not_supported=Settings in this tab are not supported by BraillePlot.
liblouis_missing=LibLouis library not found in
brailleplot_insufficient_area=Insufficient area
brailleplot_config_error=Output device configuration malformed
brailleplot_print_on_default=Create print job
brailleplot_textdump=Dump Textfile
brailleplot_svgexport=Export SVG
no_output_generated=No data. No output generated.
brailleplot_print_message=Print job started on
brailleplot_svg_export_message=Exported svg file
brailleplot_text_dump_message=Exported text dump
brailleplot_printer_not_installed=Printer not found
brailleplot_no_printer_with_name=No printer with this name is installed on the system
brailleplot_check_config_printer_name=Please check the device name (printer.name) specified in the configuration
brailleplot_no_action=Not possible. No output action selected.
brailleplot_no_output_generated=No file or print job will be created.
brailleplot_please_select_action=Please select at least one output action.
```