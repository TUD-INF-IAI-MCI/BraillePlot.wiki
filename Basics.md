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
*  Scatter and Line Plot, parse with DOTS and HORIZONTAL
   *  name of the data sequence 1, "x1","x2","x3","x4",...
   *  ,"y1","y2","y3","y4",...
   *  name of the data sequence 2, "x1","x2","x3","x4",...
   *  ,"y1","y2","y3","y4",...
*  Bar Chart, parse with X_ALIGNED_CATEGORIES and VERTICAL, don't forget first comma in first line, no spaces
   *  first line for naming the x-axis with comma in front, e.g.: ,1990,1991,1992,1993,...
   *  each following line: name of the data sequence,value1,value2,value3,value4,...

##### SVG tree
![Bildschirmfoto_2019-06-05_um_18.31.13](uploads/10f7ee223c28f068a1030199ce180447/Bildschirmfoto_2019-06-05_um_18.31.13.png)
Not sure, what the group "overlay" is for...

##### GUI restrictions for printing with Braille characters
*  no function plot due to low resolution
*  "Ausgabegerät" could list possible printers
*  "Datensatz"?
*  "Trendlinie" is probably not relevant for us due to low resolution
*  number of marks on axes is limited by number of Braille characters

*Richard*