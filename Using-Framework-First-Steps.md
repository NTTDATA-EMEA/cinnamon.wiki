# macOS

You'll need to install Java (Version 8) and Maven (3.x). To do this you can use a package manager such as [brew](http://brew.sh/).

To check the tools are pathed using the following commands: 
```
java -version
mvn -version
```

The following command will download the shared packages using Maven into your local cache.  

NOTE: On an intermitent network this can sometimes fail due to package download failures.  Be persistent. 

```
mvn compile
```

