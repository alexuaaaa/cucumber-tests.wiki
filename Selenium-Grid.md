## Connecting all Nodes to the HUB
Once the Admin hub is setup successfully, we can setup the individual nodes for IE, Chrome, Firefox & Safari respectively. My recommendation would be to setup each browser node independently. The reason being is that if one node goes down, it doesn’t bring the other node’s down.

## Running the hub:
`java -jar selenium-server-standalone-3.141.59.jar -role hub`

## Running node one with firefox:
`java -Dwebdriver.gecko.driver="C:\geckodriver.exe" -jar "C:\seleniumGrid\selenium-server-standalone-3.141.59.jar" -role webdriver -hub "http://localhost:4444/grid/register/" -port 5556 -maxSession 4 -browser browserName=firefox,maxInstances=2`

## Running node two with chrome:
`java -Dwebdriver.chrome.driver="C:\seleniumGrid\chromedriver.exe" -jar "C:\seleniumGrid\selenium-server-standalone-3.141.59.jar" -role webdriver -hub "http://localhost:4444/grid/register/" -port 5557 -maxSession 4 -browser browserName=chrome,maxInstances=2`

## Running node three with firefox and chrome:
`java -Dwebdriver.gecko.driver="C:\geckodriver.exe" -Dwebdriver.chrome.driver="C:\seleniumGrid\chromedriver.exe" -jar "C:\seleniumGrid\selenium-server-standalone-3.141.59.jar" -role node -hub "http://localhost:4444/grid/register/" -port 5599 -maxSession 4 -browser browserName=chrome,maxInstances=2 -browser browserName=firefox,maxInstances=2`

## Grid console:
`ex: http://localhost:4444/grid/console`

## Nodes url:
`http://<ip>:<port>/wd/hub`
`ex: http://192.168.167.21:5556/wd/hub`

## Set in testng.xml:
````<suite name="Suite" parallel="tests" thread-count="2">````
    ````<test name="Test with Firefox">````
        ````<parameter name="browserType" value="firefox"/>````
        ````<parameter name="platform" value="WINDOWS"/>````
        ````<classes>````
            ````<class name="cucumber.runner.RunnerTest"/>````
        ````</classes>````
    ````</test> <!-- Test -->````
    ````<test name="Test with Chrome">````
        ````<parameter name="browserType" value="chrome"/>````
        ````<parameter name="platform" value="WINDOWS"/>````
        ````<classes>````
            ````<class name="cucumber.runner.RunnerTest"/>````
        ````</classes>````
    ````</test> <!-- Test -->````

Note:
> http://www.tothenew.com/blog/parallel-execution-with-selenium-grid/