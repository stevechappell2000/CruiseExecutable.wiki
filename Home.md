[Home](https://github.com/stevechappell2000/cruise/wiki)

**NOTE:** _This JAR is not intended for Production use. It is simply a test bed for Cruise Service Engine. This Jar contains both a console based and a Jetty based interface and all the current plugins. It is not secure, nor is it optimized for efficient resource usage. This kitchen sink JAR is over 75mb in size._

### Cruise Executable JAR
The Cruise executable jar can be deployed to any container with a Java 8 virtual machine. Once installed you can run it by executing; 
````
sudo java -jar CuiseSite-0.0.1-SNAPSHOT.jar
````
This will start the interactive console UI. 

![](https://github.com/stevechappell2000/CruiseExecutable/blob/master/cruiseExecutable_01.png)

at the prompt for UserName and Password, simply enter "admin" for both. At the first prompt select option "1" to execute a service (within a plugin).

![](https://github.com/stevechappell2000/CruiseExecutable/blob/master/cruiseExecutable_02.png)

Select the CruiseCorePlugin (shown as 5 on my test, yours may vary)

![](https://github.com/stevechappell2000/CruiseExecutable/blob/master/cruiseExecutable_03.png)

Select a plug-in (in this case just select the CruiseCorePlugin (number selections may vary).

![](https://github.com/stevechappell2000/CruiseExecutable/blob/master/cruiseExecutable_04.png)

Enter all the parameters, once all the required parameters are entered the service will be executed.

## Example 2:
In this example, we assume you have the CruiseJS plugin available (by default you do). Here we will simply execute a server side script that outputs "Hello" to stdout.

![](https://github.com/stevechappell2000/CruiseExecutable/blob/master/cruiseExecutable_05.png)

