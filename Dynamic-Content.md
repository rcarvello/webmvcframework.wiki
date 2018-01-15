## Introduction
The code described in the [previous example](https://github.com/rcarvello/webmvcframework/wiki/View) shows in the browser the static data contained in the file home.html.tpl. Now, consider the typical situation where you have to manage data dynamically in the view. WebMVC let you design a custom View class, that extends framework\View, and that will be responsible for managing the corresponding template.  
In this paragraph, we expose a structure for defining dynamic content by using some static entities designed into the Template. The static structures we are going to present will be later managed by the View for generating dynamic pages.

## Dynamic Content
Pages with dynamic content, have the information contained in the pages that change automatically, generally, the changes are based on the contents of variables, arrays or database.   
WebMVC handles the dynamic content of web pages firstly by giving it a static representation in the Template. For this purpose WebMVC use two elementary elements:
* Placeholder
* Block  

Then it uses some features provided by the View for transforming the static representation of placeholders and 
blocks into dynamic content.

## Understanding Placeholders
A placeholder is rather than a simple string enclosed with braces witch is located somewhere in the template.   
For example to define a placeholder named "UserName" located somewhere in the previous home.html.tpl see the code below:   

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
The role of a placeholder is to statically representing a place inside the HTML page where a value will be dynamically shown at run-time by the View. In other terms, a placeholder, at run-time,  is bound to a value.  

> Note that placeholder doesn't invalidate HTML syntax. It doesn't introduce any new tags or pseudo code. It'is a simple string enclosed in braces.    

**Important**: For naming a placeholder you don't must use space or starting the name with a number.   

We will give you some practical examples on the [next page](#) about the dynamic handling of placeholders by using the Template, View, and Controller.

## Understanding Blocks
A block is a generic HTML text encapsulated inside two special HTML comments. A block, like a placeholder, is also located somewhere in the template. The content of a block can also contain placeholders.   
For example to define a block named "Users" located somewhere in the previous home.html.tpl see the code below:   

```html
<!DOCTYPE html>
<html>
  <head>
    <title>Site home page</title>
  </head>
  <body>
    <p>Welcome to the site Home Page</p>
    <br />
    <table>
       <!-- BEGIN Users -->
       <tr>
            <td>{UserName}</td>
       </tr>
       <!-- END Users -->
    </table>

  </body>
</html>
```
A block has different roles. Statically it just represents a place inside the HTML page where live some text. This text may be characterized by any type of HTML/CSS/JavaScript code, also containing placeholders. At run-time, the View can perform many actions against this static text (doing a different purpose to the text):  

* It can dynamically assign values to its placeholders
* It can dynamically repeat N times this static text
* It can dynamically repeat N times this static text by dynamically assigning at each repetition some values to placeholders witch it contains
* It can dynamically replace this text with another one 
* It can hide this text   
 
> Note that block doesn't invalidate HTML syntax. It doesn't introduce any new tags. It is text/HTML code enclosed in HTML comments.  

**Important**: For naming a block you don't must use space or starting the name with a number.  

   
A block can also contain nested block. See the example below:
```html
<!DOCTYPE html>
<html>
  <head>
    <title>Site home page</title>
  </head>
  <body>
    <p>Welcome to the site Home Page</p>
    <br />
    <table>
       <!-- BEGIN Users -->
       <tr>
            <td>{UserName}</td>
            <td>
                  <select>
                     <!-- BEGIN UserSkills -->
                     <option>{UserSkillName}</option>
                     <!-- END UserSkills -->
                  </select>
            </td>
       </tr>
       <!-- END Users -->
    </table>
  </body>
</html>
```
By using blocks, placeholders, and the View you will able to implement different types of the dynamism of web pages, such as data tables, numbered and unnumbered lists, options select, divs repetition, content hiding and much more. We will give you some practical examples on the [next pages](#) about the dynamic handling of blocks and placeholders.



// ALL SECTIONS BELOW ARE UNDER CONSTRUCTION



## Placeolder
Now, consider the common situation where you have to manage data dynamically in your application and the need to show it in the view. In this paragraph, we expose a solution for a better usage of the View
Suppose we have the same hello_world.html.tpl file of the [previous page](#), but instead of showing a static string or static content, we want to show 'Hello {PersonName}' were {PersonName} can assume different values. With {PersonName} we define a _placeholder_, located somewhere in the template, that we want to substitute with a string representing a name. 

Procede by :
* Create a new PHP file containing the custom View class that extends framework\View and put it inside the _views_ directory 
* Modify the HTML static as shown below in which we wish to replace the placeholder {PersonName} with the name Mark:

```html
<html>
    <head>
        <title>Hello</title>
    </head>
    <body>
        <p>Hello {PersonName}</p>
    </body>
</html>
```

Below the code of the `views\HelloWorld.php` a  custom view that extends `framework\View`. It implements a custom method `setPersonName` that uses the setVar method inherited from the parent class to replace {PersonName} with the name of a person.  

```php
<?php
namespace views;
use framework\View;

class HelloWorld extends View
{
    // Override parent __construct to for using hello_world template
    public function __construct($tplName = null)
    {
        $tplName = "hello_world";
        parent::__construct($tplName);
    }
    
    // Custom method designed to manage the dynamic content 
    // of the placeholder {PersonName}
    public function setPersonName($name)
    {
        // setVar is a method inherited from the framework\View class
        $this->setVar("PersonName",$name);
    }
    
}

```
Finally, we rewrite our HelloWorld controller class to call the setPersonName($name) method. The controller provides the method sayHello in order to accept the sayHello command from the user's browser. However, the management of the presentation template is now done by the view HelloWorldView.

```php
<?php

namespace controllers;

use framework\Controller;
use views\HelloWorld as HelloWorldView;

class HelloWorld extends Controller
{  
    public function __construct() {
        // set the view variable to an instance of the HelloWorldView class
        $this->view = new HelloWorldView();
        parent::__construct($this->view);
        
    }

    public function sayHelloMessage($name) {
        $this->view->setPersonName($name);
        $this->render();
    }
}
```


// TODO ALL BELOW





















So create :
* Create a new PHP file containing the custom View class inside the _views_ directory 
* The created custom View must extend the _framework\View_ base class
* Create an HTML static design into a file and save it in the directory _templates_. The file must have a .tpl extension in order to be accepted by WebMVC. Note that the template file must be written only by using client-side technologies like HTML, JavaScript or CSS code. This is a constraint specially designed in WebMVC to avoid mixing between server-side and client-side technologies within a single source code file

In order to render out the static HTML design of a Template, WebMVC let you design a custom View class, that extends `framework\View`,  and that will be responsible for managing the template file and producing the output inside the browser.  
See the code organization of the Controller, View, and Template shown in the figure below.

![](https://github.com/notafrancescodavid/webmvcframework/blob/master/docs/HelloWorldview.JPG)

We shall use the same class name, that is HelloWorld, for both the controller and the view. The same convention will be applied to the model class in the following sections. The unique identification of a name is possible using the concept of the namespace as shown in the next example; this convention allows avoiding the proliferation of names or naming conflicts in complex projects. The example shows how to create a view called HelloWorld and how to integrate it with the controller; the view `HelloWorld `uses the HTML file `hello_world.html.tpl`.

```php
<?php

namespace views;

use framework\View;

class HelloWorld extends View
{
    /**
    * Object constructor.
    *
    * @param string|null $tplName The html template containing the static design.
    */
    public function __construct($tplName = null)
    {
        if (empty($tplName)){
           // if no template has been passed as a parameter instantiate 
           // a template (HTML file)
           // whose corresponding file name is hello_world.html.tpl
           $tplName = "/hello_world";
        }
        // call the constructor of the View class of the framework passing 
        // the template name. The View will load the file corresponding to $tplName
        parent::__construct($tplName);
    }
    
}

```
As you can see from the code above we have extended the class framework\View and called a constructor having a parameter representing the name of the HTML file to be manipulated by the view.
To integrate the HelloWorld view with the controller we need to change the controller code defined in the previous page as follows:

```php
<?php

namespace controllers;

use framework\Controller;
use views\HelloWorld as HelloWorldView;

class HelloWorld extends Controller
{  
    public function __construct() {
        // set the view variable to an instance of the HelloWorldView class
        $this->view = new HelloWorldView();
 
 ***** TO DO *****
  *** Francesco propone di togliere il riferimento a autorun
  *** e di discutere il metodo autorun in una sezione a parte dopo aver raccontato 
  *** l'esempio completo MVC
  ****      
        // invokes the autorun method of the class Controller
        parent::__construct($this->view);
    }
}
```
Note that the controller does not have anymore the method sayHello because the output presentation is now charged to the view and the related template. We have declared the use of views\HelloWorld also giving it the alias HelloWorldView. Then, we instantiate the HelloWorldView class within the constructor. The variable $this->view is inherited from the framework\Controller class.

Finally, the following code shows the simple static content of the hello_world.html.tpl file managed by the view HelloWorld:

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


* We can execute our second example simply by instantiating the controller, so type into your browser:
```
localhost/hello_world
```



The previous example shows in the browser the static data designed into the _hello_world.html.tpl_ file. Now, consider the common situation where you have to manage data dynamically in your application and the need to show it in the view. In this paragraph, we propose the WebMVC solution to this problem.

## The setVar method and the concept of placeholder
Suppose we have the same hello_world.html.tpl file, but instead of showing a static string or static content, we want to show 'Hello {PersonName}' were {PersonName} can assume different values. With {PersonName} we define a _placeholder_, located somewhere in the template, that we want to substitute with a string representing a name. Here it is the code of the hello_world.html.tpl in which we wish to replace the placeholder {PersonName} with the name Mark.

```html
<html>
    <head>
        <title>Hello</title>
    </head>
    <body>
        <p>Hello {PersonName}</p>
    </body>
</html>
```
We can change the code of the HelloWorld view and use the setVar method inherited from the framework\View class to replace {PersonName} with the name of a person.  

```php
<?php
namespace views;
use framework\View;

class HelloWorld extends View
{
    public function __construct($tplName = null)
    {
        if (empty($tplName)){
           $tplName = "/hello_world";
        }
        parent::__construct($tplName);
    }

    public function setPersonName($name){
        // setVar is a method inherited from the framework\View class
        $this->setVar("PersonName",$name);
    }
    
}

```

In the code above we have added a method `setPersonName($name)` that can be used to replace the placeholder `{PersonName}` with the value contained in $name. At runtime, by invoking **setPersonName("Mark")**, the static HTML will be dynamically modified as follows:

```html
<html>
    <head>
        <title>Hello</title>
    </head>
    <body>
        <p>Hello Mark</p>
    </body>
</html>
```

Bear in mind that:
* If multiple placeholders {PersonName} are in a single HTML file then they will be all replaced in one single setVar code.
* You must call a setVar method after the view has been initialized in the controller.
* You must not call two times the same setVar, because if no placeholder will be found then an exception will be thrown.

Finally, we rewrite our HelloWorld controller class to call the setPersonName($name) method. The controller provides the method sayHello in order to accept the sayHello command from the user's browser. However, the management of the presentation template is now done by the view HelloWorldView.

```php
<?php

namespace controllers;

use framework\Controller;
use views\HelloWorld as HelloWorldView;

class HelloWorld extends Controller
{  
    public function __construct() {
        // set the view variable to an instance of the HelloWorldView class
        $this->view = new HelloWorldView();
        parent::__construct($this->view);
    }

    public function sayHello($name) {
        $this->view->setPersonName($name);
        $this->render();
    }
}
```
Now you can run the controller's method with a parameter to say hello to a person. Simply type from URL the following address:

`http://localhost/hello_world/say_hello/Mark` , and then try a second invocation with the parameter's value John:
 
`http://localhost/hello_world/say_hello/John`  
  
Your output will be:   

**Hello Mark**   
**Hello John** 

Note that the invocation for the execution of the method sayHello is exactly the same of our first example shown in the section "running a controller". However, here the execution mechanism is completely different: the responsibility to handle the presentation is now of HelloWorldView that manages the HTML template hello_worls_html_tpl in order to dynamically render the output. This mechanism reflect the work separation of MVC architectures as we shall see in the following sections.

Next section: [dynamic block](https://github.com/notafrancescodavid/webmvcframework/wiki/4.2-Dynamic-block)
