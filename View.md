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
        <title>Hello World Page</title>
    </head>
    <body>
       <p>Hello World (now from an HTML page)</p>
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
    * Overriding framework\Controller __construct for having 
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

Now run the controller by typing the following address into your web browser:

`http://localhost/hello_world`   

You should see:   
**Hello World (now from HTML page)**

## Explanation: Controller, View and Template cooperation 
We create an HTML static content into a file and save it in the directory _templates_. The file must have a .tpl extension in order to be accepted by WebMVC. Note that the template file must be written only by using client-side technologies like _HTML_, _JavaScript_ or _CSS_ code. This is a constraint specially designed in WebMVC to avoid mixing between server-side, like PHP,  and client-side technologies within a single source code file.
Then, in order to manage and render out the static HTML design of  `templates\hello_world.html.tpl`, WebMVC let you use the concrete framework\View class by creating an object of this type. Finally, as shown in the code, you can automatically use the view object inside `controllers\HelloWorld.php` by overriding the __construct of the abstract framework\Controller. This practice gives you the ability to automatically produce the output simply by instantiating the controller without the need of invoking any of its methods. 

## Summary
This example shows you how WebMVC, by separating GUI Design, View and Controller and by managing their cooperation realizes an efficient implementation of the "Separation of Concern". We will discuss [here](#) in depth about this benefit. Right now consider only the advantage deriving from avoid to mix programming languages into a single source code when you need to show the **static content** of a web page rather than simple string messages.

## Whats next
In the next example, we expose how to manage **dynamic content**. For dynamic content, we define a content inside a web page that is evaluated and generated at runtime, rather than static content we can design at development time inside a template. For this purpose, we can adopt a better practice to using and instantiating the View.