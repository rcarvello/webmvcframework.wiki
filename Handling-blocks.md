## Introduction
We can extend the idea of dynamic substitution of a placeholder with a single value to the case where we have to handle a block of content with some actions. For the purpose, WebMVC uses the concept of _Block_.

## Handling blocks by using Template, View, and Controller
A _Block_ is nothing more than a piece of code (typically HTML but can be also JS or CSS) delimited by two comments that mark its endpoints. A block is usually subject to an action in order to render dynamic content in the browser. The management of blocks is a useful feature, for: 
* render a list of values, eg. a list of users.
* content replacements
* content hiding
   