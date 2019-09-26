# Conceptual Design

## General considerations

## Bar Charts



# Software Design

## Configuration System

### Requirements

An important goal of our project is to create not only a specialized solution for the given tasks, but to create a software which is extendable and flexible. We don't want to have all the various parameters that influence the diagram generation being coded into the source. Instead it is required to have a central location for all kinds of settings regarding the abilities of the used printer, the format to print on and the way how different aspects of data should be represented.

One of my tasks was to design a software feature handling these configurations. I compared three different data structures that could be used to hold such information:

- XML
- Java Property Files
- INI Files

... comparison and decision

The configuration parameters will be structured in a tree of different namespaces. The root namespaces are:

- printer: Configuration parameters regarding the used printing device, its abilities and communication
- format: Configuration parameters regarding the page format and layout.
- representation: Configuration parameters regarding the behaviour of algorithms that generate a representation of input data.

... show tree graphic

The following table shows all parameters that can be set at the current state of the project.

... table

Another requirement was to design the configuration in a way that makes it possible to cascade different configuration files and to include configuration files into each other.

The cascading of configuration files can be used to supply a default configuration that is delivered with the finished software, but still allowing the user to alter a subset of the parameters. The include function allows the definition of a set of standard formats in a separate file and use them in multiple configurations. (e.g. for different printing devices)

### Architecture

Altough it was decided to use Java Property Files, the feature is designed to be extendable by implementing other kinds of configuration parsers for different data structures by extending the abstract classes and implementing the interfaces a fully functional configuration parser is comprised of.

... Class diagram

The class `Configurable` is the abstract superclass for everything that can be associated with user-defineable parameters. In our case these concrete configurable classes are `Printer`, `Representation` and `Format`. If new namespaces are required, for example in the case of an extension done to the software, they can be implemented by extending `Configurable`.

The cascading feature is implemented by `Configurable`'s fallback member and internal querying behaviour.

The `Validator` interface is used to make sure that:

1. Every paramter specified in the config is well-defined
2. All required parameters are defined

Currently you'll find one concrete implementation of the Validator, which is called `JavaPropertiesConfigurationValidator`.
Valid parameters can be defined in the classes constructor in the following way:

... code example

Whenever a new feature is added to the software it can define its configurable parameters at this central location. The value is validated with a predicate function. There is a standard set of predicates currently available, but if a new one is required it also can simply be added to the Validator class.

The Configurable objects are created on program startup from the default and the user-defined config file. The parameters themselves can then be queried from any Configurable at any point in the program flow. For example, an algorithm generating a bar chart by rasterizing it onto a grid might be doing the following:

... code example

As can be seen, the Configurable features methods to convert the internal value to the required data type. The caller has the responsibility to choose a data type that fits the valid value range of the property.

The finished configuration parsing system can be found in the package `de.tudresden.inf.mci.brailleplot.configparser`

## Layout and Box Model

... canvas as data container wrapper and info source

... explain rectangle for layout purposes

... explain box model for calculation of printable area

## Rendering System

... give gist of the structure

... explain connection to the canvas

### Rasterizer

... class diagrams

... explain default functionalities of rasterizer interface

### Simple Example and Extendability Showcase: An Image Rasterizer

... step by step code example

### What about Plotting

... explain separation of both concept, but parallel structures

# Generation of Braille Bar Charts

... algorithm description

# GuiSvgPlotIntegration

... copy notes from the integration wiki page

... list of changes