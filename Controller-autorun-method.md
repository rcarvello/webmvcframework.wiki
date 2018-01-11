## Introduction 
We learned how, by using the Controller __construct,  we can implement some actions to be automatically executed. However, having the goal of managing a complex web page, we could involve mixing, inside its constructor, some generics actions together with more specialized ones.   
The autorun method gives you the ability to separate those actions by enforcing a controller reuse without the need of overriding its constructor for specializing the works of its childs.  
With '_controller autorun_'  you have the ability to automatically execute some custom code, even located outside its constructor. So you can potentially extend a controller just by writing or overriding the autorun code for extending the behavior that must be executed automatically.   
In others words, you can think about `autorun` like an event that is generated after a controller object creation. So you can handle this event in any child controller, to extend the main responsibility of a parent one without the need to override the parent constructor.  


## Basic usage of autorun 
First, consider this simple extension of the previous `EchoController`, called `controllers\WebPageProductsList`,  we use for simply simulating a complex computation that must be executed automatically inside a web page having the responsibility of showing a list of products for a hypothetical e-commerce application.

```php

<?php
namespace controllers;

use controllers\EchoController;

class WebPageProductsList extends EchoController
{
    /*
     * @override controllers\EchoController __construct
     */
    public function __construct()
    {
        parent::__construct();
        echo "Building page navigation bar <br>";
        echo "Building page status bar <br>";
        echo "Building page credits information <br>";
        echo "Building products list <br>";
    }
}
```
We are simulating that this page, together with its specialized responsibility to show products list, it must show may others generics sections, like the site navigation bar, the status bar and credits informations.   
Now suppose we need a new web page, we call it  `controllers\WebPageProductDetail` that must show the same generics section regarding navigation, credits information and status bar but it must show a product detail rather than the products list.    
We can code `controllers\WebPageProductDetail` in this way:
```php

<?php
namespace controllers;

use controllers\EchoController;

class WebPageProductsList extends EchoController
{
    /*
     * @override controllers\EchoController __construct
     */
    public function __construct()
    {
        parent::__construct();
        echo "Building page navigation bar <br>";
        echo "Building page status bar <br>";
        echo "Building page credits information <br>";
        echo "Building product detal information <br>";
    }
}
```
Although this implementation is correct, it is certainly not the most efficient because the two classes contain code repetitions necessary to perform the generic actions for showing the navigation bar, the credits information and the status bar.
By using autorun, in conjunction with OOP extension, you can code a better release for the previous controller. See the code below:

```php

<?php
namespace controllers;

use controllers\EchoController;

class WebPageProductsList extends EchoController
{
    /*
     * @override controllers\EchoController __construct
     */
    public function __construct()
    {
        parent::__construct();
        echo "Building page navigation bar <br>";
        echo "Building page status bar <br>";
        echo "Building page credits information <br>";
    }
   
    /*
     * @override framework\Controller autorun
     */
    protected function autorun()
    {
       echo "Building products list <br>";
    }
}
```
```php
<?php
namespace controllers;

use controllers\WebPageProductsList;

class WebPageProductDetail extends WebPageProductsList 
{
    /*
     * @override framework\Controller autorun
     */
    protected function autorun()
    {
       echo "Building product detail <br>";
    }
}
```



// OLD VERSIONS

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