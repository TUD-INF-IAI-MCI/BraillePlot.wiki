# Software Design

## The pipeline

This chapter focuses on the functional and data flow of the `BraillePlot` command line application.

If you wish to embed `BraillePlot` into your own application/library, you can take a glimpse here, too, to get an idea of the required java package dependencies for your use cases.

![flow_chart](img/flow_chart.svg)

## Packages

This chapter focuses on the java sub-packages of `Braillplot` and their purpose in the application.

For detailed information, please consult the javadoc.  
Currently, the javadoc is not available online, you have to generate it by hand via `gradle javadoc` from the project root directory.

|Package|Dependencies|Purpose|
|---|---|---|
|brailleparser|configparser|Manages the parsing of braille tables required for the translation from Braille characters to their respective ascii representation expected by the embosser.|
|commandline|-|Manages the parsing of the command line parameters (`String[] args`). Parameters can be added statically in `SettingType.java` and `CommandLineParser.java`. For querying the values of parameters on runtime, use `Settings.java`|
|configparser|-|Manages the parsing of configuration files for printer, format and repesentation. See [Properties](EndUserDocumentation#properties) for usage details.|
|csvparser|datacontainers, point|Manages the parsing of input data from CSV files. Produces astract data structures from the `datacontainer` package.|
|datacontainers|-|Contains interfaces and their reference implementations for intermediate input data representation.|
|diagrams|datacontainer|Contains classes, that implement the `Renderable` interface from the `rendering package`. These classes are supposed to model real world diagrams. They hold a reference to the input data in form of a `datacontainer` object.|
|layout|configparser, printabledata|Contains classes required for the layout of data that is supposed to be embossed. Combines the raw data in form of a `printabledata` references with positioning information (margins, dot diameters...). Also contains the helper class `Rectangle` which is widely used in the `rendering` package to form a easy box layout model.|
|point|-|Helper classes that model a point. Currently contains interfaces and classes for two-dimensional points which may contain a value.|
|printabledata|point, configurationparser (can be removed, logic is now in layout)|Contains interfaces and their implementations for the abstract data representation of embossable documents. Currently, there are container specialized for the `text` and `graphics` mode: `MatrixData`, and for the `floating dot` mode: `FloatingPointData` (see [Modes of operation](Conceptual-Design#modes-of-operation) for details on the different modes).
|printerbackend|printabledata, brailleparser, point, configparser|Manages the actual printing/embossing process. Determines the correct operation mode (see [Modes of operation](Conceptual-Design#modes-of-operation)), and creates a printjob/binary dump of the constructed document.|
|rendering|datacontainer, layout, printabledata, point, diagrams, brailleparser|Home of the main logic for the actual diagram creation. Combines layout information from the configuration files with the input data in form of `datacontainers` in order to create `printabledata` objects.|
|svgexporter|printabledata, layout, point|Creates SVG files which emulate the final embossed documents. Uses the layout information from the configuration files to match the same margins, distances etc. as the embosser would create. Reads the data from `printabledata` objects.|
|util|-|Contains static helper classes for various occasions.|

Note: Dependencies to the `util` package are not listed here.

## Configuration System

### Requirements

An important goal of our project is to create not only a specialized solution for the given tasks, but to create a software which is extendable and flexible. We don't want to have all the various parameters that influence the diagram generation being coded into the source. Instead it is required to have a central location for all kinds of settings regarding the abilities of the used printer, the format to print on and the way how different aspects of data should be represented.

One of my tasks was to design a software feature handling these configurations. I compared four different data structures that could be used to hold such information:

- JSON
- XML
- Java Property Files
- INI Files

Criteria that should be considered when comparing the alternatives are:
- readability for users without technical background
- ease of implementing the parsing
- structural abilities of the format

A problem with using JSON and XML is that they are probably not very readable for all users and that the syntax can easily be broken unintentionally, making the configuration file not parseable if broken. The INI format is a windows specific format with very easy structure, leading to good readability, but ther is no native support for it in Java, which would require the use of a third party library. Java Property Files however can be used to create a similar simple structure with good readability, while also being natively supported in Java. (`java.util.Properties`). For this reason, it was decided to use this format.

The configuration parameters in the Java Property Files will be structured in a tree-like fashion of dot separated different namespaces. The root namespaces are:

- printer: Configuration parameters regarding the used printing device, its abilities and communication
- format: Configuration parameters regarding the page format and layout.
- representation: Configuration parameters regarding the behaviour of algorithms that generate a representation of input data.

[See here for hierarchy and list of properties.](https://github.com/TUD-INF-IAI-MCI/BraillePlot/wiki/EndUserDocumentation#configuration-files)

Another requirement was to design the configuration in a way that makes it possible to cascade different configuration files and to include configuration files into each other.

The cascading of configuration files can be used to supply a default configuration that is delivered with the finished software, but still allowing the user to alter a subset of the parameters. The include function allows the definition of a set of standard formats in a separate file and use them in multiple configurations. (e.g. for different printing devices)

### Architecture

Altough it was decided to use Java Property Files, the feature is designed to be extendable by implementing other kinds of configuration parsers for different data structures by extending the abstract classes and implementing the interfaces a fully functional configuration parser is comprised of.

The following diagrams describe the design of the parser and the internal representation of the configuration.
![ConfigParser.svg](/uploads/940192ab5f998357863e892d02408db6/ConfigParser.svg)

The class `Configurable` is the abstract superclass for everything that can be associated with user-defineable parameters. In our case these concrete configurable classes are `Printer`, `Representation` and `Format`. If new namespaces are required, for example in the case of an extension done to the software, they can be implemented by extending `Configurable`.

![ConfigRepresentation.svg](/uploads/7d6c9656c00d4b0c75f602c79ce6de5b/ConfigRepresentation.svg)

The cascading feature is implemented by `Configurable`'s fallback member and internal querying behaviour.

The `Validator` interface is used to make sure that:

1. Every paramter specified in the config is well-defined
2. All required parameters are defined

Currently you'll find one concrete implementation of the Validator, which is called `JavaPropertiesConfigurationValidator`.
Valid parameters can be defined in the classes constructor in the following way:

```
        // Definition of type checker predicates
        Predicate<String> requireEmpty = String::isEmpty;
        Predicate<String> requireNotEmpty = requireEmpty.negate();
        Predicate<String> requireInteger = JavaPropertiesConfigurationValidator::checkIfInteger;
        Predicate<String> requireNonZero = JavaPropertiesConfigurationValidator::checkIfNonZero;
        Predicate<String> requireDouble = JavaPropertiesConfigurationValidator::checkIfDouble;
        Predicate<String> requireBoolean = JavaPropertiesConfigurationValidator::checkIfBoolean;
        Predicate<String> requirePositive = JavaPropertiesConfigurationValidator::checkIfPositive;

        // Definition of valid printer properties
        definePrinterProperty("name", requireNotEmpty);
        definePrinterProperty("mode", requireNotEmpty);
        definePrinterProperty("brailletable", requireNotEmpty, false);  // checked in interpretation
        definePrinterProperty("semantictable", requireNotEmpty, false); // before predicate validation
        definePrinterProperty("floatingDot.support", requireBoolean);
        definePrinterProperty("floatingDot.resolution", requireDouble.and(requirePositive), false);
        definePrinterProperty("constraint.top", requireDouble.and(requirePositive));
        // ...

        // Definition of valid format properties
        defineFormatProperty("page.width", requireInteger.and(requirePositive));
        defineFormatProperty("page.height", requireInteger.and(requirePositive));
        defineFormatProperty("margin.top", requireInteger.and(requirePositive));
        // ...

        // Definition of valid representation properties
        defineRepresentationProperty("general.nonexistentDataText", requireNotEmpty);
        defineRepresentationProperty("general.maxTitleHeight", requireInteger.and(requirePositive).and(requireNonZero));
        defineRepresentationProperty("rasterize.barChart.maxBarThickness", requireInteger.and(requirePositive));
        // ...
```

Whenever a new feature is added to the software it can define its configurable parameters at this central location. The value is validated with a predicate function. There is a standard set of predicates currently available, but if a new one is required it also can simply be added to the Validator class.

The Configurable objects are created on program startup from the default and the user-defined config file. The parameters themselves can then be queried from any Configurable at any point in the program flow. For example, an algorithm generating a bar chart by rasterizing it onto a grid might be doing the following:

```
        // ...
        mMaxBarThicknessCells = canvas.getRepresentation().getProperty("rasterize.barChart.maxBarThickness").toInt();
        mMinBarThicknessCells = canvas.getRepresentation().getProperty("rasterize.barChart.minBarThickness").toInt();

        mTitlePaddingCells = canvas.getRepresentation().getProperty("rasterize.barChart.padding.title").toInt();
        mCaptionPaddingCells = canvas.getRepresentation().getProperty("rasterize.barChart.padding.caption").toInt();
        nonexistentDataText = canvas.getRepresentation().getProperty("general.nonexistentDataText").toString();
        // ...
```

As can be seen, the Configurable features methods to convert the internal value to the required data type. The caller has the responsibility to choose a data type that fits the valid value range of the property.

Here is a sequence diagram showing the typical way the configuration is parsed and queried:

![config_parser_example_sequence.svg](/uploads/03853fd6fdab09d0623d0f8a1588f92f/config_parser_example_sequence.svg)

The finished configuration parsing system can be found in the package `de.tudresden.inf.mci.brailleplot.configparser`

## Layout and Box Model

For the generation of a printable representation of anything, a model of the medium that is printed on is essential. While the package `brailleplot.printabledata` contains a model of data that can be sent to an embosser, it does so in a raw form, lacking information about the structure of the print medium (e.g. raster layout, multiple pages) and context information (printer, settings and similar).

### Canvas

Therefore the task was to create a wrapper holding raw data representations while also supplying this additional information. This wrapper is called the Canvas. Since different modes of embosser operation require different data structures, there is an abstract superclass called `AbstractCanvas` that manages abstract `PrintableData`. Every mode of operation can be associated with a refinement of the `PrintableData` interface. For the normal text mode - where the printer expects us to send ASCII formatted code representing a braille text - the `brailleplot.printabledata` package offers the `MatrixData`, where every row and column of dots in the available braille grid is stored inside a matrix-like structure.

For this mode we implemented the `RasterCanvas`, which is a canvas that is specialized to manage multiple `MatrixData` instances. One for each page.

The RasterCanvas offers the following context info:
* braille cell width and height (e.g. 6-dot or 8-dot braille)
* braille raster layout (distances between dots, characters, lines)
* representation of the printable area (hardware limits, margins)
* access to Configurables: Printer, Representation, Format

Basic print data management functionalities:
* creating new pages (`MatrixData` instances)
* iterating existing pages

And help functionalities:
* quantifying continuous positions onto the represented raster

### Layout with rectangles

To offer an easy and standardized way to create a layout on a given area, we implemented the `Rectangle` class. A rectangle can represent different types of areas. For example, it can represent a page area with lengths measured in mm, but it can also represent a raster comprised of discrete braille cells or single dots.

In any case however, it can guide the process of dividing a given area into subareas or moving them around - essential parts of creating a layout - by offering the following functionalities which were implemented:

* getting and setting rectangle features (x, y, right, bottom, width, height)
* translating a rectangle along x and y
* scaling a rectangle by factors for x and y
* creating a rectangle by copying a whole rectangle
* creating a rectangle by removing or copying a fraction with defined length from one side of another rectangle
* creating a rectangle by intersecting two rectangles

### Calculation of printable area

An important use of the rectangle layout system is the calculation and representation of the available area for printing. This depends on a number of factors: The size of the used paper sheet, indentations or size limits due to the printer hardware and user-defined margins.

All of these factors are described in the configuration files and are available at the program runtime. But it would be complicated and unnecessary to let every implementation which generates output for the printer, keep track of all that information. That's why the canvas uses a model of different rectangle "boxes" to calculate the available printing area.

These boxes, which are represented with their sizes in millimetres by rectangles are:
* *page box*, which represents a full paper sheet of the defined format
* *margin box*, which represents the area inside user-defined margins (from the page edges)
* *constraint box*, which represents identations and maximum size limits due to device hardware or configuration
* *printable box*, which represents the remaining available area

First, the page box is created at position (0, 0) from the defined format size. The user-defined margins are removed from the page box to create the margin box. Then, the constraint box and margin box are translated such that the constraint boxes upper left corner is at (0, 0), being the new reference. In the last step, the printable box is created by intersecting the margin box and the constraint box.

The `RasterCanvas` will need to do an additional step, which is dividing the *printable box* which describes an area in millimetres into an integer amount of discrete braille cells, creating the *raster box*.

Now every implementation inside brailleplot that generates a tactile output can query the canvas for the *printable box* or *raster box* and as long as it only creates output inside these areas, it can be assured to not violate any limitations and meet all format requirements.

The layout system can be found in the package `brailleplot.package`.

## Rendering System

Before we could tackle the task of implementing an algorithm that would create bar charts on a braille raster, we first had to consider how the general rendering system could be set up. The term *rendering* is used as it does include different ways of generating printable output. Looking back on the typical modes of operation, we have already seen the `RasterCanvas` for outputs in text mode, meaning that only a grid of dots in braille cells is available as output medium. Another type of canvas is the `PlotCanvas`, for outputs in floating dot mode, meaning that the embossing device expects a set of points with specified coordinates, with a much higher localization precision.

In the rendering process, you'll find the same distinction between different modes of operation. That is why we designed and implemented a complete rasterizer structure, which is essentially a system creating tactile output by operating on a `RasterCanvas` while there is also a stongly separated plotter structure, which essentially is a parallel structure to the rasterizer system, but optimized to work on a `PlotCanvas`. So whenever the word rendering is used, it means rasterizing on a discrete braille grid, or plotting on a continous coordinate system.

The rendering system is required to handle these different modes.

All representations of anything that can be rendered in a tactile way is grouped by the `Renderable` interface. It has no function, it is only used to mark a class as being able to be rendered.

To create a simple interface for the rendering process, the class `MasterRenderer` was implemented. It acts like a facade to the internal rasterizing and plotting system. It is created with context information from the Configurables:

`renderer = new MasterRenderer(printer, representation, format)`

and offers methods to start rendering jobs:

```
RasterCanvas rc = renderer.rasterizer(renderableObject);
PlotCanvas pc = renderer.plot(renderableObject);
```

It is important to mention that we did only implement the functionality for the rasterizing. The parallel plotting structure was added later.

The following description is meant to help understanding what is happening when the `rasterize()` method is called: 

1. Internally the MasterRenderer will create a compatible `RasterCanvas` from the supplied context information. Compatible means that the size of the canvas is conform to the available printing area and that the raster it represents is equal to the currently configured pin raster of the embossing device. This of course relies on the correct information in the config file.
2. It will then pass the renderable object and the created canvas to the currently selected `RenderingBase`. The `RenderingBase` contains a map of different renderable types and the corresponding algorithm to invoke. The MasterRenderer follows a strategy pattern, so the `RenderingBase` can be switched at runtime, allowing to apply a completely different set of algorithms if needed.
3. The `RenderingBase` will call the concrete algorithm, supplying it with the `Renderable` and the `RasterCanvas`. The algorithm creates a representation of the given renderable object on the canvas and returns.
4. The MasterRenderer passes the canvas object now containing the finished tactile result back to the caller.

Also take a look at the sequence diagram displayed in the next section for a description of the steps that are taken when the MasterRenderer is being set up and a rasterizer job is started.

### Rasterizer

The algorithms that rasterize a specific renderable object onto a RasterCanvas are implementations of the generic functional interface `Rasterizer<T extends Renderable>`. It is consisting of one method:

`rasterizer(T, RasterCanvas)`

However it is also supplying default functionality for very basic operations:
* filling an area
* drawing vertical and horizontal lines (solid and dashed possible)
* drawing rectangles

The following image depicts a class diagram giving an overview for the design of the rasterizer system as part of the rendering:

![rendering_basic.svg](uploads/c37a67538cdfa24942301508418c02f3/rendering_basic.svg)

As you can see, there are concrete implementations called `FunctionalRenderingBase` and `FunctionalRasterizer`. The `FunctionalRasterizer` implementation uses a functional approach that makes it possible to not only define a rasterizer as a class implementing ther `Rasterizer` interface. It is also possible to bind a method reference or a anonymous function (lambda) to it. Same applies for the plotting structure where it would be possible to have a `FunctionalPlotter`. The `FunctionalRenderingBase` then is a collection of `FunctionalRasterizer`s and `FunctionalPlotter`s.

This second class diagram shows a more detailed view of the rasterizer system. You can see that there are many implementations of concrete rasterizer algorithms for different types of renderable objects:

![rendering_detail.svg](uploads/a5c9fa84a7de13a68d7c2d4d65dd0941/rendering_detail.svg)

The following sequence diagram shows the typical sequence of steps that are gone through by the application when setting up the MasterRenderer and starting a rasterizer job:

![rendering_sequence](/uploads/3de6d145d3e80f728ef5abb44486f803/rendering_sequence.png)

### Simple Example and Extendability Showcase: An Image Rasterizer

Finally, we want to give an example of a real rasterizer implementation. One reason for this is to give a simple example on how one can implement a new rasterizer, the second reason is to showcase the extendability of the system. The brailleplot application is originally meant to create tactile representations of diagrams. But the presented rendering system is not in any way constricted to this use case.

That's why in the following example, a (relatively low-effort) rasterizer will be implemented, that is able to create tactile representations from bitmap graphics:

```
package de.tudresden.inf.mci.brailleplot.rendering;

import de.tudresden.inf.mci.brailleplot.layout.RasterCanvas;
import de.tudresden.inf.mci.brailleplot.layout.Rectangle;
import de.tudresden.inf.mci.brailleplot.printabledata.MatrixData;
import java.awt.image.BufferedImage;
import static java.lang.Math.min;
import static java.lang.Math.round;

public class ImageRasterizer implements Rasterizer<Image> {
```

Each rasterizer is the implementation of the Rasterizer interface. To create a rasterizer, implement the `Rasterizer` interface by overriding the rasterize method. Since `Rasterizer` is a functional interface, it is technically also possible to implement a rasterizer as a method independent from a class, as long as it takes a renderable and a canvas as parameters.

```
    // Switches
    private boolean mPreventOverStretch;
    private boolean mPreserveAspectRatio;
    private boolean mQuantifiedPositions;
    private int mLowThreshold;

    /**
     * Constructor. Creates a new {@link Rasterizer} for instances of {@link Image}.
     * @param preventOverStretch In case that the given images resolution is smaller than the grid on at least one
     *                           dimension this flag prevents it to be 'stretched' on the output, leading to 'cuts' in
     *                           former solid lines.
     * @param preserveAspectRatio  This flag will cause the rasterizer to select the smaller of both scaling ratios for
     *                             both dimensions to keep aspect ratio the same in the output.
     * @param useQuantifiedPositions Algorithm selection flag:
     *                               If set to true, output dot positions will be quantified.
     *                               If set to false, simple linear mapping will be applied instead.
     * @param threshold Gray scale threshold which determines whether a pixel in the original image sets a dot in the output.
     */
    public ImageRasterizer(
            final boolean preventOverStretch,
            final boolean preserveAspectRatio,
            final boolean useQuantifiedPositions,
            final int threshold) {
        mPreventOverStretch = preventOverStretch;
        mPreserveAspectRatio = preserveAspectRatio;
        mQuantifiedPositions = useQuantifiedPositions;
        mLowThreshold = threshold;
    }
```

Each rasterizer essentially works by taking an instance of a Renderable (in this case Image) and then creating a graphical representation of the object on the raster canvas.

In this example a raster image will be rasterized onto the canvas by two selectable methods:
* linear mapping
* quantified positions

Both methods are similar, since the given image is already represented on a raster, which means that the basic question is just how to map from one raster to the other. This is were the methods differ. Another question is when to set a dot, which in this example is done by a simple threshold for the brightness value of each pixel. A more sophisticated implementation could utilize an edge finding algorithm.

```
    public void rasterize(final Image imgData, final RasterCanvas canvas) {

        // First, a readable representation of the is retrieved.
        BufferedImage imgBuf = imgData.getBufferedImage();

        // Then the selected method is applied.
        // Implementing the rasterizer as class comes in handy. Subtasks can be splitted into help
        // methods and different modular rasterizers can be reused by calling them inside the rasterize method.
        if (mQuantifiedPositions) {
            quantifiedPositionMapping(imgBuf, canvas);
        } else {
            linearMapping(imgBuf, canvas);
        }
    }

    private void linearMapping(final BufferedImage imgBuf, final RasterCanvas canvas) {

        MatrixData<Boolean> data = canvas.getNewPage();
```
A canvas is basically a wrapper for multiple representations of printable data, each representing a page. These representations can be acquired by either requesting the current page or creating a new page.
The raster canvas delivers meta information about the underlying format and raster geometry. A vital information are the cell- and dot-rectangle of the canvas. Every rasterizer should take care of at least these rectangles which represent the portion of the raster that the rasterizer is expected to work on.
```
        Rectangle availableArea = canvas.getDotRectangle();
```
A rasterizer trying to set values outside of the dot rectangle will cause an exception. Other information about the grid (spacing of cells and dots, ...) is available but must not always be regarded, depending on the use case.
```
        // Calculate the ratios between original image and target raster. (resolution 'shrink' factor)
        double hRatio =  (availableArea.getWidth() - 1) / imgBuf.getWidth();
        double vRatio = (availableArea.getHeight() - 1) / imgBuf.getHeight();

        if (mPreventOverStretch) {
            // In case that the given images resolution is smaller than the grid on at least one dimension
            // this prevents it to be 'stretched' on the output, leading to 'cuts' in former solid lines.
            // The maximum ratio is 1 for the linear mapping, meaning that the pixel position would be the
            // exact dot position in the output.
            // A ratio smaller than 1 would mean that some pixels will be mapped to the same dot to fit the output,
            // but without any regard to the spacing between the single dots.
            hRatio = min(hRatio, 1);
            vRatio = min(hRatio, 1);
        }
        if (mPreserveAspectRatio) {
            // This selects the smaller of both ratios for both dimensions to keep aspect ratio the same in the output.
            hRatio = min(hRatio, vRatio);
            vRatio = min(vRatio, vRatio);
        }

```
Linear Mapping: The pixel position of the original image is linearly mapped to the dot position. This can lead to distortions because the original pixel raster is equidistant, but the output raster does not have to be equidistant.
```
        // Scan through each pixel of the original image
        for (int x = 0; x < imgBuf.getWidth(); x++) {
            // Convert from original pixel x-position to braille dot x-position.
            // Linear mapping: The conversion happens disregarding the grid spacing (dot and cell distances)
            int column = (int) round(hRatio * (x + 1));
            for (int y = 0; y < imgBuf.getHeight(); y++) {
                // Convert from original pixel y-position to braille dot x-position.
                int row = (int) round(vRatio * (y + 1));
                // Calculate gray scale value and compare against threshold.
                int value = toGrayScaleValue(imgBuf.getRGB(x, y));
                if (value <= mLowThreshold) {
                    data.setValue(row, column, true);
                }
            }
        }
    }

    private void quantifiedPositionMapping(final BufferedImage imgBuf, final RasterCanvas canvas) {
        // ... please take a look at the brailleplot source code and the explanations there 
        //     for the implementation of this alternative method ...
    }

    private int toGrayScaleValue(final int rgb) {
        final int colorChannels = 3;
        final int bitsPerChannel = 8;
        final int byteMask = 0xff;
        int r = (rgb >> 2 * bitsPerChannel) & byteMask;
        int g = (rgb >> bitsPerChannel) & byteMask;
        int b = (rgb) & byteMask;
        return ((r + g + b) / colorChannels);
    }
}
```

Here is an example of an example input image and the generated tactile output on an A4 page. The brightness threshold was set to 80 for this example, preventOverStretch and preserveAspectRatio were activated.

![test](/uploads/c15b2e0e1319cc0c5792085210a3f4fa/test.png)
![result](/uploads/72a0e702c7efcdf3bf546308109ba9c4/result.PNG)

The rendering system can be found in the package `brailleplot.rendering`.