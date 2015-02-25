### Use Javascript instead of Findelement method
`JavascriptExecutor js = (JavascriptExecutor) driver;`
        
       `// Radio button`
       `js.executeScript("$('#chkOneWay').click();");`

       `//Check Box`
       `js.executeScript("$('#ExtraBaggageAgreement').click()");`
            
       `//Button`
       `js.executeScript("$('.button.qSubmit.qValidate>span').click()");`

              
       `//Text Box`
       `js.executeScript("$('.searchInput').sendKeys('flights');");`

