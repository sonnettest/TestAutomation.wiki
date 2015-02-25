The following methods are built to handle page synchronization along with required functionalities.  Framework waits for certain time (as in configuration - element_wait) to find an element before it throws time out exception.    Similarly Framework ensures that element is visible before performing an action.

### findElement(By locator)
Used to identify a webelement based on the locator parameterized and allow to perform action by invoking click(), sendKey() method.

In case of any expection (like element NOT found), framework writes the details to the error log and abort the test.   Test will be considered as fail.

Example

`findElement(By.xpath("//*[@href='/moc']")).click();`

`findElement(By.name("USERNAME")).sendKeys("guest");`

***
### findElements(By locator)
Used to build collection of elements based on the locator parameterized.    It will used where elements will have same attribute details and select based on the location within the collection / certain criteria.  The below example explains selecting a color in the combobox / dropdown.  Name of the color is read from test data file (maintained in a datasource object - 'productData')

`findElements(By.xpath("//li[@class='select_colour']//ul/li//a"))`
				`.selectWebElement(Attributes.TITLE,`
						`productData.GetData("style")).click();`
### executeJavaScript(String command)
Used to directly perform action on the web element.  User needs to pass valid javascript command to perform action.
`executeJavaScript("$('#chkOneWay').click();");`

### waitForJQuery2Process()
Used for ajax calls wherein framework wait for JQuery get processed

### waitForJavaScript(String javaScript)
Used for wait for executing javascript command.

### getTitle()
Return title of the browser.

### getCurrentUrl()
Return current URL

### getPageSource()
Return current page source
***
The following methods are called following findElement(), findElements().  The method gets invoked once an element is available to perform following action.

### sendKeys(String inputValue)
Enter data 'inputValue' into editable text box.

### submit()
It is equivalent to pressing {ENTER} to submit the page.

### waitForElement()
Wait for current element to be visible before performing any action like click(), sendKeys();

### waitForElements()
Wait for elementa to be visible.


