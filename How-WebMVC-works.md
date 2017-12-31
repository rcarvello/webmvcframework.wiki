# Introduction
This section provides you with a high-level overview of models, views, and controllers of WebMVC and how it works to generate web pages.
After reading this introduction, you should understand how the different parts of a WebMVC application work together. You should also understand how the architecture of a WebMVC application differs from a standard PHP application.

# The basis
Building a WebMVC application requires you to put your custom code into four special folders of server application root folder: models, views, templates, and controllers. As you might guess from the folder names, these folders contain the classes for implementing models, views, and controllers. About the templates folder, the only thing must be known is that it will contain the HTML file of your applications that will be used by WebMVC to generate the dynamic page of your application. The figure below shows the four folders inside your application root   

FIGURE HERE FOR SHOWING ED HIGHLIGHTING THE DIRECTORY TREE

When you build a traditional PHP application, there is a one-to-one correspondence between a URL and a PHP page. If you make an HTTP request like `http://server/home.php` from the server, then there had better be a page on disk named `home.php`. If the `home.php` file does not exist, you get an ugly 404 - Page Not Found error.

When building a WebMVC application, in contrast, there is no correspondence between the URL that you type into your browser's address bar and the files that you find in your application. _**In a WebMVC application, a URL corresponds to a controller action instead of a page on disk**_.

In a traditional PHP application, browser requests are mapped to pages. In a WebMVC application, in contrast, browser requests are mapped to controller actions. A PHP application is content-centric. A _**WebMVC application**_, in contrast, _**is application logic centric**_.