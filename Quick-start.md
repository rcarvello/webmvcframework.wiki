
Coding and running your first example is extremly simple. Just write and save the following **HelloWorld.php** into **controllers** folder:  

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
The only thing you must remember when you need to request the execution of a Controller from URL is to convert the OOP Camel case notation used for the Controller and Method into a URL notation. The URL notation maps to lower case Controller and Method and use underscores for separating composite names. So, you don't need to configure the execution of a particularly Controller but you must use simply this convention.   
This because WebMVC uses a convention over configuration mechanism for object instantiation by avoiding tedious configurations operations.

## WebMVC and OOP programming
WebMVC wants from you to codes a Controller that must extend the framework\Controller. Then just add public methods inside it to implementing your application logic ready to be executed. The only needed knowledge is about the **OOP programming**.   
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

Instead, if you tried to type

`http://localhost/hello_world/say_hello_message/Mark/John`   
or    
`http://localhost/hello_world/cant_say_hello`  

in both cases, you will obtain an exception, the first about wrong numbers of parameters for the methods _sayHelloMessage_ and the second about the accessing denied of the protected method _cantSayHello_

## Summary
This example exposes to you how simple is to start coding with WebMVC in accordance with the OOP programming. Just think e compose your application in Controller classes and WebMVC let you execute them as URL requests.

## Whats next
In the next example, we expose how to manage complex content, rather than a simple "Hello World" message. But this is the purpose of the [View](#)

