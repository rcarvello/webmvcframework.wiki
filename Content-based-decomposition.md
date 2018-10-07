## Introduction
You just learned how WebMVC let you [decompose an application into subsystems](https://github.com/rcarvello/webmvcframework/wiki/Subsystems).  
Unfortunately, decomposition by subsystems is not the only way to organize a complex web application into cooperating, easily programmable and, above all, reusable parts.  
In a [previous example](https://github.com/rcarvello/webmvcframework/wiki/Controller-autorun-method), we showed how a web page for browsing products of an e-commerce application can have sections of content shared with other pages, such as navigation bar, status bar, and credit information.
So, in addition of applying a decomposition by subsystems to logically organize our e-commerce application (subsystems such as the store, orders, users), we can also decompose the content of a web page in many small sections. Then we could reuse each of these sections when shared across different pages.

## HMVC for applying the content decomposition
While subsystems provide an efficient way to apply separation of logical application roles, we can use a feature of WebMVC, named **HMVC** (ie hierarchical MVC) to decompose the application from the point of view of its "Content"


//TODO