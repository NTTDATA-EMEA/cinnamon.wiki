The Page object serves the elements on the page and their interactions. 
With Cinnamon we have enhanced the standard WebElement to enable searching for elements with conditions while applying efficient synchronisations. And all of this in fluent simplicity!   
We have also customised the implementation of Actions so that You don't need to worry about them behaving differently on different browsers.

PageElements can be declared with Selenium's standard `@FindBy` annotations

```
@FindBy(id = "element-id")
PageElement myElement;
```

Cinnamon also provides an external locator system which you can access with `@FindByKey` and the key of the locator (specified in a locator.yml file)

```
@FindByKey("login-page.login-button")
PageElement loginButton;
```

### Actions
Selenium Actions are known to behave differently across the various browsers. For example, if an element is not in the view port, Firefox and IE will scroll it into view and then click it, whereas chrome just throws an ElementNotVisibleException.   
We have standardised the most troublesome actions for each of the browsers. And our ActionsFactory will return the correct implementation based on the borwserProfile you specify at the point of running the tests. ie `-DbrowserProfile=chrome`   

### waitUntil()
Fluent waits are considered the most efficient, versatile synchronising mechanism available. By waiting until expected conditions are met, we can ensure the test will not fail because of slow loading pages or network issues, and the use of polling for these conditions shaves precious time off of the overall execution.

Below we can see Cinnamon's smart synchronisations and actions in one fluent line of code.

`loginButton.waitUntil(enabled).click()`

We can also chain conditions together

`loginButton.waitUntil(textContains("Login").and(enabled)).click();`    

