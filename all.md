### Description:
_Returns a collection of elements within a pageElement object which match the specified locating mechanism._

### Arguments: 
_by, locatorKey, tagDescription_

### Return Type: 
_PageElementCollection_



## pageEelement.all(By by)

### Examples:
`PageElementCollection elementCollection = myPageElement.all(By.id("myid"));`

`PageElementCollection elementCollection = myPageElement.all(By.className("myClassName"));`

`PageElementCollection elementCollection = myPageElement.all(By.cssSelector("myCssSelector"));`

`PageElementCollection elementCollection = myPageElement.all(By.linkText ("myLinkText"));`

`PageElementCollection elementCollection = myPageElement.all(By.name("myName"));`

`PageElementCollection elementCollection = myPageElement.all(By.partialLinkText("myPartialLinkText"));`

`PageElementCollection elementCollection = myPageElement.all(By.tagName("myTagName"));`

`PageElementCollection elementCollection = myPageElement.all(By.xpath("myXpath"));`

## pageEelement.all(String locatorKey)

### Examples:
`PageElementCollection elementCollection = myPageElement.all(“myPageElementChild"));`

## pageEelement.all(TagDescription tagDescription)

### Examples:
`PageElementCollection elementCollection = myPageElement.all (TagDescription.UNIVERSAL);`

`PageElementCollection elementCollection = myPageElement.all (TagDescription.INPUT);`

`PageElementCollection elementCollection = myPageElement.all (TagDescription.BUTTON);`

`PageElementCollection elementCollection = myPageElement.all (TagDescription.HYPERLINK);`

`PageElementCollection elementCollection = myPageElement.all (TagDescription.ORDERED_LIST);`

`PageElementCollection elementCollection = myPageElement.all (TagDescription.UNORDERED_LIST);`

`PageElementCollection elementCollection = myPageElement.all (TagDescription.LABEL);`

`PageElementCollection elementCollection = myPageElement.all (TagDescription.LIST_ITEM);`

`PageElementCollection elementCollection = myPageElement.all (TagDescription.SPAN);`

`PageElementCollection elementCollection = myPageElement.all (TagDescription.DIV);`

`PageElementCollection elementCollection = myPageElement.all (TagDescription.SELECT);`

`PageElementCollection elementCollection = myPageElement.all (TagDescription.OPTION);`

`PageElementCollection elementCollection = myPageElement.all (TagDescription.IMAGE);`

`PageElementCollection elementCollection = myPageElement.all (TagDescription.TABLE);`

`PageElementCollection elementCollection = myPageElement.all (TagDescription.TABLE_BODY);`

`PageElementCollection elementCollection = myPageElement.all (TagDescription.TABLE_HEADER_CELL);`

`PageElementCollection elementCollection = myPageElement.all (TagDescription.TABLE_DATA_CELL);`

`PageElementCollection elementCollection = myPageElement.all (TagDescription.TABLE_ROW);`

`PageElementCollection elementCollection = myPageElement.all (TagDescription.TABLE_FOOTER);`