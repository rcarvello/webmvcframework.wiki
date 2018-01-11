## Introduction  
We are now introducing the concrete class `frameworks\View.php` which is the WebMVC entity that provides you all the necessary methods to interact with the HTML pages. You will learn to use it as an object instance or, when occurring the need to produce complex and dynamic web pages, by extending it with custom classes designed for your needs.
## Using the View
In MVC Design pattern the View layer has the prior responsibility to manage and show data in graphical structures like HTML page. With WebMVC, this responsibility is managed by a View that operates together with a Template file containing the HTML static design. To use a View you must:   

* creating a custom Template file containing the static HTML design of the page you want to be shown
* using the concrete framework\View class provided by WebMVC to create a View object for managing the custom template
* creating a custom Controller to handle the View object
  
So, when you having the need to show an HTML page rather than a simple message (like we made with the EchoController) you must create a template file containing the HTML. Later you also need to manage the template by creating an object of the concrete class  "frameworks\View.php".
You also need to build a controller in a way to enabling the execution of the view object previously introduced to produce the output. This because the controller is the only MVC entity that you are able to instantiate and run (by typing an HTTP request).  

Pratically:

Create the template **templates\home.html.tpl** containing the HTML of the web page:
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Site home page</title>
</head>
<body>
<p>Welcome to the site Home Page</p>
</body>
</html>
```
Then create the Hello controller **controllers\Home.php** as follow (pay attention to the comments):

```php
namespace controllers;

use framework\Controller;
use framework\View;

class Home extends Controller
{
    /**
     * Home constructor.
     * @override parent constractor
     */
    public function __construct()
    {
        /**
         * A reference to the file: templates/home.html.tpl
         * @note Do not to specify the file extension ".html.tpl".
         */
        $tplName = "home";


        /**
         * Set the view with a new object of type framework\View. 
         * @note: We create the View object by using the template reference.
         */
        $this->view = new View($tplName);

        /**
         *  To starting up the standard WebMVC behavior of acting
         *  cooperation between Controller and the View just
         *  invoke the parent constructor by passing the current view  
         */

        parent::__construct($this->view);
    }
    
}
```

Finally, run the controller by typing the following address into your web browser:

`http://localhost/home`   

You should see the page:   
**Welcome to the site Home Page**

## Explanation: Controller, View and Template cooperation 
We create an HTML static content into a file and save it in the directory _templates_. The file must have a .tpl extension in order to be accepted by WebMVC. Note that the template file must be written only by using client-side technologies like _HTML_, _JavaScript_ or _CSS_ code. This is a constraint specially designed in WebMVC to avoid mixing between server-side, like PHP,  and client-side technologies within a single source code file.
Then, in order to manage and render out the static HTML design of  `templates\home.html.tpl`, WebMVC let you use the concrete framework\View class by creating an object of this type. Finally, as shown in the code, you can automatically use the view object inside `controllers\Home.php` by overriding the __construct of the abstract `framework\Controller`. This practice gives you the ability to automatically produce the output simply by instantiating form HTTP the controller without the need of invoking any of its methods. 

## Insight: WebMVC and OOP inheritance by class extension and methods overriding 
In OOP we build classes following the principle of the '_single responsibility_' but when we are building a class like a controller, having the goal of managing a complex a web page, we could involve different computational tasks. Like we have shown in this example we can use the class extension and/or the method overriding to take the advantages of extending a "_abstract responsibility_" of `framework\Controller` class to "_more and specialized responsibilities_" of `controllers\Home` class.   
WebMVC offers you its built-in **controller autorun behavior**. for making even easier the task of extending "_abstract responsibility_", commonly designed into the controller object constructor.    
With '_controller autorun_'  you have the ability to automatically execute some custom code, even located outside the controller constructor, after controller object creation. You can also potentially write and override the autorun code for extending controller behavior. In others words, you can think `autorun` like an event that is generated after a controller object creation. So you can handle this event in any child controller, to extend the basic responsibility of a parent one without the need to override the parent constructor.   
The code below shows an example, by supposing we want to have a "Bootstrap" mobile version of the previous page. So we do the job simply by extending the **controllers\Home.php** and by creating **controllers\HomeBootstrap.php** in which we override autorun to instructing the controller to load a different design.   
See the code below:
```php
namespace controllers;

use controllers\Home;

class HomeBootstrap extends Home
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

## Summary
This example shows you how WebMVC, by separating GUI Design, View and Controller and by managing their cooperation realizes an efficient implementation of the "Separation of Concern". We will discuss [here](#) in depth about this benefit. Right now consider only the advantage deriving from avoid to mix programming languages into a single source code when you need to show the **static content** of a web page rather than simple string messages.   
We also focused on how OOP extension, overriding and even more the controller autorun behavior give you effective ways to specialize your code. 

## Whats next
In the next example, we expose how to manage **dynamic content**. For dynamic content, we define a content inside a web page that is evaluated and generated at runtime, rather than static content we can design at development time inside a template. For this purpose, we can adopt a better practice to using and instantiating the View.