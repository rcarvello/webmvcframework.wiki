The View layer has the prior responsibility to manage and show data in graphical structures like HTML page. 
With WebMVC, this responsibility is designed by:
* making a custom template file containing the HTML design of the page you want to be shown
* using the concrete framework\View class provided by WebMVC to create a View object for managing the custom template
  
So, to code and run the previous example `HelloWorld` but having the need to show an HTML page rather than a simple message you must create a new file  **templates\hello_word.html.tpl**  containing the HTML and then manage it with an object of the concrete **frameworks\View.php**.    
You also need to apply few changes to the controller **controllers\HelloWorld.php**  of the previous example to enable it to cooperate with the  View object previously introduced.

Below the code of new version of HelloWorld in which we also added few lines of comments for better understanding the necessary steps:

The new file **templates\hello_word.html.tpl** containing the HTML to be shown
```html
<html>
    <head>
        <title>Hello World</title>
    </head>
    <body>
       <p>Hello World (now from an HTML Page)</p>
    </body>
</html>
```

The previous **controllers\HelloWorld.php**. We need to modify it for allowing it to use and manage a framework\View object

```php
<?php

namespace controllers;

use framework\Controller;
use framework\View;

class HelloWorld extends Controller
{  
    /**
    * Overridding framework\Controller __construct for having 
    * the ability to create and link a View object to manage.
    */
    public function __construct() 
    {       
        // First create a reference to the file templates/hello_world.html.tpl 
        // containing the HTML (by omitting path and file extension ".html.tpl.").
        $tplName = "hello_world";
 
        // Then set the view attribute with a new object of framework\View. We 
        // instantiate the object with the custom template previouslly defined.
        $this->view = new View($tplName);  

        // Finally we call the parent framework\Controller __construct by passing 
        // its view. So we are able to inherit the WebMVC Controller standard behavior, 
        // (that is to link and manage the View).
        parent::__construct($this->view);
    }
    
    // The code below is the same of the previous version of controllers\HelloWorld 
    // with no changes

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

// TOdo REFACTOR

To create a custom View you have to:
* Create an HTML static design into a file and save it in the directory _templates_. The file must have a .tpl extension in order to be accepted by WebMVC. Note that the template file must be written only by using client-side technologies like HTML, JavaScript or CSS code. This is a constraint specially designed in WebMVC to avoid mixing between server-side and client-side technologies within a single source code file
* Create a new PHP file containing the custom View class inside the _views_ directory 
* The created custom View must extend the _framework\View_ base class

In order to render out the static HTML design of a Template, WebMVC let you design a custom View class, that extends `framework\View`,  and that will be responsible for managing the template file and producing the output inside the browser.  
See the code organization of the Controller, View, and Template shown in the figure below.