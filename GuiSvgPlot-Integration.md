Since the application developed in this project is a command line tool, we want to integrate it into the existing GuiSvgPlot tool. For this purpose, we will work on a GuiSvgPlot project fork. There the brailleplot app will be presented as selectable output device, enabling the direct creation of braille diagrams via the GUI. Additionally to listing it as available output device, some extending changes to GuiSvgPlot are required. Here is an overview of the integration doals:

* list brailleplot as output device
* show brailleplot svg exporter output in preview
* ...

### Diagram creation in GuiSvgPlot

...