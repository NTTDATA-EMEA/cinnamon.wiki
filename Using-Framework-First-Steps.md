# macOS
We're going to use a Maven archetype to generate a template framework that we can then go onto develop our suite within.
You'll need to install Java (Version 8) and Maven (3.x). To do this you can use a package manager such as [brew](http://brew.sh/).

To check the tools are pathed using the following commands: 
```
java -version
mvn -version
```

Navigate to a code directory on your machine that you wish to place your test suite.  It does not and should not need to be under the main code path.  

```
mvn archetype:generate -DarchetypeGroupId=io.magentys -DarchetypeArtifactId=cinnamon-archetype
```

You will be prompted for a groupId, artifactId, version and package.  Use similar values to the examples below.

```
Define value for property 'groupId': : mycompany
Define value for property 'artifactId': : mytestsuite
Define value for property 'version':  1.0-SNAPSHOT: :
Define value for property 'package':  mycompany: :
```

This will create a package folder containing a source tree and a single sanity test.

The following command will download the shared packages using Maven into your local cache.  

NOTE: On an intermitent network this can sometimes fail due to package download failures.  Be persistent. 

```
mvn compile
```

