# Build vector graphics from mermaid markup

When the project was hosted on gitlab, mermaid graphs where directy rendered by the web browser.

As there is no native mermaid support on github, those diagrams are exported to svg using the [mermaid.cli](https://github.com/mermaidjs/mermaid.cli) application before they are embedded in the markdown files:

``` bash
mmdc -i flow_diagram.mmd flow_chart.mmd -o ../flow_chart.svg
```

The exported files do render correctly in chromium based browsers, however, I experienced problems when previewing the files in [eog](https://wiki.gnome.org/Apps/EyeOfGnome/).
