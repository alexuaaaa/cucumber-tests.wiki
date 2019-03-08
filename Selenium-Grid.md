## Connecting all Nodes to the HUB
Once the Admin hub is setup successfully, we can setup the individual nodes for IE, Chrome, Firefox & Safari respectively. My recommendation would be to setup each browser node independently. The reason being is that if one node goes down, it doesn’t bring the other node’s down.

## Running the hub:
`java -jar selenium-server-standalone-3.141.59.jar -role hub`

## Running the hub on different machine A:
`java -jar <selenium_standalone_server_file_name_here> -role hub -host <your_ip_here>`

## Running the node on different machine B:
`java -Dwebdriver.chrome.driver="C:\selenium\chromedriver.exe" -Dwebdriver.internetexplorer.driver="C:\selenium\IEDriverServer.exe" -Dwebdriver.gecko.driver="C:\selenium\geckodriver.exe" -jar "C:\selenium\selenium-server-standalone-3.5.0.jar" -role node -hub "http://<your_ip_here>:4444/grid/register/"`
> where <your_ip_here> is machine A ip
> ifconfig if machine is linux

## On machine B we should have
* install all the browsers need it.
* java --version to be installed. 
Url: https://www.linode.com/docs/development/nodejs/install-configure-selenium-grid-ubuntu-16-04/
* selenium standalone server - selenium jar server. 
Url: https://docs.seleniumhq.org/download/
* chrome driver - A Chrome WebDriver implementation that controls a Chrome browser running on the local machine.
> Url: http://chromedriver.chromium.org/downloads
> Url Chromium Linux: https://pkgs.org/download/chromium-driver
* Gecko Driver - Gecko driver is WebDriver implementation that controls a gecko browser such as firefox running on the local machine.
Url: https://github.com/mozilla/geckodriver/releases 
* IE driver - The InternetExplorerDriver is a standalone server which implements WebDriver's wire protocol that controls IE browser on the local machine.
Url: https://github.com/SeleniumHQ/selenium/wiki/InternetExplorerDriver
Note: it should be clear that 32/64 bits version correspond with browser versions.

## Running node one with firefox:
> java -Dwebdriver.gecko.driver="C:\geckodriver.exe" -jar "C:\seleniumGrid\selenium-server-standalone-3.141.59.jar" -role webdriver -hub "http://localhost:4444/grid/register/" -port 5556 -maxSession 4 -browser browserName=firefox,maxInstances=2

## Running node two with chrome:
> java -Dwebdriver.chrome.driver="C:\seleniumGrid\chromedriver.exe" -jar "C:\seleniumGrid\selenium-server-standalone-3.141.59.jar" -role webdriver -hub "http://localhost:4444/grid/register/" -port 5557 -maxSession 4 -browser browserName=chrome,maxInstances=2

## Running node three with firefox and chrome:
> java -Dwebdriver.gecko.driver="C:\geckodriver.exe" -Dwebdriver.chrome.driver="C:\seleniumGrid\chromedriver.exe" -jar "C:\seleniumGrid\selenium-server-standalone-3.141.59.jar" -role node -hub "http://localhost:4444/grid/register/" -port 5599 -maxSession 4 -browser browserName=chrome,maxInstances=2 -browser browserName=firefox,maxInstances=2

## Grid console:
`ex: http://localhost:4444/grid/console`

## Nodes url:
`http://<ip>:<port>/wd/hub`
`ex: http://192.168.167.21:5556/wd/hub`

### Node versus webrdriver

### maxInstances versus maxSessions
**MaxInstances ** how many instances of same version of browser can run over the Remote System.
`-browser browserName=firefox,version=12,maxInstances=5,platform=LINUX
-browser browserName=InternetExplorer,version=9.0,maxInstances=5,platform=LINUX`
It can be run 5 instances of Firefox 12 and as well as 5 instances of IE9 at the same time in remote machine. So total user can run 10 instances of different browsers (FF12 & IE9) in parallel.

**maxSessions** how many browsers (Any Browser and any version) can run in parallel at a time in the remote system
`For above example, when maxSession=1 forces that you never have more than 1 browser running. 
With maxSession=2 you can have 2 Firefox tests at the same time, or 1 Internet Explorer and 1 Firefox test).`

## Set in testng.xml:
 > <suite name="Suite" parallel="tests" thread-count="2">
    <test name="Test with Firefox">
         <parameter name="browserType" value="firefox"/>
         <parameter name="platform" value="WINDOWS"/>
         <classes>
            <class name="cucumber.runner.RunnerTest"/>
        </classes>
    </test> <!-- Test -->
     <test name="Test with Chrome">
       <parameter name="browserType" value="chrome"/>
        <parameter name="platform" value="WINDOWS"/>
       <classes>
            <class name="cucumber.runner.RunnerTest"/>
         </classes>
     </test> <!-- Test -->

Note:
> http://www.tothenew.com/blog/parallel-execution-with-selenium-grid/
> https://developers.perfectomobile.com/pages/viewpage.action?pageId=21435360

Note:
> thread-count number should be equal as the maxSession is set in nodes values

### RemoteWebdriver:
`driver = new RemoteWebDriver(new URL(url + "/wd/hub"), capability);`
  1. You can use the RemoteWebDriver to directly talk to a Selenium Standalone. That is when you would pass it the IP of the node. [ You can see this yourself if you start a standalone using java -jar selenium-server-standalone.jar ] You will see a line as below. ex: `http://127.0.0.1:4444/wd/hub`
  2. The second usage is when you are trying to talk to a Grid. In that case, you would always pass in the IP and Port of the Grid in your url viz. ex: `http://<IP>:<Port>/wd/hub`

### For parallel execution use
`public static ThreadLocal<RemoteWebDriver> dr = new ThreadLocal<RemoteWebDriver>`
This will provide a ThreadLocal which will keep a local copy of driver

### Execution of the tests for testng.xml
`mvn clean test -pl :<groupID_maven_project>`

### Android
> https://www.howtogeek.com/164570/how-to-install-android-in-virtualbox/