## WebDriver

### Actions
Ever noticed how there are deviances in behaviours between different concrete implementations of WebDriver?

For example, if an element is not in the view port Firefox and IE will scroll it into view and then click it, whereas chrome just throws an ElementNotVisibleException, i.e. `org.openqa.selenium.ElementNotVisibleException: Element is not currently visible and so may not be interacted with`.

Likewise, legacy SafariDriver (not Apple's) does not support the interactions API, and InternetExplorerDriver appears more stable with specific capabilities.

Our aim has to be to standardise behaviours and use synthetic events where interaction APIs are not supported. When using chrome we will scroll an element into the view port if an ElementNotVisibleException is encountered and then reattempt the click.

### Implicit Waits
We don't use them. Some explanations as to why:

* [Jim Evans answer from StackOverflow](http://stackoverflow.com/questions/15164742/combining-implicit-wait-and-explicit-wait-together-results-in-unexpected-wait-ti/15174978#15174978)
* [Is it bad practice to use implicit waits?](http://sqa.stackexchange.com/questions/12583/is-it-a-bad-practice-to-use-implicit-wait-in-selenium-webdriver-should-one-use)
* [When to use explicit wait vs implicit wait](http://stackoverflow.com/questions/10404160/when-to-use-explicit-wait-vs-implicit-wait-in-selenium-webdriver/28067495#28067495)

### Finding elements
One of the biggest headaches in using WebDriver is the possibility of encountering the dreaded StaleElementException after having found an element and subsequently trying to interact with it. Some asynchronous event may subsequently complete causing the DOM to refresh and the found element to become stale, i.e.

```
WebElement button = webDriver.findElement(By.cssSelector("#button1"));
assertThat(button.isEnabled(), equalTo(true))
// DOM refreshes here
assertThat(button.getText(), containsString("OK") // Goes stale here ...
```

WebDriver caters for this nicely with its FluentWait and ExpectedConditions but it requires a deeper understanding of the WebDriver APIs and perhaps a fair degree of boilerplate code. We have leveraged FluentWait, created our own ExpectedConditions and provided our own APIs for finding an element based on a set of WebElement conditions. This not only serves to allow an element to be located in a specific state, it also acts as a filter mechanism for locating elements that may not be uniquely be identified by the standard WebDriver locating mechanisms.

**WebDriver**
```
FluentWait<WebDriver> wait = new FluentWait<WebDriver>(webDriver).
                pollingEvery(100, TimeUnit.MILLISECONDS).
                withTimeout(5000, TimeUnit.MILLISECONDS);
WebElement someClassElement = wait.until(ExpectedConditions.presenceOfElementLocated(By.cssSelector(".some-class")));
assertTrue(someClassElement.isEnabled());
assertThat(someClassElement.getText(), containsString("some text"));
someClassElement.click();
``` 

**Cinnamon**
```
@FindBy(css = ".some-class")
private PageElement someClassElement;
...

someClassElement.waitUntil(enabled.and(textContains("some text"))).click();
```

...