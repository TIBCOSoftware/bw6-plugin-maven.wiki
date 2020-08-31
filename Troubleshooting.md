* **Enable debug logs while running maven command**
<br> Use -X flag 
<br>`mvn -X <commands>`
<br> Select "Debug output" option in Maven Run\Debug Configuration

* **BW Unit test debug logging**
Add below loggers in `<TIBCO-HOME>\bw\6.x\config\design\logback\logback.xml`
```xml
<logger name="com.tibco.bw.core.runtime.bw.tests">
    <level value="DEBUG"/>
</logger>

<logger name="com.tibco.bw.thor.management.bw.tests">
    <level value="DEBUG"/>
</logger> 
```

* **Execute OSGI commands during Unit Tests** _(Available from 2.7.1 onwards)_
<br>Execute OSGi commands while executing Unit tests by providing commands as below -
<br>`mvn test -DosgiCommands=la,lp,bundles`
<br> [List of OSGi Commands](https://docs.tibco.com/pub/activematrix_businessworks/6.6.1/doc/html/GUID-4AC8019F-701F-48BD-BC44-2A293E4C3796.html)

* **BW Engine Startup Wait Time during Unit Test** _(Available from 2.7.1 onwards)_
<br> While running the Unit tests, If the application is impaired or stuck, the maven plugin will wait for 2 mins before exiting the process. The default time can be overriden by providing argument as below -
<br> `mvn test -DengineStartupWaitTime=5`

* **Connection and read Timeout** _(Available from 2.7.1 onwards)_
<br> If you are facing connection or read timeout error while depoying application on Admin. You can override the default timeout value(120000 ms) by providing plugin configuration in pom.xml as below -
```xml
<plugin>
        <groupId>com.tibco.plugins</groupId>
        <artifactId>bw6-maven-plugin</artifactId>
        <version>2.7.1</version>
        <configuration>
        	<connectTimeout>240000</connectTimeout>
        	<readTimeout>240000</readTimeout>
        </configuration>
</plugin>
```