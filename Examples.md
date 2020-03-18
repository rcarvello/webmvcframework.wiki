## Subsystem examples

Into WebMVC package you will find different examples of source code files located under `examples` folder.
All these examples are organized into the following subsystems:  

* examples (main subsystem)
* * about (it contains a simple demonstration of coding a source code information helper)
* * cms (it contains general examples about showing contents by using WebMVC)
* * db (this subsystem contains some DB related examples)  

Below is the directory structure:  

![Exaple](https://github.com/rcarvello/webmvcframework/blob/master/docs/wiki_resource/examples_folders-controllers.png)

You can alls run a demo [here](https://www.webmvcframework.com/)   

## Conclusion

As we just described in the [previous page](https://github.com/rcarvello/webmvcframework/wiki/Subsystems)
a subsystem, in WebMVC, is identified at two levels: 
1. a physical level by **pathname**, for example, the pathname `examples/cms` identify the subsystem `cms` which is contained into the main subsystem `examples`;
2. a logical level, that you can use for referring it in your source code,  by **namespace**, in this case, is the name `examples/cms` (equivalent to its pathname).

For each subsystem, WebMVC uses a directory to physically store all its classes and uses a namespace to refer each class when it needs to be instantiated and executed; **directories and namespaces must have identical names** that are conventionally written in lowercase.

> In conclusion, you need to take in mind that there are now two decomposition levels when writing code with WebMVC: 
> * First is the MVC decomposition (directories: controllers, models, views and templates) 
> * Second is provided by the structure of the application subsystems. 
> Inside those two levels live each WebMVC assembly, a logical definition for representing with a unique name the aggregation of the model, view, controller and, template.

Also note that we have a replica of the subsystem application names/folders within the models, views, directories as well as for the templates directory. The directory controllers are the root directory from which all application controllers for the defined subsystems can be invoked. This is because in WebMVC the directory controllers are the entry point to access application software functionalities.


