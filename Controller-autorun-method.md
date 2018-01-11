## Introduction 
We learned how, by using the Controller __construct,  we can implement some actions to be automatically executed. However, having the goal of managing a complex web page, we could involve mixing, inside its constructor, of some generics actions together with more specialized ones. The autorun method gives you the ability to separate those actions by enforcing a controller reuse without the need of overriding its constructor for specializing the works of its childs.  
With '_controller autorun_'  you have the ability to automatically execute some custom code, even located outside its constructor. You can also potentially write and override the autorun code for extending and override the controller behavior that must be executed automatically. In others words, you can think `autorun` like an event that is generated after a controller object creation. So you can handle this event in any child controller, to extend the main responsibility of a parent one without the need to override the parent constructor.  
The examples below will show you the facilities using the autorun method.   

## Basic usage of autorun 
First, to make a better representation of a controller main responsibility, we need to refactor, in the code below, the previous `controllers\HelloWorld`. We now override __construct to enable the automatic execution of its main responsibility, which is simply to show the message "Hello World main responsibility".

```php

<?php
namespace controllers;

use controllers\EchoController;

class HelloWorld extends EchoController
{
    public function __construct()
    {
        parent::__construct();
        echo "HelloWorld main responsibility";
    }
}
```
Now, suppose we want to have a "**_extended_**" version of `controllers\HelloWorld` coded by `controllers\HelloSecond` class. HelloSecond must inherit HelloWorld main responsibility, that is showing the message "_Hello World main responsibility_". We also desire that HelloSecond main responsibility is simply represented by showing an additional new line with the message "_HelloSecond main responsibility_". Finally, as specific behavior, HelloSecond must show in a new line an additional message, "_Message representing a specific behavior of HelloSecond controller_".    
To achieve this goal, thanks to the OOP, we can simply override the Home __construct like this:
```php
namespace controllers;

use controllers\HelloWorld;

class HelloSecond extends HelloWorld
{
    /**
     * @override __construct()
     * Show and additional message after a new line
     */
    public function __construct()
    {      
      // Inherit parent responsability
      parent:__construct();

      // Extending parent responsibility by adding its own one
      echo "<br>" . "HelloSecond main responsibility";
 
      // Adding a specific behavior
      echo "<br>" . "Message representing a specific behavior of HelloSecond controller"; 
    }
}
```

By requesting `http://localhost/hello_second` output will be:   

**HelloWorld main responsibility**  
**HelloSecond main responsibility**     
**Message representing a specific behavior of HelloSecond controller**   

In this case, simply by extending HelloWorld and by overriding its __construct we can well perform the task. But what if, having now the need to extend HelloSecond to HelloThird, while having to inherit its main responsibility but also the need to replace the specific behavior of showing the "Message representing a specific behavior of HelloSecond controller" message with a new one like "Message representing a specific behavior of HelloThird controller"?     
By using OOP extension and overriding __construct, like we made for HelloSecond we can't do the job.    
In fact, by coding:   

```php
namespace controllers;

use controllers\HelloSecond;

class HelloThird extends HelloSecond
{
    /**
     * @override __construct()
     * Show and additional message after a new line
     */
    public function __construct()
    {      
      // Inherit parent responsability
      parent:__construct();

      // Extending parent responsibility by adding its own one
      echo "<br>" . "HelloThird main responsibility";
 
      // Adding a custom behaviour
      echo "<br>" . "Message representing a specific behavior of HelloThird controller"; 
    }
}
```

and by requesting `http://localhost/hello_third` output will be:    
 
**Hello World**   
**HelloSecond main responsibility**     
**Message representing a specific behavior of HelloSecond controller**   
**HelloThird main responsibility**     
**Message representing a specific behavior of HelloThird controller**   

The unwanted message "Message representing a specific behavior of HelloThird controller" will appear. That's why we put a custom behavior into the constructor just for the need we want to have it automatically when instantiating the controller.  
Fortunately, by using autorun method we can easily reach the goal.    
Refactor the code of HelloSecond and HelloThird like:
```php
namespace controllers;

use controllers\HelloWorld;

class HomeSecond extends HelloWorld
{
    /**
     * @override __construct()
     * Show and additional message after a new line
     */
    public function __construct()
    {      
      // Inherit parent responsability
      parent:__construct();

      // Extending parent responsibility by adding its own one
      echo "<br>" . "HelloSecond main responsibility";
   }

    /**
     * @override autorun($parameters = null)
     */
    protected function autorun($parameters = null)
    {
      // Adding a custom behavior
      echo "<br>" . "Message representing a specific behavior of HelloSecond controller"; 
    }
}
```
```php
namespace controllers;

use controllers\HelloSecond;

class HomeThird extends HelloSecond
{
    /**
     * @override __construct()
     * Show and additional message after a new line
     */
    public function __construct()
    {      
      // Inherit parent responsability
      parent:__construct();

      // Extending parent responsibility by adding its own one
      echo "<br>" . "HelloThird main responsibility";
   }

    /**
     * @override autorun($parameters = null)
     */
    protected function autorun($parameters = null)
    {
      // Adding a custom behavior
      echo "<br>" . "Message representing a specific behavior of HelloThird controller"; 
    }
}
```
Now by requesting `http://localhost/hello_second` output will be:    

**Hello World**   
**HelloSecond main responsibility**     
**Message representing a specific behavior of HelloSecond controller**   

while by requesting `http://localhost/hello_third` output will be:   

**Hello World**   
**HelloThird main responsibility**     
**Message representing a specific behavior of HelloThird controller**   

## Summary
In this section, you learned how, by defining an autorun method, you can move a specific behavior, that needs to be automatically executed, outside the __contruct by maintaining having the capability to override in any child's elements.  

## Whats next
// TODO