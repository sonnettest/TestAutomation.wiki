### Browser Version
Ensure Selenium Webdriver JAR referenced to the project supports browser version.

### I/O Exception and Unable to find element in IE
Goto Internet Options, security tab Change security settings to "Enable Protected Mode" for "Internet", "Local Intranet", "Trusted Sites" and "Restricted Sites" for all the zones.

### Browser support for CSS Selector - nth Child
Chrome - Any | Safari - 3.2+ | Firefox - Any | Opera - 9.5+ | IE - 9+ | Android - Any | iOS - Any

### Design Consideration
* While finding web elements, preference should be given to locator - id, name, cssselector, xpath, other types and javascript.
* Xpath should be avoided for better cross-browser support.
