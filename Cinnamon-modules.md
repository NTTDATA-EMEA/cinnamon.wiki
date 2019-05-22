## Summary
Cinnamon currently comprises the following modules: 

* **cinnamon-webdriver**
* **cinnamon-vendor-saucelabs**
* **cinnamon-vendor-browserstack**
* **cinnamon-cucumber**

And utilises internally : 

* **cinnamon-core**
* **cinnamon-webdriver-factory**
* **cinnamon-vendor-support**

It provides an archetype for [creating a project](https://github.com/NTTDATA-UK/cinnamon/wiki/Creating-a-new-project)

Our acceptance tests provide some examples and can be found under **cinnamon-acceptance-test**

Most of the modules have a dependency on our core module, but some can be used standalone such as **cinnamon-webdriver-factory**