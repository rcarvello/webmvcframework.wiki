
Coding and running your first example is extremly simple!   
Just write and save the following **HelloWorld.php** into **controllers** folder:  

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

congratulations, you just joined the WebMVC programmers community.  

## Explaining the example and its execution
We just coded a simple Controller and to execute it we requested it from the browser URL by typing its name and method. 
The only thing you must remember when you need to request the execution of a Controller from URL is to convert the OOP Camel case notation used for the Controller and Method names into a URL notation for specifying HTTP request. The URL 
notation used by WebMVC requires typing the HTTP request in lower case the Controller and Method names by separating them with a slash. It also requires an underscore for separating the occurrence of composite names.   So, you don't need to configure the execution of a particularly Controller but simply you must use URL notation by typing it into browser URL and execute it. This because WebMVC uses a "_convention over configuration_" mechanism for object instantiation by avoiding tedious configurations operations.

## Insights: WebMVC and OOP programming
WebMVC requires you codes a Controller that must extend the framework\Controller. Then just by adding public methods inside it, you will be able to implement the application logic ready to be executed. The only knowledge you need is about the **OOP programming**.   
For this purpose, next example regards other conjunction of WebMVC and the OOP programming. Specifically, it is about Controller methods **Parameters** and Controller methods **Visibility**.    
Look and run the code below in which to the previous controller we added a new public method that accepts parameter
_sayHelloMessage($message)_ and a new protected method _cantSayHello()_:  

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

You can note we request the execution of a method _sayHelloMessage_ and for specifying its parameter we simply type its value into the URL by using a slash after the requested method name. This is the global role for passing one or multiple parameters to a method: simply specify the corresponding values into URL and separate them with slashes. Take care of passing the exact numbers of values that a method requires as input parameters.  
 
Instead, if you tried to type

`http://localhost/hello_world/say_hello_message/Mark/John`   
or also    
`http://localhost/hello_world/cant_say_hello`  

in both cases, you will obtain an exception, the first is about the wrong numbers of parameters for the methods _sayHelloMessage_ and the second regards the access denied when try to call from the URL the protected method _cantSayHello_

## Summary
This page exposes to you how simple is to start coding with WebMVC in accordance with the OOP programming. Just design and write your application in terms of Controller classes and public methods and WebMVC let you execute them as common HTTP requests.

## Whats next
In the next example, we expose how to manage complex content, rather than a simple "Hello World" message. But this is the purpose of the [View](#)

