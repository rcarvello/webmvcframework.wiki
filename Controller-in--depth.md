## Introduction
In OOP we build classes following the principle of the '_single responsibility_' but when we are building a class like a controller, having the goal of managing a complex a web page, we could involve different computational tasks.  
In this section, we show how WebMVC provides you a special method **autorun** to facilitate some OOP features, like inheritance and method overriding, you can apply for building controllers.

## WebMVC and OOP inheritance by class extension and methods overriding 
Like we have shown in the previous example we can use the class extension and/or the method overriding to take the advantages of extending a "_abstract responsibility_" of `framework\Controller` class to "_more and specialized responsibilities_" of `controllers\Home` class.   
WebMVC offers you its built-in **controller autorun behavior**. for making even easier the task of extending "_abstract responsibility_", commonly designed into the controller object constructor.    
With '_controller autorun_'  you have the ability to automatically execute some custom code, even located outside the controller constructor, after controller object creation. You can also potentially write and override the autorun code for extending controller behavior. In others words, you can think `autorun` like an event that is generated after a controller object creation. So you can handle this event in any child controller, to extend the basic responsibility of a parent one without the need to override the parent constructor.   
The code below shows an example, by supposing we want to have an "extended" version of the previous Home controller that shows an additional message after a new line. We also consider that the main responsibility of the Home controller is just to show the (famous) "Hello World" message.   
To achieve this goal, thanks to the OOP, we can simply override the Home constructor like this:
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
      parent:__construct();
      echo "<br>" . "Hello Message from HelloSecond controller"; 
    }
}
```
In this case, the overriding of the _costruct can well perform the task, Thas why we are considering very simple controller. But now consider we add a basic class responsibility, represented simpìy by a message, to HelloSecond like this:
  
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
      parent:__construct();
      echo "<br>" . "HelloSecond main responsibility"; 
      echo "<br>" . "Hello Message from HelloSecond controller"; 
    }
}
```
What if, having now the need to extend HelloSecond to HelloThird, while having to inherit its main responsibility but also the need to replace the  "Hello from HelloSecond Controller" message with a new one like "Hello from HelloThird Controller" ? Probably we need to exerted Home or, artedesign the constructor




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
