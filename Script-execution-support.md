[Execute command](https://code.google.com/p/selenium/wiki/JsonWireProtocol#/session/:sessionId/execute) supports only "mobile:" prefixed commands listed below.
* home - simulate pressing Home/Windows hardware button.
* search - simulate pressing Search hardware button.

Examples
```python
self.driver.execute_script("mobile: home")
self.driver.execute_script("mobile: search")
```