## Introduction 
We learned how, by using the `__construct` method of the controller,  we can implement some actions to be automatically executed. However, having in some circumstances the goal of managing complex web pages, we could involve mixing, when writing the code for the constructor, of some generics actions together with more specialized ones. The `autorun` method gives you the ability to separate, outside the controller constructor, the coding of those specialized actions that must be automatically executed. As result of this separation, you will obtain a smart reuse of a controller any times you will need to extend it to a more specialized behavior.   
With '_controller autorun_'  you have the ability to automatically execute some custom code, even located outside its constructor. Then, you can potentially extend a controller just by writing or overriding the autorun code for extending a parent behavior that must be executed automatically without the need of modifing its constructor.   In others words, you can think about `autorun` like an event that is generated after a controller object creation. So you can handle this event in any child controller, to extend the main responsibility of a parent one without the need to override the constructor.  


## Usage exampie of autorun 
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
Although this implementation is correct, it is certainly not the most efficient way because the two classes contain code repetitions necessary to perform the generic actions for showing the navigation bar, the credits information and the status bar.   
By using autorun, in conjunction with OOP extension, you can code a better version for implementing the previous controllers. See the code below:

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


## Summary
In this section, you learned how, by defining an autorun method, you can move a specific behavior, that needs to be automatically executed, outside the __construct also by having the capability to override and specialize this behavior in any child's classes.  

## Whats next
// TODO