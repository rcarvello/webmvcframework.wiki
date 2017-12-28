The View layer has the prior responsibility to manage and show data in graphical structures like HTML page. 
With WebMVC, this responsibility is designed by making:
* a template file containing the HTML design of the page you want to be shown
* a View class for its management and for establishing a link with the Controller class
  
So, to code and run the previous example `HelloWorld` but having the need to show an HTML page rather than a simple message you must create two new files: 
* **templates\hello_word.html.tpl**  the template containing the HTML to show
* **views\HelloWorld.php** the concrete View to handle the template.  

You need also to apply few modifications to the controller of the previous example  **controllers\HelloWorld.php** to enabling it to cooperate with the new files.

// TO REFACTOR

To create a custom View you have to:
* Create an HTML static design into a file and save it in the directory _templates_. The file must have a .tpl extension in order to be accepted by WebMVC. Note that the template file must be written only by using client-side technologies like HTML, JavaScript or CSS code. This is a constraint specially designed in WebMVC to avoid mixing between server-side and client-side technologies within a single source code file
* Create a new PHP file containing the custom View class inside the _views_ directory 
* The created custom View must extend the _framework\View_ base class

In order to render out the static HTML design of a Template, WebMVC let you design a custom View class, that extends `framework\View`,  and that will be responsible for managing the template file and producing the output inside the browser.  
See the code organization of the Controller, View, and Template shown in the figure below.