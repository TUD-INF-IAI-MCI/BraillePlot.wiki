# Bar Chart Rasterizer
_Kupper_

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
11. From the remaining rectangles height and the total amount of bars and groups in the diagram data, the bar thickness is calculated: [How this is done, is described here.](#calculating-bar-thickness-in-bar-chart-rasterizer)

## Chart rasterizing phase

This phase is used to draw every element of the chart onto it's previously calculated area in the chart.

1. The title is rasterized with the `LibLouisBrailleTextRasterizer`
2. The y-axis and x-axis are rasterized with the `LinearMappingAxisRasterizer`
3. The bar groups are rasterized. This is done by successively alternating between **(a)** cropping the bar padding or group padding from the chart area cell rectangles top and drawing the bar borders with the rasterizer default functionality `Rasterizer.drawLine(...)` into the upper and lower ends of the padding and **(b)** cropping the calculated bar thickness from the chart area cell rectangles top and filling it with the n-th texture (n being the position of the data series inside the group), by calling the `TextureRasterizer` and writing the group cation to the left of the y-axis when in the middle of a group.

The length of the bar is calculated by dividing the specified value in the dataset by the previously calculated unit size (the value range between two tickmarks). The spacing between tickmarks is known and constantly set to 4 dots on the braille grid. (i.e. 2 braille cells)

Whenever a group caption is written in the process, it is added to an explanation map (`Map<String, String>`), with the caption letter as symbol and the real name of the data category as description. In the same way, whenever a texture is encountered for the first time, it is added to another explanation map (`Map<Texture, String>`).

## Legend rasterizing phase

The last phase is used to create a legend for the chart. This is done with the `LegendRasterizer` which is specifically designed for this purpose. The textures, symbols and their descriptions come from the previously gathered explanation maps.

The following image shows an example of the generated tactile output for a bar chart with 3 categories of each 3 data series on a A4 portrait format. The output consists of two pages. The first (left) page depicts the bar chart, the second (right) page contains the legend.

![result](/uploads/3908923243a51e7a5b22db108561d359/result.PNG)

# Axis Rasterizer
_Kupper_

I implemented a very simple rasterizer for axes in a class called `LinearMappingAxisRasterizer` and the according renderable class called `Axis`. It works on the dot positions of the braille grid, without caring about different distances between dots, characters or lines. The axis is essentially created by drawing a vertical or horizontal solid line inside a boundary rectangle around a given origin coordinate and drawing tickmarks of specified size with a given step width. The caller can pass a string list containing the tick labels. The axis rasterizer will start drawing the labels at the origin (sting list index = 0) with the `LibLouisBrailleTextRasterizer` and will then succesively try to draw the neighbouring labels. When there is not enough space for the text, the label will be skipped.

# Legend Rasterizer
_Kupper_

I additionally implemented a simple solution for the creation of legends, in a class called `LegendRasterizer` and its according `Legend` renderable. It basically works by displaying the diagram title with a (user-defineable) legend prefix, e.g. "Legende: ", and on the following lines it lists explanations  in columns that it is getting from explanation lists which are passed by the caller. The explanation lists can either be of type Map<String,String>, meaning that the first string is some kind of symbol and the second string is a description of that symbol, or of type Map<Texture,String> which is used to explain the meaning of textures.
Each explanation map also has its own headline which is displayed at the beginning of the line before the respective explanation list. Textures are listed before alphanumerical symbols, acoording to [2].

# Texture Rasterizer
_Kupper_

For the purpose of filling the bars in grouped bar charts with distinct textures I implemented a specialized `TextureRasterizer`, the according `TexturedArea` renderable class and a container class called `Texture`. To increase the reusability of textures I added support for affine transformations, so that textures can be translated, sheared, scaled and rotated. An example for why this is useful is that textures can be declared in a single orientation (e.g. for vertical bars in a bar chart) and be also used for horizontal bars by simply applying a 90 degree rotation.

Textures represented by a `Texture` object are of generic value type T. For our use case, where we can only set a dot or we don't, the `TexturedArea` renderable ist working with `Texture<Boolean>` and holds the definitions of available standard textures. Textures can either be declared in code as two dimensional boolean arrays or loaded from an raster graphic image with the method `textureFromImage(final File imageFile)`.

# Floating Dot Area Mode
_Schmidt_

The floating dot area mode enables embossing by defining dots by their x- and y-coordinate. All plotting algorithms must implement the Plotter interface.
Points are added iteratively to a FloatingPointData with an x- and a y-coordinate. The list with coordinates are passed to the printer starting with an ESC 70 sequence, separated by commas and ending with a semicolon.

Plotting algorithms for diagrams should extend AbstractPlotter or an abstract child class, which provide basic functionalities such as axes drawing and axes scaling. All dimensions adapt dynamically to the size of the paper or to the range of values, respectively.
The user can chose wether a second y-axis should be plotted for scatter and line plots. The user can also chose wether a negative grid should be embossed.

Scatter plots are plotted by adding the points to the diagram and, if desired, plotting a frame around it. Currently three different frames are supported.

Line plots are plotted like scatter plots with additional line plotting between two data points. For this purpose the slope and the y-intercept are calculated. Lines are plotted by taking the x-coordinates between two points and calculating the y-coordinates with y = slope * x + y-intercept.
Currently three different line styles are supported.
The full line style corresponds with the dot frame. The dashed line style corresponds with the cross frame. The dotted line style corresponds with the circle frame. This may be changed in LinePlotter in drawLines (line 161). Variable i corresponds to the different frames.
It is possible for the user to not chose any frame or to chose the dot frame for all data series.

The user can chose wether bar chart data should be plotted as a grouped or a stacked bar chart. Negative values are only supported for grouped bar charts, not for stacked bar charts.

Further documentation can be found in the JavaDoc.
The config values for the user settings can be found in Software Design/Configuration Parsing.

## Adding textures, frames and line styles to the floating dot mode

### Adding textures to bar charts
To add a new texture to bar charts, first implement a texture function in AbstractBarChartPlotter (e.g. fillFullPattern). Then add a new else-if-statement in plotAndFillRectangle with an incremented value for j and the newly defined function in the body. A comment "new textures are added here" will show you the right spot (line 148).

### Adding frames to scatter and line plots
To add a new frame to scatter and line plots, first implement a frame function in AbstractPointPlotter (e.g. drawDot). Then add a new else-if-statement in drawPoint with an incremented value for i and the newly defined function in the body. A comment "new frames are added here" will show you the right spot (line 283).

### Adding line styles to line plots.
To add a new line style to line plots, first implement a line function in LinePlotter (e.g. drawFullLine). Then add a new else-if-statement in drawLines with an incremented value for i and the newly defined function in the body. A comment "new line styles are added here" will show you the right spot (line 170).

# Misc

## Notes about the configuration files and parser
_Kupper_

- first thoughts about possible formats: INI, JSON, XML
- readability for normal users?
- easily parsable?
- structure of the files: First section with general properties, following sections with page formats containing format specific properties

INI format:
- windows specific format
- good readability, but:
- no native support in Java, third party lib necessary

JSON & XML:
- not very readable for normal users
- syntax can easily be broken unintentionally -> not parsable if broken

Instead: Java Properties?
- native support (java.util.Properties)
- allows same division into sections
- easy list-like syntax similar to INI -> good readability
- Syntax: *section.property=value*

## Calculating bar thickness in Bar Chart Rasterizer

In the following, a way is presented to numerically find a thickness for the tactile bars such that all groups fit on the available chart area. To use as much of the given area as possible and to minimize big gaps, the software will try to find the maximum possible thickness within the user defined limits `minThickness`, `maxThickness`.

The layout of the bars is as described in the conceptual design:
* There are `g` groups of an arbitrary number of bars `b[i]` in each group `i`, resulting in `b` total bars
* The groups are separated by a padding `gpad`, counted in full cells
* The bars inside a group are separated by a padding `bpad`, also counted in full cells
* All bars are of equal `tickness`
* There are enclosing paddings: Between the axis and its closest bar & between the bar furthest from the axis and the end of the cart area, each 1 exactly 1 cell.
* The paddings contain the bar borders

For a given value of `thickness`, the full required size of the chart area can be calculated in the following way:

```
reqSize(thickness) = (g-1) * gpad + SUM(0 <= i < g, gSize(i)) + 2
```
`(g-1) * gpad` is the sum of paddings between neighboring groups

`SUM(0 <= i < g, gSize(i))` is the sum of each groups size

`2` constant for the enclosing padding

The size of the group i can be calculated:

```
gSize(i) = (b[i] - 1) * bpad + b[i] * thickness
```
`(b[i] - 1) * bpad` is the sum of paddings between neighboring bars

`b[i] * tickness` is the sum of the sizes of the actual textured area inside the bars

Now it is possible to insert `gSize()` into `reqSize()` and set `thickness=0` to calculate a `baseSize`.

```
baseSize = reqSize(thickness=0) = (g-1) * gpad + SUM(0 <= i < g, (b[i] - 1) * bpad + b[i] * thickness) + 2
= (g-1) * gpad + SUM(0 <= i < g, (b[i] - 1) * bpad + b[i] * 0) + 2
= (g-1) * gpad + SUM(0 <= i < g, (b[i] - 1) * bpad) + 2

// Now the sum term can be replaced
= (g-1) * gpad + SUM(0 <= i < g, (b[i] - 1)) * bpad + 2
= (g-1) * gpad + (SUM(0 <= i < g, b[i]) - g) * bpad + 2
= (g-1) * gpad + (b - g) * bpad + 2

// Simplify term
= g * gpad + (b - g) * bpad + 2 - gpad
= g * gpad - g * bpad + b * bpad + 2 - gpad
= g * (gpad - bpad) + (b * bpad) + 2 - gpad
```

This `baseSize(g, gpad, b, bpad) = g * (gpad - bpad) + (b * bpad) + 2 - gpad` which does not depend on the actual arrangement of the groups and bars represents the required size for all paddings. The required size can now be represented much simpler as the sum of the base size and the required bar space:

```
reqSize(thickness) = baseSize + b * thickness
```

Of course a limit for the total size is given by the available chart area `availableSize`. This means:
```
reqSize(thickness) <= availableSize
baseSize + b * thickness <= availableSize

// minus baseSize
b * thickness <= (availableSize - baseSize)

// divide by total amount of bars b
thickness <= (availableSize - baseSize) / b

// The maximum possible thickness is wanted. But it also must be a whole number.
thickness = floor((availableSize - baseSize) / b)
```

So the software will calculate the baseSize for the given `g, gpad, b, bpad` and then calculate the actual bar thickness complying with the user defined maximum:

`thickness = min(floor((availableSize - baseSize) / b), maxThickness)`

In the case of `thickness < minThickness` an exception will be thrown stating that there is not enough space available.