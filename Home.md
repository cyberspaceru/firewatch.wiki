Firewatch is automated functional testing tool based on SeleniumDriver and BrowserMobProxyServer. Firewatch allows building assert for requests and responses which was sent and received by your SeleniumDriver.

## How it's working
### Proxy Connection
At first, you have to set Proxy Connection:
```java
DesiredCapabilities capabilities = new DesiredCapabilities();
if (FirewatchConnection.create()) {
    capabilities.setCapability(CapabilityType.PROXY, FirewatchConnection.createSeleniumProxy());
    capabilities.setCapability(CapabilityType.ACCEPT_SSL_CERTS, true);
    FirewatchConnection.newHar();
}
WebDriver driver = new ChromeDriver(capabilities);
```
### Chain of Statements
After Proxy Connection, you need to build the chain of statements, for example:
```java
Firewatch firewatch = Firewatch.request()
                .url(MatchingType.REGEXP, "google.(com|ru)/complete/search")
                .parameterEquals("q", "firewatch")
                .thenResponse()
                .contentType(ContentType.json().utf8())
                .andRequest()
                .headerEquals("custom-header", "some-value");
```
This chain will be expecting the request with URL which is matched by **regular expression "google.(com|ru)/complete/search"** and **contains parameter "q=firewatch"** and the response to this request have **Content-Type with value "application/json; charset=utf-8"**. Another request in this chain needs **to have custom-header='some-value' header attribute**.
### Execution
When chain was built you need to execute it by AssertStrategy(soon), for example:
```java
firewatch.executeWithTimeout();
```
AssertStrategy defines when your chain will be correct.