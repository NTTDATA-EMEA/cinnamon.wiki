The Page object serves the elements on the page and their interactions. 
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

### waitUntil()
Fluent waits are considered the most efficient, versatile synchronising mechanism available. By waiting until expected conditions are met, we can ensure the test will not fail because of slow loading pages or network issues, and the use of polling for these conditions shaves precious time off of the overall execution.

Below we can see Cinnamon's smart synchronisations and actions in one fluent line of code.

`loginButton.waitUntil(enabled).click()`

We can also chain conditions together

`loginButton.waitUntil(textContains("Login").and(enabled)).click();`    

##Actions

When using Actions with Cinnamon, you don't need to worry about how different browsers might behave differently. Page