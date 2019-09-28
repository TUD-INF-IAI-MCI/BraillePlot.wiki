# Conceptual Design

## General considerations

A lot of research has been done on tactile graphics and the subcategory tactile diagrams.

The main idea behind this projects concept is the translation of diagrams into a format that is printable on a braille embosser, from now on called braille diagrams in contrast to other forms of 'tactile diagrams' which are meant to be printed on a tactile printer.

Similar projects have already been done but most focus on the braille based representation of graphics in a way equivalent to ASCII art and there is not nearly as much information about the criteria for 'good' braille diagrams, as there is for tactile diagrams. So the simplest approach seems to be taking the existing guidelines regarding the creation of tactile diagrams and applying them on braille diagrams. Before this can be done, the main differences between regular tactile printing and braille embossing have to be identified.

Main differences
----------------

The usage of braille embossers instead of tactile printers introduces some differences that have an impact on the design of diagrams (and graphics in general), some depending on the embossers abilities:

* reduced resolution
* no equidistant grid
* no different intensity levels
* smaller print area

The main consequences are:

* lower information density (e.g. fewer diagram elements)
* fewer styling options (textures, line-thickness, ...)
* less overall space

Known guidelines
----------------

The following papers and guidelines have been taken into account for this concept:

- Engel, C. Kriterien zur Erstellung taktiler Diagramme und Diagrammbeschreibungen. [online] Available at: https://tu-dresden.de/ing/informatik/ai/mci/forschung/forschungsgebiete/mosaik-zugaengliche-grafiken-fuer-und-von-blinden-nutzern [Accessed 16.05.2019].
- Prescher, D. and Bornschein, J. (2016). Richtlinien zur Umsetzung taktiler Grafiken. [online] Available at: http://www.qucosa.de/fileadmin/data/qucosa/documents/19616/PDF_A_1b_Richtlinien_TaktileGrafiken_accessible.pdf [Accessed 17.05.2019].

A complete list of criteria for tactile diagrams that are partially derived from general criteria regarding tactile graphics is given in 'Kriterien zur Erstellung taktiler Diagramme und Diagrammbeschreibungen.'. (Engel, C.) In the following, the given definitions from this list are applied under the previously identified differences when using braille embossing instead of tactile printing. Most guidelines can be directly applied to our use case, but there are some specific particularities.

The dot spacing has an impact on the maximum resolution, thicknesses and lengths. For the following list, the 6-dot braille ANSI standard ('American National Standard: Accessible and Usable Buildings and Facilities: 2003: Standard and Commentary. ICC/ANSI A117.1-2003. P151-163.', https://codes.iccsafe.org/content/ICCA117_12003/chapter-7-communication-elements-and-features#ICCA117.1_2003_Ch07_Sec703) is assumed, but on an equidistant grid. This means that between all neighboring dots a vertical and horizontal distance of 2.5mm from center to center is assumed. Dots have a diameter of 1.5mm. There are no additional distances between symbols and lines.

| Element | Description | Braille particularities |
| ------- | ----------- | ----------------------- |
| **Title** |       in braille, containing diagram type
||                  top-left horizontal alignment
||                  maximum of 2 lines
| **Axis** |        'continuous' lines | no real continuous line possible
||                  requirement for tactile diagrams is minimum thickness of 1 mm | such small resolutions are not possible with braille. Instead, use thickness of 1 dot (1.5mm)
||                  axis name (possibly including unit) in braille
||                  value range divided by tickmarks, values in braille
| **Legend** |      on separate sheet | depiction on same sheet mostly impossible because of lack of space
||                  repeat diagram title for association
||                  label as legend
||                  legend symbols left aligned, right-hand captions
||                  minimum symbol size: 25mm height x 12.5mm width | corresponds to 10 x 5 dots.
||                  symbol group order: area-textures, line-styles, point-symbols, alphabetic keys, numeric keys
||                  order inside groups corresponding to occurence in reading direction
||                  symbols on equivalent scale on both sheets
| **Gridlines** |   only if necessary for context, with recommended grid size of 20mm | corresponds to 8 dots
||                  lower resolution than axis tickmarks possible
||                  clearly distinguishable from other diagram contents | problem: few line-styles available, consider 'negative' lines
||                  grid should be explained in legend
| **Captions** |    no other captions in diagram area beside from: title, axis names, axis values
||                  braille always horizontally aligned    
| **Annotations** | describe context, remarks and adaptions of the diagram | same space problem as with legend, consider placing annotations on separate sheet or maybe on legend sheet if possible.


Design options
--------------

Depictions of tactile structures on a braille grid in this chapter were generated using a software called 'QuickTac' by Duxbury Systems.

### Line styles

The following example shows simple different line styles that are realized with dots on an equidistant grid. The lines differ in thickness from 1 to 3 dots (1.5mm - 6.5mm) and each thickness is depicted as solid, dotted and dashed variant.

![Braille line styles](uploads/f22274242c542a19e6f52956e8c1c10d/lines.PNG)

Taking the low resolution of the grid into account, it becomes clear, that thicker lines become impracticable very soon. For a thickness of 3 dots, a single line dash already has a length of 1.4 centimetres in this example and the line consumes a lot of space. For our specific use case, styling options for lines of the smallest thickness (1 dot) are interesting, for example by using them in an axis aligned texture.

### Textures

A set of basic recommended textures for tactile graphics (Prescher, D. and Bornschein, J., 2016) has been applied to the dot grid in the example below, by filling a 10 by 10 square (2.4cm sidelength) with the respective texture. The exact pattern spacings had to be manipulated partially, because of the lower resolution. From left to right, the depicted textures in the upper row are called 'full_pattern', 'horizontal_line', 'vertical_line', 'diagonal_line1' and 'diagonal_line2'. The lower row shows the textures 'dashed_lines', 'grid_pattern', 'dotted_pattern', 'stair_pattern' and an empty box for comparison.

![Braille textures](uploads/34f08c85d60fec2ab8717b1fb0252106/textures.PNG)

The original purpose of the textures - to create distinguishable areas on a tactile graphic - is of course relevant for this specific use case, but it has to be extended further. Since it is hard to add reqular gridlines to a braille diagram, the texture should also be suitable to give an implicit scale, so that the dimensions of a tactile object can also be determined if the object is far from the nearest axis. (For example in a bar chart.)

For this purpose, a texture needs to include a distinguishable consistent component, that is orthogonal to the coordinate systems axis and can be aligned with the axis units. For this reason, the full_pattern (no distinguishable components inside), the diagonal_line textures (not orthogonal) as well as the stair_pattern (orthogonal but not consistent) aren't suited.

The remaining textures are the 'dotted_pattern', 'dashed_lines', 'horizontal_line' or rather 'vertical_line' - depending on the orientation of the measured dimension - as well as the 'grid_pattern' which is 90 degree rotationally symmetric and can 'measure' both dimensions at once, since it is essentially a regular grid line.

State of the Braille Embosser Art
---------------------------------

### Embossers

There are different manufacturers and available models in the market of end user embosser devices. Each embosser devices comes with its own set of features depending on the manufacturer and model. In the course of our project, we had access to the models "Index Everest-D V4" and "Index Basic-D", both from the manufacturer "Index Braille". The newer model (Everest-D V4), offered three general modes of operation, which we used as a reference for typically distinguishable modes of output creation by a commercial embosser device.

### Modes of operation

##### Text Mode

The text mode is the most basic and least powerful way to operate an embosser. It is however the only mode that can be safely assumed to be supported by every braille embosser and therefor of great importance for the design of concrete diagram prototypes.

Text mode operation of a braille embosser is typically done by sending an ASCII formatted string of characters in the form of a raw byte array to the printer although there can be exceptions for some specific models. By sending a basic text, consisting exclusively from printable characters, the text will be embossed with the embossers current or default settings. Each ASCII character is transformed into a braille character based on a mapping table.

Typically the embosser settings can be adjusted directly via this text interface by sending a specific control sequence. The available settings are depending on the embosser model, but characteristic settings are:
- vertical margins
- binding size
- character distance
- line distance

Models with even more sophisticated control sequences allow to change the context of the input interpretation by entering a different operational mode.

##### Graphics Mode

This mode is based on a predefined bitmap like equidistant grid. Research suggests that this mode is supported by a multitude of embossers, even older and lower-range price segment models.

This mode of operation is typically entered by sending the respective control sequence to the text interface. The context of the input interpretation is then switched and a 'monochrome' raster image can be sent in the form of a byte stream where each byte encodes eight consecutive dots although there can be exceptions for some specific models.

Further settings like the grid spacing can be enabled for this mode.

##### Floating Dot Mode

The floating dot mode works by defining single dots inside a two-dimensional cartesian coordinate system. While in the graphics mode the sent input respresents the states of dots with predefined positions, in this mode the input represents the positions of dots with a predefined state (active). Dot positions in this mode are basically not bound to any grid at all, aside from the minimum technical resolution of the embossing hardware, which for example is around 50 micrometers for the Index Everest-D V4.

Similar to the graphics mode, this mode is also entered by sending a specific control sequence. The input must be an ASCII formatted list of points in the coordinate system although there can be exceptions for some specific models. Again, further special settings can be applied.

### Consequences

The existence of different operational modes deeply impacts the design of concepts and software in this project. It means, that there is no way to build a single concept or a single implementation that will give optimal results on every embosser. It is however possible to design a single basic concept and implementation that may not be giving optimal results, but will be working on every embosser. By keeping an extendable software design, better results can be achieved on specific models by futher specialization. This principle of an generalized extendable approach should be a guideline for the whole conceptual design and software design.

Concept prototypes
------------------

In this chapter a general approach towards concrete prototypes of braille-embossable diagrams is used. The basic elements that are relevant for the prototype designs are the previously derived guidelines, known line styles and textures and of course the three identified printing modes.

By recapitulating the three modes and considering the respective implications on the possible representations, it becomes very clear that different concepts are required for different modes of operation.

The following prototypes are designed under the criteria from the previous list. A standard A4 sheet (297mm x 210mm) with a 10mm margin from all sides is assumed as available area for the diagram and the same for the legend. This leaves an area of 110 dots x 76 dots per sheet.

### General template

Since this work is about creating a software which is able to display a variety of diagrams via braille embossing and it is required to be extendable, a general approach to the conversion of diagram data in some form into a printable text output - such that it can be directly sent to an embosser - is needed.

This requires a well-defined pipeline describing in which formats data will enter the system, which steps of processing it will undergo and in which formats it can be exported.
In the wiki page [Software Design](Software-Design) an overview on this pipeline is given.

To keep this chapter purely about the conceptual part, a short analysis will be done to differentiate the various elements of the braille diagrams and in which group each element belongs: shared reusable elements or diagram type specific ones. It is also important to keep in mind that while this text will only deal with the implementation of three diagram types - namely line diagram, bar chart and scatter plot - a main goal is to keep the software extendable for all sorts of diagrams.

A lot of known diagram types including their associated legends are potentially using the following elements indepent from the actual diagram type:
- Texts (e.g. for titles, captions, explanation texts)
- Textures (e.g. in bar charts, pie charts)
- Axes (e.g. in line diagrams, scatter plots)
- Legend

Other elements seem to be more specifc to the actual diagram type:
- Curves (line diagrams)
- Straight Lines (radar charts)
- Points (scatter plots)
- Circles (pie charts)
- Rectangles (box plots, bar charts)

This means that the reusable elements texts, axes and textures should be developed in their own concepts, such that the 'higher-level' concepts for specific diagram types can then include them in an efficient way.

## Bar Charts

A bar chart is a diagram, presenting comparable data in discrete categories in the form of rectangular bars, that have either their heights or lengths proportional to the represented values. Generally, it consists of two axis. A nominal axis, showing the compared categories and an interval scaled axis, representing the measured value.

Beside the bar direction which can either be *vertical or horizontal*, two more properties will be distinguished for further considerations. First the diagram orientation, which is either *landscape or portrait* and second the distinction of categories, which can either be done by *axis labels or distinct textures*.

### A uniform bar texture

For categories which are distinguished by an axis label there is no need for distinct textures. As seen before, the availability of different line styles is very limited because of a lower resolution compared to tactile printing, but still use of line styles can be made to create a uniform texture, that provide an implicit scale to determine the bar size even when the axis is far away.

The uniform texture is basically a simple line pattern, either horizontal or vertical depending on the axis rotation, with intermediate dotted lines. The following depiction shows an example bar with the normal 'vertical_line' texture on top of a bar with the modified texture.

![uniform_bar_texture](uploads/7dab95c50477937733885cfcc43dfebc/uniform_bar_texture.png)

The uniform texture can be applied as long as the spacing between the axis divisions (tickmarks) is an even number of (at least 4) dots. The texture is applied by aligning the solid lines with the tickmarks. In this way, the texture allows to distinguish between whole and half unit steps.

### First experiment for bar depiction

This example shows how the bars of a bar chart could be mapped onto a grid with low resolution:

![bar_charts_landscape](/uploads/83e5bf25d5ca07dc62efb835e3875727/bar_charts_landscape.png)

The given prototype shows part of bar chart with uniform textured horizontal bars on an A4 sheet in landscape orientation. Of course, many other chart arrangements with varying advantages and disadvantages are possible.

### Investiagtion of different chart arrangements

In the following, an exemplary comparison of different arrangements and their impact on the depcitable amount of information is given.

The arrangement of a bar chart depends on three relevant properties, while charts with vertically oriented bars are sometimes called line charts instead of bar charts. This will be ignored for the sake of simplicity:

```mermaid
graph TD;
  bar_chart-->orientation;
  bar_chart-->direction;
  bar_chart-->textures;
  orientation-->landscape;
  orientation-->portrait;
  direction-->vertical;
  direction-->horizontal;
  textures-->uniform;
  textures-->distinct;
```


Technically the maximum amount of categories with distinct textures is limited by the amount of available textures. This is problematic, because appropriate distinguishable textures are rare when dealing with such low resolution.
The width of bars with distinct texture is assumed to be 9 dots.
Bars with uniform texture are described by 4 braille characters; horizontal: 5 dots wide, 1 dot spacing; vertical: 13 dots wide, 1 dot spacing.
The axis units are 4 dots apart.
Since changes of the resolution change the values linearly, this empirically built table can be used to compare the different arrangements.

<table>
    <thead>
        <tr>
            <th colspan=3>Properties</th>
            <th colspan=2>Diagram area</th>
            <th colspan=2>Max. possible:</th>
        </tr>
        <tr>
            <th>Orientation</th>
            <th>Direction</th>
            <th>Textures</th>
            <th>width (dots)</th>
            <th>height (dots)</th>
            <th># Categories (Bars)</th>
            <th># Axis divisions</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td rowspan=4>landscape</td>
            <td rowspan=2>horizontal</td>
            <td>uniform</td>
            <td>93</td>
            <td>56</td>
            <td>9</td>
            <td>23</td>
        </tr>
        <tr>
            <td>distinct</td>
            <td>105</td>
            <td>56</td>
            <td>5</td>
            <td>26</td>
        </tr>
        <tr>
            <td rowspan=2>vertical</td>
            <td>uniform</td>
            <td>106</td>
            <td>54</td>
            <td>7</td>
            <td>13</td>
        </tr>
        <tr>
            <td>distinct</td>
            <td>106</td>
            <td>58</td>
            <td>10</td>
            <td>14</td>
        </tr>
        <tr>
            <td rowspan=4>portrait</td>
            <td rowspan=2>horizontal</td>
            <td>uniform</td>
            <td>59</td>
            <td>90</td>
            <td>14</td>
            <td>14</td>
        </tr>
        <tr>
            <td>distinct</td>
            <td>71</td>
            <td>90</td>
            <td>8</td>
            <td>17</td>
        </tr>
        <tr>
            <td rowspan=2>vertical</td>
            <td>uniform</td>
            <td>72</td>
            <td>88</td>
            <td>5</td>
            <td>22</td>
        </tr>
        <tr>
            <td>distinct</td>
            <td>72</td>
            <td>92</td>
            <td>7</td>
            <td>23</td>
        </tr>
    </tbody>
</table>

So the best arragement depends on a number of different factors:
* amount of depicted bars
* existence of different datasets
* desired value resolution

Since the goal of this analysis is to create a general concept, it should be able to not only cope with simple bar charts (i.e. single dataset) but also with complex charts featuring a comparison of multiple datasets. As it will become clear in the next sections discussion, this will require the use of bar textures.

When comparing the results in the table above, the layout of horizontal bars on a portrait format seems to deliver a good general tradeoff between the possible amount of bars and the value resolution. Because of this, the implementation will create horizontally oriented bars. The page orientation is actually not crucial for the implementation because of the way the rendering system is designed. This means that the same algorithm can be used to draw the given chart on any format, as long as some properties minimum limits are not violated. Different formats will simply result in different amounts of depictable bars and in different value ranges regarding resolution.

### Complex bar charts

When it comes to displaying multiple sets of data in a single bar chart, there is the possibility to group the bars into categories or to stack them. However, stacked bar charts will not be discussed further or implemented, since they tend not to be well known amongst visually impaired users. In a recent evaluation conducted with a wide heterogenous set of 48 participants, "most participants were unfamiliar with stacked bars (69%). [...] The meaning of stacked bar charts can be misunderstood. Participants reported high mental effort when analysing data in stacked bar charts." (Engel & Weber, 2019: 13)

### Bar width

The width of the generated bars is mostly dependend on the overall available space and the distance between bars. When using textured bars, wider bars are considered more readable for the majority of visually impaired users as shown by (Engel & Weber, 2019: 13). Any implementation creating a braille version bar chart should therefore choose the maximum possible bar width. Since some users may disagree and to prevent *very wide* bars, a user defined limit should still be possible to apply.

Engel & Weber (2019) also presented the importance of the bar distance for the chart readability. Because of this, the user should also be able to define the distances between groups of bars and bars inside a group.

# Software Design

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

A problem with using JSON and XML is that they are probably not very readable for all users and that the syntax can easily be broken unintentionally, making the configuration file not parseable if broken. The INI format is a windows specific format with very easy structure, leading to good readability, but ther is no native support for it in Java, which would require the use of a third party library. Java Property Files however can be used to same an equally simple structure with good readability while being natively supported in Java. (`java.util.Properties`). For this reason, it was decided to use this format.

The configuration parameters in the Java Property Files will be structured in a tree-like fashion of dot separated different namespaces. The root namespaces are:

- printer: Configuration parameters regarding the used printing device, its abilities and communication
- format: Configuration parameters regarding the page format and layout.
- representation: Configuration parameters regarding the behaviour of algorithms that generate a representation of input data.

```mermaid
graph TD;
  *root*-->printer;
  *root*-->representation;
  *root*-->format;
  printer-->name;
  printer-->mode;
  printer-->...;
  representation-->general;
  general-->maxTitleHeight;
  general-->.......;
  format-->A4;
  format-->B5;
  format-->....;
  A4-->page;
  page-->width;
  page-->height;
  A4-->.....;
  B5-->......;
```

The following table shows all parameters that can be set at the current state of the project.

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

Another requirement was to design the configuration in a way that makes it possible to cascade different configuration files and to include configuration files into each other.

The cascading of configuration files can be used to supply a default configuration that is delivered with the finished software, but still allowing the user to alter a subset of the parameters. The include function allows the definition of a set of standard formats in a separate file and use them in multiple configurations. (e.g. for different printing devices)

### Architecture

Altough it was decided to use Java Property Files, the feature is designed to be extendable by implementing other kinds of configuration parsers for different data structures by extending the abstract classes and implementing the interfaces a fully functional configuration parser is comprised of.

The following diagrams describe the design of the parser and the internal representation of the configuration.
![ConfigParser.svg](/uploads/940192ab5f998357863e892d02408db6/ConfigParser.svg)

The class `Configurable` is the abstract superclass for everything that can be associated with user-defineable parameters. In our case these concrete configurable classes are `Printer`, `Representation` and `Format`. If new namespaces are required, for example in the case of an extension done to the software, they can be implemented by extending `Configurable`.

![ConfigRepresentation.svg](/uploads/3913a0a5eab0a1dc2a5295f6adcf88ef/ConfigRepresentation.svg)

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

Therefore my task was to create a wrapper holding raw data representations while also supplying this additional information. This wrapper is called the Canvas. Since different modes of embosser operation require different data structures, there is an abstract superclass called `AbstractCanvas` that manages abstract `PrintableData`. Every mode of operation can be associated with a refinement of the `PrintableData` interface. For the normal text mode - where the printer expects us to send ASCII formatted code representing a braille text - the `brailleplot.printabledata` package offers the `MatrixData`, where every row and column of dots in the available braille grid is stored inside a matrix-like structure.

For this mode I implemented the `RasterCanvas`, which is a canvas that is specialized to manage multiple `MatrixData` instances. One for each page.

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

To offer an easy and standardized way to create a layout on a given area, I implemented the `Rectangle` class. A rectangle can represent different types of areas. For example, it can represent a page area with lengths measured in mm, but it can also represent a raster comprised of discrete braille cells or single dots.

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

Before I could tackle the task of implementing an algorithm that would create bar charts on a braille raster, I first had to consider how the general rendering system could be set up. The term *rendering* is used as it does include different ways of generating printable output. Looking back on the typical modes of operation, we have already seen the `RasterCanvas` for outputs in text mode, meaning that only a grid of dots in braille cells is available as output medium. Another type of canvas is the `PlotCanvas`, for outputs in floating dot mode, meaning that the embossing device expects a set of points with specified coordinates, with a much higher localization precision. The `PlotCanvas` however was not part of my task.

In the rendering process, you'll find the same distinction between different modes of operation. That is why we designed and implemented a complete rasterizer structure, which is essentially a system creating tactile output by operating on a `RasterCanvas` while there is also a stongly separated plotter structure, which essentially is a parallel structure to the rasterizer system, but optimized to work on a `PlotCanvas`. So whenever the word rendering is used, it means rasterizing on a discrete braille grid, or plotting on a continous coordinate system.

My task was to create a base for the rendering system, which is required to handle these different modes.

All representations of anything that can be rendered in a tactile way is grouped by the `Renderable` interface. It has no function, it is only used to mark a class as being able to be rendered.

To create a simple interface for the rendering process, the class `MasterRenderer` was implemented. It acts like a facade to the internal rasterizing and plotting system. It is created with context information from the Configurables:

`renderer = new MasterRenderer(printer, representation, format)`

and offers methods to start rendering jobs:

```
RasterCanvas rc = renderer.rasterizer(renderableObject);
PlotCanvas pc = renderer.plot(renderableObject);
```

It is important to mention that I did only implement the functionality for the rasterizing. The parallel plotting structure was added later.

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

Finally, I want to give an example of a real rasterizer implementation. One reason for this is to give a simple example on how one can implement a new rasterizer, the second reason is to showcase the extendability of the system. The brailleplot application is originally meant to create tactile representations of diagrams. But the presented rendering system is not in any way constricted to this use case.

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

# Generation of Braille Bar Charts

The core functionality of the brailleplot application is the generation of tactile diagrams that can be printed on standard braille embosser devices. My task was to design a solution applicable for the text mode for the specific diagram type of bar charts.

The solution consists of a rasterizer class called `BarChartRasterizer`. The code of the implementation is quite large, therefore I will describe the functionality here in an abstract way.

The rasterizer must comply with the rules known from the conceptual design. It also has to obey the user-defineable parameters specified in the configuration system.

The interface of the BarChartRasterizer is the following:

`BarChartRasterizer::rasterize(CategoricalBarChart, RasterCanvas)`

It is registered as the default rasterizing strategy for all rendereable objects of type `CategoricalBarChart` in the `MasterRenderer`s default rendering base.

Whenever it is invoked by the rendering system, it will read the parameters from the configurations namespace `representation.rasterize.barChart` and create the bar chart representation in three phases:

## Layout phase

This phase is basically used to divide the available area into smaller subareas for the different chart elements.

1. The canvas cellRectangle is queried.
2. The title height is calculated and cropped from the cellRectangle top. An Exception is thrown when it exceeds the maximum height.
3. The title padding is cropped from the cellRectangle top.
4. One line is cropped from the cellRectangle top for the y-axis caption.
5. One line is cropped from the cellRectangle bottom for the x-axis caption.
6. Two more lines are cropped from the cellRectangle bottom for the x-axis.
7. The required amount of columns for the bar group captions is cropped from the cellRectangle left.
8. The caption padding is cropped from the cellRectangle left.
9. One line is cropped from the cellRectangle left for the y-axis.
10. From the remaining rectangles width the amount of available distinguishable units is calculated and the value range of the chart is divided by the units and corrected to be of some useful ratio. This calculated unit size is the range between two axis tickmarks. The order of magnitude of the unit is factored out and stored for the legend.
11. From the remaining rectangles height and the total amount of bars and groups in the diagram data, the bar thickness is calculated: [How this is done, is described here.](Implementation#calculating-the-bar-thickness)

## Chart rasterizing phase

This phase is used to draw every element of the chart onto it's previously calculated area in the chart.

1. The title is rasterized with the `LibLouisBrailleTextRasterizer`
2. The y-axis and x-axis are rasterized with the `LinearMappingAxisRasterizer`
3. The bar groups are rasterized. This is done by successively alternating between **(a)** cropping the bar padding or group padding from the chart area cell rectangles top and drawing the bar borders with the rasterizer default functionality `Rasterizer.drawLine(...)` into the upper and lower ends of the padding and **(b)** cropping the calculated bar thickness from the chart area cell rectangles top and filling it with the n-th texture (n being the position of the data series inside the group), by calling the `TextureRasterizer` and writing the group cation to the left of the y-axis when in the middle of a group.

The length of the bar is calculated by dividing the the specified value in the dataset by the previously calculated unit size (the value range between two tickmarks). The spacing between tickmarks is known and constantly set to 4 dots on the braille grid. (i.e. 2 braille cells)

Whenever a group caption is written in the process, it is added to an explanation map (`Map<String, String>`), with the caption letter as symbol and the real name of the data category as description. In the same way, whenever a texture is encountered for the first time, it is added to another explanation map (`Map<Texture, String>`).

## Legend rasterizing phase

The last phase is used to create a legend for the chart. This is done with the `LegendRasterizer` which is specifically designed for this purpose. The textures, symbols and their descriptions come from the previously gathered explanation maps.

The following image shows an example of the generated tactile output for a bar chart with 3 categories of each 3 data series on a A4 portrait format. The output consists of two pages. The first (left) page depicts the bar chart, the second (right) page contains the legend.

![result](/uploads/3908923243a51e7a5b22db108561d359/result.PNG)

# Axis Rasterizer

I implemented a very simple rasterizer for axes in a class called `LinearMappingAxisRasterizer` and the according renderable class called `Axis`. It works on the dot positions of the braille grid, without caring about different distances between dots, characters or lines. The axis is essentially created by drawing a vertical or horizontal solid line inside a boundary rectangle around a given origin coordinate and drawing tickmarks of specified size with a given step width. The caller can pass a string list containing the tick labels. The axis rasterizer will start drawing the labels at the origin (sting list index = 0) with the `LibLouisBrailleTextRasterizer` and will then succesively try to draw the neighbouring labels. When there is not enough space for the text, the label will be skipped.

# Legend Rasterizer

I additionally implemented a simple solution for the creation of legends, in a class called `LegendRasterizer` and its according `Legend` renderable. It basically works by displaying the a title with a prefix "Legende: " and on the following lines it lists explanations  in columns that it is getting from explanation lists which are passed by the caller. The explanation lists can either be of type Map<String,String>, meaning that the first string is some kind of symbol and the second string is a description of that symbol, or of type Map<Texture,String> which is used to explain the meaning of textures.
Each explanation map also has its own headline which is displayed at the beginning of the line before the respective explanation list.

# Texture Rasterizer

For the purpose of filling the bars in grouped bar charts with distinct textures I implemented a specialized `TextureRasterizer`, the according `TexturedArea` renderable class and a container class called `Texture`. To increase the reusability of textures I added support for affine transformations, so that textures can be translated, sheared, scaled and rotated. An example for why this is useful is that textures can be declared in a single orientation (e.g. for vertical bars in a bar chart) and be also used for horizontal bars by simply applying a 90 degree rotation.

Textures represented by a `Texture` object are of generic value type T. For our use case, where we can only set a dot or we don't, the `TexturedArea` renderable ist working with `Texture<Boolean>` and holds the definitions of available standard textures. Textures can either be declared in code as two dimensional boolean arrays or loaded from an raster graphic image with the method `textureFromImage(final File imageFile)`.

# GuiSvgPlotIntegration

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