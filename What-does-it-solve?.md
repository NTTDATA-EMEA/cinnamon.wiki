### WebDriver

#### Actions
Ever noticed how there are deviances in behaviours between different concrete implementations of WebDriver?

For example, if an element is not in the view port Firefox and IE will scroll it into view and then click it, whereas chrome just throws an ElementNotVisibleException, i.e. `org.openqa.selenium.ElementNotVisibleException: Element is not currently visible and so may not be interacted with`.

Likewise, legacy SafariDriver (not Apple's) does not support the interactions API, and InternetExplorerDriver appears more stable with specific capabilities.

Our aim has to be to standardise behaviours and use synthetic events where interaction APIs are not supported. When using chrome we will scroll an element into the view port if an ElementNotVisibleException is encountered and then reattempt the click.

#### Implicit Waits
We don't use them

#### Finding elements
One of the biggest headaches in using WebDriver is the possibility of encountering the dreaded StaleElementException after having found an element and subsequently trying to interact with it. Some asynchronous event may subsequently complete causing the DOM to refresh and the found element to become stale, i.e.

```
WebElement button = webDriver.findElement(By.cssSelector("#button1"));
assertThat(button.isEnabled(), equalTo(true))
// DOM refreshes here
assertThat(button.getText(), containsString("OK") // Goes stale here ...
```

WebDriver caters for this nicely with its FluentWait and ExpectedConditions but it requires a deeper understanding of the WebDriver APIs and perhaps a fair degree of boilerplate code.

...