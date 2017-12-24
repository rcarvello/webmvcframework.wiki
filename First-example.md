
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

Then open your favorite web browser and type the following address   

`http://localhost/hello_world/say_hello` [(Click to run)](https://www.webmvcframework.com/hello_world/say_hello)   
  
You should see:  

**Hello World**

congratulations, you just joined the WebMVC developer's community.  

## Explaining the example and its execution
We just coded a simple Controller `HelloWord` and to execute it we requested it from the browser URL by typing its name and method. 
The only thing you must remember when you need to request the execution of a Controller from URL is to convert the OOP Camel case notation used for the Controller and Method names into a URL notation for specifying HTTP request. The URL 
notation used by WebMVC requires typing the HTTP request by specifying the Controller and Method names in lower case and by separating them with a slash. It also requires an underscore for separating the occurrence of composite names into Controller or methods. Therefore, you don't need to configure the execution of a particular Controller, but you just use the URL notation proposed by WebMVC. This simplicity derives from the _convention over configuration_ approach that the framework uses for object instantiation in order to avoid tedious operations of configuration for running the controllers.

## Insights about example: WebMVC and OOP programming
WebMVC requires you code a custom Controller. To do this create a PHP Class that extends the framework\Controller and save it into the directory controllers. Then just by adding public methods inside it, you will be able to implement some application logic ready to be executed. The only knowledge you need right now is about the **OOP programming**.  
For this purpose, the next example will show you other concepts regarding the interaction between WebMVC and OOP programming. Specifically, they are about **parameters** and  **visibility** of Controller methods.    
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
  
Your generated content will be:   

**Hello Mark**   
**Hello John**   

As you can note we requested the execution of the method `sayHelloMessage` and for specifying a value for its single parameter we simply typed its value into the URL and used a slash after the requested method name. This is the convention for passing one or multiple values to a method parameters from URL. In other words, simply specify the values, corresponding to the parameters, into URL and separate them with slashes. But, take care of passing the exact numbers of values that a method requires as input parameters otherwise, an exception will be thrown.
 
Instead, if you tried to type

`http://localhost/hello_world/say_hello_message/Mark/John`   
or also    
`http://localhost/hello_world/cant_say_hello`  

in both cases, you will obtain an exception, the first is about the wrong numbers of parameters for the methods `sayHelloMessage`and the second regards the access denied when try to call from the URL the protected method `cantSayHello`

## Summary
This page exposes to you how simple is to start coding with WebMVC in accordance with the OOP programming. Just design and write your application in terms of Controller classes and public methods and WebMVC let you execute them as common HTTP requests.

## Whats next
In the next example, we expose how to manage complex content, rather than a simple "Hello World" message. But this is the purpose of the [View](#)

