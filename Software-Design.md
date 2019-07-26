>>>
**Notes about the configuration files and parser:**
- first thoughts about possible formats: INI, JSON, XML
- readability for normal users?
- easily parseable?
- structure of the files: First section with general properties, following sections with page formats containing format specific properties

INI format:
- windows specific format
- good readability, but:
- no native support in Java, third party lib necessary

JSON & XML:
- not very readable for normal users
- syntax can easily be broken unintentionally -> not parseable if broken

Instead: Java Properties?
- native support (java.util.Properties)
- allows same division into sections
- easy list-like syntax similar to INI -> good readability
- Syntax: *section.property=value*
>>>
Leonard

# The pipeline

Here we should describe the general workflow of our application.

# Packages

Here we can explain how we derived the TLA and packages from the previously explained pipeline.

## Configuration Parsing

### Configuration Files
The configuration files specify the printers properties and a set of formats with their format specific properties. The files are of the type '.properties' (Java Properties Format). The 'ConfigParser' component features an abstract ConfigurationParser which can be extended to support other file types.

The Java Properties Format holds properties in a tree-like structure of dot-separated namespaces. Values are assigned by a simple '='. The structure of the config files is the following:

```mermaid
graph TD;
  root-->printer;
  root-->format;
  printer-->name;
  printer-->...;
  format-->A4_landscape;
  format-->B5_portrait;
  A4_landscape-->width;
  A4_landscape-->height;
  A4_landscape-->characters_per_line;
  A4_landscape-->....;
  B5_portrait-->.....;
```

##### Properties

In the following a table with all available properties is presented. All distances are measured in milimetres.

| Prefix | Property | Content | Description | Required | Default |
| ------ | ------ | ------ | ------ | ------ | ------ |
| printer. ||||
|| name | string | The name/model of the printer. | &#10004; |
|| mode | enum | The modus operandi with which the printer should print. Not case-sensitive. Can be 'normalprinter' or name of concrete specialization in combination with the printers name(e.g. index_everest_d_v4_graphic_printer). | &#10004; | normalprinter
|| brailletable  | relative filename | A file containing a brailletable mapping for the exporter. | &#10004; | eurobraille.properties
|| floatingDot.support | true/false | The printers capability to print floating dots. | &#10004; | false
|| floatingDot.resolution | non-negative double | The minimum distance between two dot centres. | | 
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
|| ... | ... | ... | ... | ... |
| format.[name]. ||||||
|| page.width | non-negative integer | Horizontal page size. | &#10004; | 210
|| page.height | non-negative integer | Vertical page size. | &#10004; | 297
|| margin.[top,left,bottom,right] | non-negative integer | Desired minimum margin from respective page border. (Can have greater size in real output, because it will be a multiple of the cell size.) | &#10004; | 10
|| ... | ... | ... | ... | ... |


## Rendering

Would be nice to explain this thing a bit here...