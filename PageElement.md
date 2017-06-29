With Cinnamon we have enhanced the standard WebElement to enable searching for elements with conditions while applying efficient synchronisations. And all of this in fluent simplicity!

PageElements can be declared with Selenium's standard `@FindBy` annotations

```
@FindBy(id = "element-id")
PageElement myElement;
```

They can also use an external locator system

```
@FindByKey("login-page.login-button")
PageElement loginButton;
```