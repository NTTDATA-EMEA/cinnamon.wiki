# Single Stepping a Tests

## IntelliJ

Using the Community or Ultimate Edition of IntelliJ we can single step through a Specification Script. 

Load IntelliJ

Locate the Maven pom.xml file and import 
To debug the a test you can also import the acceptance-tests pom.xml into IntelliJ.
To do this import the pom.xml file.
 
![Picture](./images/ImportProject.png)

Once imported use "Build->Make Project"

Then use "Run->All Tests" to create a template configuration that can be altered.  The tests will initially fail because of missing configuration.
But you can edit the "All Tests" configuration to pass "-DbrowserProfile=chrome -Denv=default" (without quotes) to the VM options 

![Picture](./images/Configuration.png)
