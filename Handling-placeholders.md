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
     * @param string $name The name value to assign to {UserName}
     */
    public function setUserName($name)
    {
        // setVar is a method inherited from framework\View
        $this->setVar("UserName",$name);
    }
    
}

```

Note that, unlike the abstract `framework\View` instantiated to show the static content that was discussed in the [previous example](https://github.com/rcarvello/webmvcframework/wiki/View#using-the-view), we are now using the concrete class, `views\Home.php`, that extends `framework\View`.  We need to create the concrete View `views\Home.php` in order to implement a (specializing) behavior to dynamically manage the value of the placeholder, besides having all the predefined services, such as `setVar()` method, provided by its parent 'framework\View'.

Then we modify the controller **controllers\Home.php** as follow to enable it to communicate with `views\Home.php` (pay attention to the comments):

```php
namespace controllers;

use framework\Controller;
use views\Home as HomeView;

class Home extends Controller
{
    /**
     * Home constructor.
     * @override framework\Controller __construct()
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
         * @note: We create the HomeView object by using the 
         *        template reference.
         */
        $this->view = new HomeView($tplName);

        /**
         *  To starting up the standard WebMVC behavior of acting
         *  cooperation between Controller and the View just
         *  invoke the parent constructor by passing the current view  
         */
        parent::__construct($this->view);
        
        /**
         * By default, the controller behavior will be 
         * that to greet a Guest user
         */
        $this->view->setUserName("Guest");

    }

    /**
     * Specifies the user for greeting
     * It wraps a call to $view->setUserName($name) 
     *
     * @param string $user User name value to be greet
     */    
    public function userToGreet($user) {
        $this->view->setUserName($user);
        $this->render();
    }
    
}
```
The following figure shows the WebMVC directory tree with files location:   

![WebMVC Files](https://github.com/rcarvello/webmvcframework/blob/master/docs/wiki_resource/view_tree_02.png)   

Finally, run the controller by typing the following address into your web browser:

`http://localhost/home/greetings/Mark`   

You should see the page:   
  
**Welcome to the site Home Page**   

**Welcome Mark**

You can also run the controller without calling its `greetings()` method. Type:    

`http://localhost/home/`     

Now, you should see:      

**Welcome to the site Home Page**   

**Welcome Guest**

## Insight: General considerations

Although this example is very simple, there are still many feasible considerations to do:  

#### Why the need to create views\Home instead of using framework\View?
#### What `setVar()` exactly does?
#### What about the use of `render()`?   

// TODO

## Whats next
//TODO