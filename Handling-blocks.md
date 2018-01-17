## Introduction
We can extend the idea of dynamic substitution of a placeholder with a single value to the case where we have to handle a block of content with some actions. For the purpose, WebMVC uses the concept of Block.

## TODO
A _block_ is nothing more than a piece of HTML code delimited by two comments that mark its endpoints. A block is usually subject to a transformation in order to render dynamic content in the browser. The management of blocks is a useful feature, for example, when we have to render a list of records coming from a database.