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
***
### executeJavaScript(String command)
Used to directly perform action on the web element.  User needs to pass valid javascript command to perform action.
`executeJavaScript("$('#chkOneWay').click();");`
***
