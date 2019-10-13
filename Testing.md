## **Testing approach**

The approach which we took to implement tests was the heuristic and proactive approach.
We included not only positive tests, but also negative tests.


## **Procedure model**
The procedure model was the V-Model.  

![image](uploads/d1eeb8ffb4d2c71c83d992da48bfbc0e/image.png)

The Unit testing is found in the gradle task "test", which will be automaticaly launched when "build" task. This ensures properly functioning regression tests.  

The Sybsystem Integration and System Integration tests are found in the gradle task "integrationTest".  

**CAUTION:** The "integrationTest" task is not in the build proces as the developer needs an active printersystem installed/acitvated on his device. It creates many printjobs, which sadly cannot be canceled due to limitations of the javax.print library (bug report is opened, see open issue). Also, the integrationtest task takes time as the plotting package works currently not efficient. Expect it to take minutes to finish. 

All resources which are needed for testing purposes are located either under $ROOT_DIR$/src/test/resource or $ROOT_DIR$/src/integrationTest/resource.
The System and Acceptance Tests were done during the final presentation and are therefore not implemented as own tests.


## **Heuristic**
The heuristics that we choose are the following
* LOC Coverage
* Class Coverage
* Method Coverage

Here an overview with the achieved percentage:

![TestingOverview](uploads/f64760d7d20e3446b64721edf253aba5/TestingOverview.PNG)