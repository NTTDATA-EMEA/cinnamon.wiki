The tests can be built with the following maven command
```
mvn clean install -DbrowserProfile=chrome -Denv=myEnv -Dcucumber.options="--tags @myTag"
```

### Parameters summary
* `-DbrowserProfile` : Specifies the browser profile for the webdriver  
* `-DhubUrl` : Specifies the remote grid url and will instantiate a remote webdriver based on the browserProfile capabilties  
* `-DwebDriverConfig` : When external webdriver configuration is injected to the project this should give the path to this file  
* `-Denv` : Which environment profile settings to pick up to test against  
* `-Dcucumber.options` : when `cinnamon-cucumber` is used, you may specify cucumber tags for the execution  
