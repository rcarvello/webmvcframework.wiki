## Introduction
In OOP we build classes following the principle of the '_single responsibility_' but when we are building a class like a controller, having the goal of managing a complex a web page, we could involve different computational tasks.  
In this section, we show how WebMVC provides you a special method **autorun** to facilitate some OOP features, like inheritance and method overriding, you can apply for building controllers.

## WebMVC and OOP inheritance by class extension and methods overriding 
Like we have shown in the previous example we can use the class extension to take the advantages of extending a "_abstract responsibility_" of `framework\Controller` class to "_more and specialized responsibilities_" of `controllers\HelloWorld` class.   
WebMVC offers you its built-in **controller autorun behavior**. for making even easier the task of extending "_abstract responsibility_", commonly designed into the controller object constructor for an automatic execution.    
With '_controller autorun_'  you have the ability to automatically execute some custom code, even located outside the controller constructor, after controller object creation. You can also potentially write and override the autorun code for extending and override the controller behavior that must be executed automatically. In others words, you can think `autorun` like an event that is generated after a controller object creation. So you can handle this event in any child controller, to extend the basic responsibility of a parent one without the need to override the parent constructor.  
The examples below will show you the facilities using the autorun method.   

First, to make a better representation of a controller main responsibility, we need to refactor, in the code below, the previous `controllers\HelloWord`. We now override __construct to enable the automatic execution of its main responsibility, which is simply to show the message "Hello World main responsibility". Do not take care, right now, of `unsetView` method. We just coded this hook to disable the default behavior of a controller which is to interact automatically with a View entity (we will introduce it later).

```php

<?php
namespace controllers;

use framework\Controller;

class HelloWorld extends Controller
{
    public function __construct()
    {
        parent::__construct();
        $this->unsetView();
        echo "HelloWorld main responsibility";
    }

    /**
     *  A custom hook to disabling the interaction with a View
     */
    private function unsetView()
    {
        $this->view->replaceTpl(" ");
    }
}
```
Now, suppose we want to have a "**_extended_**" version of `controllers\HelloWorld` coded by `controllers\HelloSecond` class. HelloSecond must inherit HelloWorld main responsibility, that is showing the message "_Hello World main responsibility_". We also desire that HelloSecond main responsibility is simply represented by showing an additional new line with the message "_HelloSecond main responsibility_". Finally, as additional behavior, HelloSecond must show in a new line an additional message, "_Hello Message from HelloSecond controller_".    
To achieve this goal, thanks to the OOP, we can simply override the Home __construct like this:
```php
namespace controllers;

use controllers\Home;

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
 
      // Adding a custom behavior
      echo "<br>" . "Hello message from HelloSecond controller"; 
    }
}
```
By requesting `http://localhost/hello_second` output will be:   
**HelloWorld main responsibility**  
**HelloSecond main responsibility**     
**Hello message from HelloSecond controller**   

In this case, simply by extending HelloWorld and by overriding its __construct we can well perform the task. But what if, having now the need to extend HelloSecond to HelloThird, while having to inherit its main responsibility but also the need to replace the specific behavior of showing the "Hello message from HelloSecond Controller" message with a new one like "Hello message from HelloThird Controller"?  
By using OOP extension and overriding __construct, like we made for HelloSecond we can't do the job.    
In fact, by coding:   

```php
namespace controllers;

use controllers\Home;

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
      echo "<br>" . "Hello message from HelloThird controller"; 
    }
}
```
and by requesting **http://localhost/hello_third** output will be:   
**Hello World**   
**HelloSecond main responsibility**     
**Hello message from HelloSecond controller**   
**HelloThird main responsibility**     
**Hello message from HelloThird controller**   

The unwanted message "Hello message from HelloSecond controller" will appear. That's why we put a custom behavior into the constructor just for the need we want to have it automatically when instantiating the controller.  
Fortunately, by using autorun method we can easily reach the goal.    
Refactor the code of HelloSecond and HelloThird like:
```php
namespace controllers;

use controllers\Home;

class HomeSecond extends Home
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
      echo "<br>" . "Hello message from HelloSecond controller"; 
    }
}
```
```php
namespace controllers;

use controllers\Home;

class HomeThird extends Home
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
      echo "<br>" . "Hello message from HelloSecond controller"; 
    }
}
```





//TODO - ONLY NOTES 
  "Bootstrap" mobile version of the previous page. So we do the job simply by extending the **controllers\Home.php** and by creating **controllers\HomeBootstrap.php** in which we override autorun to instructing the controller to load a different design.   
See the code below:
```php
namespace controllers;

use controllers\Home;

class HomeSecondod extends Home
{
    /**
     * @override autorun($parameters = null)
     */
    protected function autorun($parameters = null)
    {
        /**
         * Replaces the GUI template of the parent with a Bootstrap 
         * mobile template coded into templates/home.bootstrap.html.tpl
         * We used loadCustomTemplate method provided by framework\View
         */
        $this->view->loadCustomTemplate("templates/home.bootstrap");
    }
}
```
Now we use Bootstrap for the mobile template of GUI. Note that it is ineffective on the server-side code developed so far thanks to the features of WebMVC that isolate client-side technologies in external template files
```html
<!DOCTYPE html>
<html>
<head>
    <title>Site Home Page</title>
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <!-- Bootstrap core CSS -->
    <link href="http://cdnjs.cloudflare.com/ajax/libs/twitter-bootstrap/3.3.4/css/bootstrap.min.css" rel="stylesheet" media="screen">
</head>
<body>
<h1>Welcome to the site HomePage</h1>
<!-- Bootstrap and jQuery core JS -->
<script src="http://cdnjs.cloudflare.com/ajax/libs/jquery/2.1.3/jquery.min.js"></script>
<script src="http://cdnjs.cloudflare.com/ajax/libs/twitter-bootstrap/3.3.4/js/bootstrap.min.js"></script>
</body>
</html>
```
Now run by typing:

`http://localhost/home_bootstrap`

You should see the bootstrap mobile version of the homepage 
