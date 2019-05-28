
A lot of research has been done on tactile graphics and the subcategory tactile diagrams.

The main idea behind this projects concept is the translation of diagrams into a format that is printable on a braille embosser, from now on called braille diagrams in contrast to other forms of 'tactile diagrams' which are meant to be printed on a tactile printer.

Similar projects have already been done but most focus on the braille based representation of graphics in a way equivalent to ASCII art and there is not nearly as much information about the criteria for 'good' braille diagrams, as there is for tactile diagrams. How can guidelines regarding the creation of tactile diagrams be applied on braille diagrams?

Main differences
----------------

The usage of braille embossers instead of tactile printers introduces some differences that have an impact on the design of diagrams (and graphics in general), some depending on the embossers abilities:

- reduced resolution
- no equidistant grid
- no different intensity levels
- smaller print area

The main consequences are:

- lower information density (e.g. fewer diagram elements)
- fewer styling options (textures, line-thickness, ...)
- less overall space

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

### Line styles

The following example shows simple different line styles that are realized with dots on an equidistant grid. The lines differ in thickness from 1 to 3 dots (1.5mm - 6.5mm) and each thickness is depicted as solid, dotted and dashed variant.

![Braille line styles](uploads/f22274242c542a19e6f52956e8c1c10d/lines.PNG)

Taking the low resolution of the grid into account, it becomes clear, that thicker lines become impracticable very soon. For a thickness of 3 dots, a single line dash already has a length of 1.4 centimetres in this example and the line consumes a lot of space. For our specific use case, styling options for lines of the smallest thickness (1 dot) are interesting, they can especially be used to enhance textures.

### Textures

A set of basic recommended textures for tactile graphics (Prescher, D. and Bornschein, J., 2016) has been applied to the dot grid in the example below, by filling a 10 by 10 square (2.4cm sidelength) with the respective texture. The exact pattern spacings had to be manipulated partially, because of the lower resolution. From left to right, the depicted textures in the upper row are called 'full_pattern', 'horizontal_line', 'vertical_line', 'diagonal_line1' and 'diagonal_line2'. The lower row shows the textures 'dashed_lines', 'grid_pattern', 'dotted_pattern', 'stair_pattern' and an empty box for comparison.

![Braille textures](uploads/34f08c85d60fec2ab8717b1fb0252106/textures.PNG)

The original purpose of the textures - to create distinguishable areas on a tactile graphic - is of course relevant for this specific use case, but it has to be extended further. Since it is hard to add reqular gridlines to a braille diagram, the texture should also be suitable to give an implicit scale, so that the dimensions of a tactile object can also be determined if the object is far from the nearest axis. (For example in a bar chart.)

For this purpose, a texture needs to include a distinguishable consistent component, that is orthogonal to the coordinate systems axis and can be aligned with the axis units. For this reason, the full_pattern (no distinguishable components inside), the diagonal_line textures (not orthogonal) as well as the stair_pattern (orthogonal but not consistent) aren't suited.

The remaining textures are the 'dotted_pattern', 'dashed_lines', 'horizontal_line' or rather 'vertical_line' - depending on the orientation of the measured dimension - as well as the 'grid_pattern' which is 90 degree rotationally symmetric and can 'measure' both dimensions at once, since it is essentially a regular grid line.

Concept prototypes
------------------

The following prototypes are designed under the criteria from the previous list. A standard A4 sheet (297mm x 210mm) with a 10mm margin from all sides is assumed as available area for the diagram and the same for the legend. This leaves an area of 110 dots x 76 dots per sheet.

### General template



### Bar charts

A bar chart is a diagram, presenting comparable data in discrete categories in the form of rectangular bars, that have either their heights or lengths proportional to the represented values. Generally, it consists of two axis. A nominal axis, showing the compared categories and an interval scaled axis, representing the measured value.

Beside the bar direction which can either be *vertical or horizontal*, two more properties will be distinguished for further considerations. First the diagram orientation, which is either *landscape or portrait* and second the distinction of categories, which can either be done by *axis labels or distinct textures*.

##### A uniform bar texture

For categories which are distinguished by an axis label there is no need for distinct textures. As seen before, the availability of different line styles is very limited because of a lower resolution compared to tactile printing, but still use of line styles can be made to create a uniform texture, that provide an implicit scale to determine the bar size even when the axis is far away.

The uniform texture is basically a simple line pattern, either horizontal or vertical depending on the axis rotation, with intermediate dotted lines. The following depiction shows an example bar with the normal 'vertical_line' texture on top of a bar with the modified texture.

![uniform_bar_texture](uploads/7dab95c50477937733885cfcc43dfebc/uniform_bar_texture.png)

The uniform texture can be applied as long as the spacing between the axis divisions (tickmarks) is an even number of (at least 4) dots. The texture is applied by aligning the solid lines with the tickmarks. In this way, the texture allows to distinguish between whole and half unit steps.

##### Basic bar chart prototype

- Dealing with negative values -> move axis inside diagram area, better to not have the concrete values on the axis, but instead explained on legend, also for space reasons (give example of numeric values)

All depictions of the bar chart prototypes are generated using a software called 'QuickTac' by Duxbury Systems.

![bar_charts_landscape](/uploads/1f22e924a5967161e15cf44fe2c7f68d/bar_charts_landscape.png)

The given prototype shows a bar chart with uniform textured horizontal bars on an A4 sheet in landscape orientation. Of course, many other chart arrangements with varying advantages and disadvantages are possible.

##### How to choose an appropriate arrangement

The arrangement of a bar chart depends on three relevant properties:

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


Technically the maximum amount of categories with distinct textures is limited by the amount of available textures. (currently 4)
The width of bars with distinct texture is assumed to be 9 dots.
Bars with uniform texture are described by 4 braille characters; horizontal: 5 dots wide, 1 dot spacing; vertical: 13 dots wide, 1 dot spacing.
The axis units are 4 dots apart.
Since changes of the resolution change the values linearly, this table can be used to compare the different arrangements.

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
            <td>5 (4)</td>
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
            <td>10 (4)</td>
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
            <td>8 (4)</td>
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
            <td>7 (4)</td>
            <td>23</td>
        </tr>
    </tbody>
</table>

So the best arragement depends on how much categories have to be depicted in the chart and which value resolution is desired.

### Line charts

### Scatter plots