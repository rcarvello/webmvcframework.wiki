The View layer has the prior responsability to manage and show data in graphical structures like HTML page. 
With WebMVC, this responsibility is designed by making:
* a template file containing the HTML design of the page you want to be shown
* a View class for its management and for establishing a link with the Controller class
  
So, to code and run the previous example `HelloWorld` but having the need to show an HTML page rather than a simple message you must create two new files: 
* **templates\hello_word.html.tpl**  the template containing the HTML to show
* **views\HelloWorld.php** the custom View to handle the template.  

You also need to apply few changes to the controller of the previous example  **controllers\HelloWorld.php** to enabling it to cooperate with the new View.

Below the code regarding template, view, and controller for the new version of HelloWorld

The new file **templates\hello_word.html.tpl** containing the HTML to be shown
```html
<html>
    <head>
        <title>Hello World</title>
    </head>
    <body>
        <p>Hello World!</p>
    </body>
</html>
```
The new file **views\HelloWorld.php** needed for handling templates\hello_word.html.tpl
```php
<?php
namespace views;

use framework\View;

class HelloWorld extends View
{
    /**
    * Overridding framework\View __construct($tplName = null) for having 
    * the ability to set the HTML template.
    *
    * @param string|null $tplName The html template containing the design.
    */
    public function __construct()
    {
   
        // Reference to templates/hello_world.html.tpl by ommitting 
        // path and file extension ".html.tpl.".
        $tplName = "/hello_world";

        // Then we call the parent framework\View __construct by passing 
        // the template reference.So we inherit framework\View standard 
        // behavior, that is to link and manage the template.
        parent::__construct($tplName);
    }
 ```   
The previous **controllers\HelloWorld.php** we modified for the management of views\HelloWorld.php

```php
<?php

namespace controllers;

use framework\Controller;
use views\HelloWorld as HelloWorldView;

class HelloWorld extends Controller
{  
    /**
    * Overridding framework\Controller __construct($tplName = null) for having 
    * the ability to set the View managed by the Controller.
    */
    public function __construct() {   
        // Set the View attribute provided by framework\Controller 
        $this->view = new HelloWorldView();  

        // Then we call the parent framework\Controller __construct by passing 
        // its View, So we inherit its standard behavior, that is to link and 
        // manage the View.
        parent::__construct($this->view);
    }
    
    // All the code above is the same of the previous HelloWorld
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

// TO REFACTOR

To create a custom View you have to:
* Create an HTML static design into a file and save it in the directory _templates_. The file must have a .tpl extension in order to be accepted by WebMVC. Note that the template file must be written only by using client-side technologies like HTML, JavaScript or CSS code. This is a constraint specially designed in WebMVC to avoid mixing between server-side and client-side technologies within a single source code file
* Create a new PHP file containing the custom View class inside the _views_ directory 
* The created custom View must extend the _framework\View_ base class

In order to render out the static HTML design of a Template, WebMVC let you design a custom View class, that extends `framework\View`,  and that will be responsible for managing the template file and producing the output inside the browser.  
See the code organization of the Controller, View, and Template shown in the figure below.