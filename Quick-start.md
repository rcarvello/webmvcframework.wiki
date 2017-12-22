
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

`http://localhost/hello_world/say_hello`  - [(Run)](https://www.webmvcframework.com/hello_world/say_hello)     

You should see:  

**Hello World**

congratulations you just joined the WebMVC programmer community.

WebMVC wants from you to codes a Controller that must extend the framework\Controller. Then just add public methods inside it to implementing your application logic ready to be executed. 

If you want to generate content dynamically add a new method to the previous example as follow;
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
}
```
Then type the following address twice:   

`http://localhost/hello_world/say_hello_message/Mark`   
`http://localhost/hello_world/say_hello_message/John`  

Your generated content will be:   

**Hello Mark**   
**Hello John**   

This example exposes to you how simple is to coding with WebMVC. Just think e compose your application in Controllers and WebMVC let you execute them as URL requests.
execute it 
