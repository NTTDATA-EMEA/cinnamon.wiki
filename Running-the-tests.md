The tests are built with the following maven command
```
mvn clean install -DbrowserProfile=chrome -Denv=myEnv -Dcucumber.options="--tags @myTag"
```