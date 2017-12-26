
Coding and running your first example is extremely simple!   
Just write and save the following **HelloWorld.php** into the **controllers** folder:  

```php
<?php
namespace controllers;

use framework\Controller;

class HelloWorld extends Controller
{
    public function sayHello()
    {
        echo "Hello World";
    }
}
```
At this point, the only thing we have to understand is how to instantiate a controller and execute the method. Then open your favorite web browser and type the following address:     

`http://localhost/hello_world/say_hello` [(Click to run)](https://www.webmvcframework.com/hello_world/say_hello)   
  
You should see:  

**Hello World**

Congratulations, you have just developed and executed your first example using WebMVC!

## Explanation: How to code and execute a WebMVC Controller
WebMVC requires you code a custom Controller for implementing application logic. In general, a controller has the responsibility to handle the logic and the control flow of a software application. To do this you must create a PHP Class that extends the `framework\Controller` and you save it under the `controllers` directory. In the previous example, in fact, we coded a simple Controller `HelloWorld` under `controllers`. Then we ran it by requesting it from browser URL simply by typing its name and its `sayHello`method by using a **WebMVC convention** for typing the URL request. This notation is very intuitive because it mirrors the CamelCase notation used when coding classes and method. It simply consists of typing the HTTP request by specifying both the Controller and its method name to execute in lower case and by separating them with a slash. It also requires an underscore for separating an eventual occurrence of composite names for the controller or for methods names. That's it all.    
Therefore, you don't need to configure the execution of a particular Controller, but you just use the URL notation proposed by WebMVC. This simplicity derives from the _convention over configuration_ approach that the framework uses for object instantiation and method invocation in order to avoid tedious operations of configuration for running the controllers.

## Insights: WebMVC and OOP programming
As you can see in the example to create a Controller you must create a common PHP Class that extends the abstract framework\Controller class and save it into the directory controllers. Then just by adding public methods inside it, you will be able to implement some application logic ready to be executed. The only knowledge you need right now is about the **OOP programming**. For this purpose, the next example will show you other concepts regarding the interaction between WebMVC and OOP programming. Specifically, they are about **parameters** and  **visibility** of Controller methods.    
Look and run the code below in which to the previous example we added:  
* a new public method that accepts parameter: `sayHelloMessage($message)` 
* a new protected method: `cantSayHello()`:  

```php
<?php
namespace controllers;

use framework\Controller;

class HelloWorld extends Controller
{

    public function sayHello()
    {
        echo "Hello world";
    }
	
    public function sayHelloMessage($message)
    {
        echo "Hello $message";
    }

    protected function cantSayHello()
    {
        echo "This method cannot be called from Url";
    }
}
```
Then type the following address:   

`http://localhost/hello_world/say_hello_message/Mark` [(Click to run)](https://www.webmvcframework.com/hello_world/say_hello_message/Mark)   
 
`http://localhost/hello_world/say_hello_message/John` [(Click to run)](https://www.webmvcframework.com/hello_world/say_hello_message/John)   
  
The output will be:   

**Hello Mark**   
**Hello John**   

As you can note we requested the execution of the method `sayHelloMessage` and for specifying a value `Mark` o `John` for its single parameter `$message` we simply typed its value into the URL and used a slash after the requested method name `say_hello_message`. This is the **WebMVC convention** for passing one or multiple values to a method parameters through URL. In other words, simply specify the values, corresponding to the parameters, into URL and separate them with slashes. But, take care of passing the exact numbers of values that a method requires as input parameters otherwise, an exception will be thrown.
 
Instead, if you try to type

`http://localhost/hello_world/say_hello_message/Mark/John`   
or also    
`http://localhost/hello_world/cant_say_hello`  

in both cases, you will obtain an exception, the first is about the wrong numbers of parameters for the methods `sayHelloMessage`and the second regards the access denied when try to call from the URL the protected method `cantSayHello`

## Summary
This page exposes to you how simple is to start coding with WebMVC in accordance with the OOP programming. Just design and write your application in terms of Controller classes and public methods. Then WebMVC let you execute them as common HTTP requests.

## Whats next
In the next example, we expose how to manage complex content, occurring frequently in a web application, rather than a simple "Hello World" message shown in this example. But this is the purpose of the [View](#)

