Cinnamon provides a way to manage the different environments you may need to configure and test against. It helps manage the different settings by using a config file named `env.conf`: 

```
default : {
  baseUrl : "http://localhost:8080"

  # Examples of additional config
  db : {
    url : "some/url"
    # Examples of external properties that may be needed
    username : ${?dbUsername}
    password : ${?dbPassword}
  }
}

st : {
  baseUrl : "http://st:8080"
}

sit : {
  baseUrl : "http://sit:8080"
}
```

## Specifying which env profile to use
The correct profile to use is specified in the maven command. If this options is not provided, the default profile will be used.
```
mvn clean install -Denv=sit
```

## Using Env in your project
We have utilised the [typesafe config](https://github.com/typesafehub/config) API for parsing config files. Env is a wrapper for typesafe config, so you can still use standard typesafe config if necessary. env.config entries are stored as key/value pairs. These values can be accessed at anytime from within the test code.
Here is an example of how Env can be used to open a browser at the URL of the specified environment, with the key 'base-url'  
```
open(env.config.getString("base-url"));