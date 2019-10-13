# Conceptual Design for linecharts



*Assembled documentation for work done by Andrey Ruzhanskiy in the brailleplot project.*  


## **Generel things**

A line chart is a diagram representing a certain change between arbitrary units. Generally, it consists of two interval scaled axis. The important concept behind this diagram is to show a certain change in respect to units and in respect to (maybe) other datasets. It is not intended to show absolute measurements.


## **Axisscalings**

Due to the fact that a line diagram represents change, it should concentrate to show it without deliberate bias. Therefore, the minimum tickmark on each axis should be set according to the minima of the dataset (or on the global minima of all datasets that are to be represented). It is not useful to set the coordinate origin to (0|0), neither as to any other point other than the global minima. Another trivial concept which has to be followed is the fact that the maxima of the datasets should also be represented on the diagram. 
The *LineChartRasterizer* currently uses the min and the max of the datasets to set the ticks accordingly. The output and the resolution highly depend on the choosen scalings, therefore other concepts should be applicable, as long as the do not falsify the representation.

## **Axis**

There is not much to say about the axis itself, the *LineChartRasterizer* does not use an arrow head to show continuity of the datasets because there is none. It ends with tha max value on the x axis which was present on the dataset. As for the tickmarksize, the *LineChartRasterizer* currently uses 2. 

## **Line rasterizing algorithm**
The *LineChartRasterizer* currently uses the **bresenham** algorithm to draw a line between two datapoints as nearly to the ideal line as possible. Because **bresenham** assumes an equal distant grid, there is a conversion to be done between the geometrical position (for example in milimetres) and the dot position, measured in braillecell/ dots. The current implementation  looksup the nearest point, which is why there are sometime aritfact points.  

There is also the issue that on the canvas, the y coordinates grow bigger as they go down, but bresenham assumes that the origin of the y coordinates is in the left bottom corner.

Here the code:
```java
    private void bresenham(final Double xStart, final Double yStart, final Double xEnd, final Double yEnd) {
        int y0 = (int) (mCanvas.toDotRectangle(mCellLineArea).intWrapper().getHeight() - yStart); // Conversion of the origin
        int y1 = (int) (mCanvas.toDotRectangle(mCellLineArea).intWrapper().getHeight() - yEnd); // Conversion of the origin
        int x0 = (int) (xStart.doubleValue());
        int x1 = (int) (xEnd.doubleValue());
        int dx =  abs(x1 - x0);
        int dy = -abs(y1 - y0);
        int sx = x0 < x1 ? 1 : -1;
        int sy = y0 < y1 ? 1 : -1;
        int err = dx + dy;
        int e2;
        while (true) {
            mCanvas.getCurrentPage().setValue((int) (mCanvas.toDotRectangle(mCellLineArea).getHeight() - y0), (int) x0, true);
            if (x0 == x1 && y0 == y1) {
                break;
            }
            e2 = 2 * err;
            if (e2 > dy) {
                err += dy;
                x0 += sx;
            }
            if (e2 < dx) {
                err += dx;
                y0 += sy;
            }
        }
    }
```

 There is future work to be done in evaluating more line draw algorithms, for example "P. Stephenson, B. Litow: Running the line:Line drawing using runs and runs of runs". Sadly, this algorithm is closed source and was only made available after the project finished. 

## **Point rasterizing algorithm**
To draw a line, one need a method to draw point. This is also done via a conversion between a geometrical view to a "braille" view.
Here the code:

```java
    private SimplePointListImpl rasterizePoints(final PointList list, final double globalMinX, final double globalMinY) {
        Objects.requireNonNull(list, "The given PointList for the rasterization of points was null!");
        double xMin = globalMinX;
        double yMin = globalMinY;
        Iterator<Point2DDouble> iter = list.getListIterator();
        Rectangle canvas = mCanvas.toDotRectangle(mCellLineArea);
        double canvasStartX = canvas.intWrapper().getX();
        double canvasStartY = canvas.intWrapper().getBottom();
        SimplePointListImpl result = new SimplePointListImpl();
        while (iter.hasNext()) { // iterate through all datapoints
            Point2DDouble current = iter.next();
            double currentValueX = current.getX() - xMin; 
            double currentValueY = current.getY() - yMin;
            double stepX = currentValueX / mDpiX;
            double stepY = currentValueY / mDpiY;
            result.pushBack(new Point2DDouble(round(canvasStartX + mXStepWidth * mCanvas.getCellWidth() * stepX), round(canvasStartY - mYStepWidth * mCanvas.getCellHeight() * stepY)));
            mCanvas.getCurrentPage().setValue((int) round(canvasStartY - mYStepWidth * mCanvas.getCellHeight() * stepY), (int) round(canvasStartX + mXStepWidth * mCanvas.getCellWidth() * stepX), true);
        }
        result.calculateExtrema();
        return result;
    }
```


# Testing
## **Testing approach**

The approach which we took to implement tests was the heuristic and proactive approach.
We included not only positive tests, but also negative tests.


## **Procedure model**
The procedure model was the V-Model.  

![image](uploads/d1eeb8ffb4d2c71c83d992da48bfbc0e/image.png)

The Unit testing is found in the gradle task "test", which will be automaticaly launched when "build" task. This ensures properly functioning regression tests.  

The Sybsystem Integration and System Integration tests are found in the gradle task "integrationTest".  

**CAUTION:** The "integrationTest" task is not in the build proces as the developer needs an active printersystem installed/acitvated on his device. It creates many printjobs, which sadly cannot be canceled due to limitations of the javax.print library (bug report is opened, see open issue). Also, the integrationtest task takes time as the plotting package works currently not efficient. Expect it to take minutes to finish. 

All resources which are needed for testing purposes are located either under 
*  $ROOT_DIR$/src/test/resource 
or 
*  $ROOT_DIR$/src/integrationTest/resource.

The system and acceptance Tests were done during the final presentation and are therefore not implemented as own tests.

Here the gradle definition for the integrationTest task located under $ROOT_DIR$/integrationTest.gradle

```gradle
sourceSets {
    integrationTest {
        java.srcDir 'src/integrationTest'
        resources.srcDir 'src/integrationTest/resources'
        compileClasspath += sourceSets.main.output + configurations.testRuntimeClasspath
        runtimeClasspath += output + compileClasspath
    }

}

task integrationTest(type: Test) {
    group = 'verification'
    description = 'Runs Integrationtests.'
    testClassesDirs = sourceSets.integrationTest.output.classesDirs
    classpath = sourceSets.integrationTest.runtimeClasspath
    mustRunAfter test
    checkstyleIntegrationTest.enabled = false
}

```

## **Heuristic**
The heuristics that we choose are the following
* LOC Coverage
* Class Coverage
* Method Coverage

Here an overview with the achieved percentage:

![TestingOverview](uploads/f64760d7d20e3446b64721edf253aba5/TestingOverview.PNG)
# User Study 


We conducted a pilot study with two participants. The following points were mentioned:

* Leaving a margin on the left side of the paper is preferred.
* Axes naming should be from left to right and from top to bottom respectively only if axes numbering is replaced with letters (i. e. y-axis should start with letter "a" at the top).
* Full and short Braille language were faulty (probably due to faulty tables in liblouis).
* Rasterizing doesn't provide as much accuracy as plotting.
* Data points in scatter plots are better perceivable if they are framed.
* Textures in bar charts might be read as word since the textures consist of letters. A better letter combination should be chosen in order to prevent the urge to read a word.
* Lines in line plots should not overlap with data point frames. (E. g. the circle frame should not have a line inside the circle.)
* Line styles in floating dot area mode might only be distinguishable for experienced users.
* Grid in floating dot area mode might only be helpful for experienced users.
* Lines rasterized in normal mode were concieved as letters
* Lines rasterized in normal mode are recogniced by the two participants
* Legend explaining the tickmarks should be shown as table


Andrey, Richard


# Packages 

## Package Overview for printerbackend:
![PrinterBackend.svg](uploads/0359a1b084241740a97e5afde116a21e/PrinterBackend.svg)

## **Extension**
To add a new printer without any special modes to the system, just use the Printercapability NORMALPRINTER in the config.

If a new printermode is discovered, please inherit from the **AbstractDocumentBuilder** to ensure that your new class has the same *contract* for the **PrintDirector** as all the other builder classes.  
If would be beneficial to make a abstract class representing the printer itself, so let it inherit from **AbstractDocumentBuilder**, name it accordingly (e.g. PRINTERNAME_BUILDER), then create an class representing the protocol for the desired printermode, and inherit from the logical abstract class representing the printer.  
You can add all the special byte sequences for the printer in the logical class, so that you do not need to use specific byte, but human readable abbreviations. 
You can also set defaults if the documentation of the printer is verbose enough.

For example like in the **AbstractIndexV4Builder**:

```java
abstract class AbstractIndexV4Builder<T extends PrintableData> extends AbstractDocumentBuilder<T> {

    /**
     * Standard byte Sequence to announce StartTemporary document ([ESC]D).
     * Must be always at the beginning.
     */

    final byte[] mStartTemporaryDoc = new byte[] {0x1B, 0x44};

    final byte[] mStartFloatingMode = new byte[] {0x1B, 0x46};

    final byte[] mNewLine = new byte[] {0x0A};

```

To make it visible for the **Printdirector**, please add it in the class:

```java
    public PrintDirector(final PrinterCapability printerCap, final Printer printerConfig) {
        Objects.requireNonNull(printerCap);
        Objects.requireNonNull(printerConfig);
        this.mPrinter = printerCap;
        mPrinterName = printerConfig.getProperty("name").toString();
        mLogger.trace("Using following printercapability {}", printerCap.toString(), " loaded");
        mLogger.info("Using the following printer: {}", mPrinterName);
        switch (mPrinter) {
            case NORMALPRINTER:
                mBuilder = new NormalBuilder();
                mLogger.trace("Using NormalBuilder as protocol");
                break;
            case INDEX_EVEREST_D_V4_GRAPHIC_PRINTER:
                mBuilder = new GraphicPrintBuilder();
                mLogger.trace("Using Index Everest-D V4 graphic print as protocol");
                break;
            case INDEX_EVEREST_D_V4_FLOATINGDOT_PRINTER:
                mBuilder = new FloatingDotAreaBuilder();
                mLogger.trace("Using Index Everest-D V4 floatingdot as protocol");
                break;
            // Here goes the new Builder
            // case PRINTERNAME_PROTOCOL:
            // mBuilder = new BUILDERCLASS()
            default: throw new IllegalArgumentException();
        }
    }
```
... and also in the enumeration:

```java
public enum PrinterCapability {
    NORMALPRINTER, INDEX_EVEREST_D_V4_FLOATINGDOT_PRINTER, INDEX_EVEREST_D_V4_GRAPHIC_PRINTER
    // PRINTERNAME_PROTOCOL
}
```

## Package Overview for brailleparser:
![brailleparser.svg](uploads/66abd2031fbd218077c664ad1fd99129/brailleparser.svg)

## **Extension**
**CAUTION** JSON and XML are currently **not** supported, they only exist as dummy classes. If you want, you can implement these.

If you want to extend the architecture, for example to add support for new fileformats, inherit from **AbstractBrailleTableParser**, adhere to the *contract* and register it in the **AbstractBrailleTableParser**:

```java
    public static AbstractBrailleTableParser getParser(final Printer printer, final String property) throws NotSupportedFileExtensionException {
        //read braille table path
        String brailleTablePath = printer.getProperty(property).toString();

        //read which kind of parser is needed (properties, json, xml,...)
        String[] parts = brailleTablePath.split("\\.");
        String fileEnding = parts[parts.length - 1]; // made safe for relative paths containing "./" or "../"
        switch (fileEnding) {
            case "properties":
                return new PropertiesParser(brailleTablePath);
            case "json":
                return new JsonParser(brailleTablePath);
            case "xml":
                return new XmlParser(brailleTablePath);
            // Add here a new case with the class
            default:
                throw new NotSupportedFileExtensionException("The Fileextension " + fileEnding + " is currently not supported.");
        }
    }
```
# **Known Issues**
# **Printer**

## Not interruptible printjobs 
As the `javax.print` library has major shortcomings if using the byte stream mode, it currently throws a `NullPointerException` if someone tries to interupt it via java code (the spoolersystem is not affected). To ensure it is not a bug in our system, i investigated this further and looked up the implementation of `javax.print'. I came to the conclusion that the bug is located in the library. I opened a Bug report in the oracle bug database, which confirmed my assumption:  

 https://bugs.java.com/bugdatabase/view_bug.do?bug_id=JDK-8230640

It is currently not fixed, and oracle makes no guarantees as when this bug is fixed.

## Eventlistener for printing is missleadingly called
This issue arises also from the same `javax.print` library. I tried to log the current state of the printing job according to the given interface (taken from **PrintDirector **class): 
```java
   private class PrintJobListener implements javax.print.event.PrintJobListener {
        boolean done = false;

        @Override
        public void printDataTransferCompleted(final PrintJobEvent pje) {
            mLogger.info("Data transfer to printer complete");
        }

        @Override
        public void printJobCompleted(final PrintJobEvent pje) {
            mLogger.info("Printjob completed");
            synchronized (PrintJobListener.this) {
                done = true;
                PrintJobListener.this.notify();
            }
        }

        @Override
        public void printJobFailed(final PrintJobEvent pje) {
            mLogger.info("Printjob failed");
            synchronized (PrintJobListener.this) {
                done = true;
                PrintJobListener.this.notify();
            }
        }

        @Override
        public void printJobCanceled(final PrintJobEvent pje) {
            mLogger.info("Printjob was canceled");
            synchronized (PrintJobListener.this) {
                done = true;
                PrintJobListener.this.notify();
            }
        }

        @Override
        public void printJobNoMoreEvents(final PrintJobEvent pje) {
            mLogger.info("Printjob has no more events");
            synchronized (PrintJobListener.this) {
                done = true;
            }
        }

        @Override
        public void printJobRequiresAttention(final PrintJobEvent pje) {
            mLogger.info("Printjob requires attention");
            PrintJobListener.this.notify();
        }
        public synchronized void waitForDone() {
            try {
                // Not busy waiting, sleeping as long as not notified.
                while (!done) {
                    wait();
                }
            } catch (InterruptedException e) {
                return;
            }
        }
    }

```
But the events are fired not when you would assume the would. For example the "Data transfer complete" is fired as soon as you make the print call to the library, not when the data transmission to the printer is actually done. The same goes for all the events. Funny enough, the printJobCompleted event is never recieved, even when the printer has printed the document. As the code for the events would need major restruction and refactoring (meaning the `javax.print` code), we can not give further information about the printing state, as we cannot modify the library itself.

## Printjobs on *nix (using CUPS) are split into separate printjobs

This issue only arises when using CUPS for printing. It does not arise for normal printjobs, which is important. The typical size of an printjob via `NORMALPRINT` is in order of bytes, rarely in kilo bytes. 

But when using the floatingdot mode, you can expect the printjob will be much bigger, nearly always in the order of kilo bytes. It is especially critically because it just cuts in the middle of a document. For a normal printing mode, this is not a big deal. 
But when you cut the floatingdot printjob, you dont append the needed escape sequences to indicate the floatingdot mode, resulting in the printer interpreting the coordinates not as coordinates, but as simple text. This is especially bad if you have ~3000 coordinates, as it rsults in over 200 printjobs. 
The current workaround is as follows (taken form the App class): 
```java
                    if (!applyWorkaround) {
                        printD.print(page);
                    } else {
                        mLogger.warn("Currently a workaround is applied for printer communication. Expect a waiting time of up to 100 seconds between document pages. Disable with option -npw");
                        Thread printingThread = new Thread(() -> {
                            mLogger.debug("Started printing thread");
                            printD.print(page);
                            mLogger.debug("Print call returned");
                        });
                        printingThread.start();
                        while (printingThread.isAlive()) {
                            final int reduceBusinessWaitingTime = 100;
                            Thread.sleep(reduceBusinessWaitingTime);
                        }
                        mLogger.debug(printingThread.getName() + " has finished.");
                        try {
                            final int waitBetweenJobs = 100000;
                            Thread.sleep(waitBetweenJobs);
                        } catch (InterruptedException e) {
                            e.printStackTrace();
                        }
                    }
                }

                pageNumber++;
            }
```

As you can see, we apply bussy waiting in a new thread which handles the printingjob creation. We cannot attach a eventlistener to the printing state (which would be a far more preferred solution) as the firing of these events are missleading (see above issue: Eventlistener for printing is missleadingly called). Therefore, we hope that no printjob will take more thann 100 seconds to finish. If someone comes up with a better solution, we are greatly thankful and would implement it.