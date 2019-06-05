### Notes about the printer interface

Tested for Index Everest D

>>>
- How can we both print plain text as well as floating dot graphics (including control sequences)? General approach possible?
- Direct printing of String with javax causes problems with the printers interpretation
- Use of predefined DovFlavors not possible, printer refuses with 'Invalid flavor' exception
- Instead: Declare own javax.print.DocFlavor with MIME-Type "application/octet-stream" and class type "[B" (Byte Stream), this will cause the printer to interpret the byte stream by itself
- This allows to print normal text (convert String to byte[]) and floating dot area (insert ASCII escape character byte values into byte string)
>>>
*Andrey, Leo*

### Notes about SvgPlott and GUI

##### CSV input format
*  Scatter and Line Plot
   *  name of the data sequence, "x1","x2","x3","x4",...
   *  ,"y1","y2","y3","y4",...
*  Bar Chart
   *  first line for naming the x-axis: e.g. 1990, 1991, 1992, 1993,...
   *  each following line: name of the data sequence, value1, value2, value3, value4,...

##### SVG tree
![Bildschirmfoto_2019-06-05_um_17.06.50](uploads/1d6b3a78c03a2e6915081b47a05bb47e/Bildschirmfoto_2019-06-05_um_17.06.50.png)
Not sure, what the group "overlay" is for...

##### GUI restrictions for printing with Braille characters
*  no function plot due to low resolution
*  "Ausgabegerät" could list possible printers
*  "CSV Typ", "Datensatz"?
*  "Trendlinie" is probably not relevant for us due to low resolution
*  number of marks on axes is limited by number of Braille characters

*Richard*