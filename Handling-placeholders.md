## Introduction
Consider the common situation where you have to manage and show data dynamically on the web pages. You just learned that showing output is the main role of the View. This is still valid also when data to show are dynamical. For this purpose, in this paragraph, we expose a solution for handling dynamic web page by a using static Template, View, and Controller

## Handling placeholders by using Template, View, and Controller
Suppose we have the following `templates\home.html.tpl` file just shown on the [previous page](https://github.com/rcarvello/webmvcframework/wiki/Dynamic-content#understanding-placeholders), in which we have placed the static placeholder {UserName}.  Now we want to assign to it a value, eg. 'Mark', dynamically provided at run-time. 
```html
<!DOCTYPE html>
<html>
  <head>
    <title>Site home page</title>
  </head>
  <body>
    <p>Welcome to the site Home Page</p>
    <br />
    <p>Welcome {UserName}</p>
  </body>
</html>
```
To do this job we procede by creating the foolowing  View class we call `views\Home.php`. 

```php
<?php
namespace views;
use framework\View;

class Home extends View
{
    /* Contructor.
     * Override framework\View __construct() to 
     * use templates\home.html.tpl
     */
    public function __construct($tplName = null)
    {
        $tplName = "home";
        parent::__construct($tplName);
    }
    
    /* Custom method designed to manage the dynamic content 
     * of the placeholder {UserName}.
     *
     * @param string The name value to assign to {UserName}
     */
    public function setUserName($name)
    {
        // setVar is a method inherited from framework\View
        $this->setVar("UserName",$name);
    }
    
}

```

Note that, unlike the abstract `framework\View` instantiated to show the static content that was discussed in the [previous example](https://github.com/rcarvello/webmvcframework/wiki/View#using-the-view), we are now using the concrete class, `views\HelloWorld.php`, that extends `framework\View`.  We need to create the concrete View `views\HelloWorld.php` in order to implement a (specializing) behavior to dynamically manage the value of the placeholder, besides having all the predefined services, such as `setVar()` method, provided by its parent 'framework\View'.



///TO DO