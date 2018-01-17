## Introduction
We can extend the idea of dynamic substitution of a placeholder with a single value to the case where we have to handle a block of content with some actions. For the purpose, WebMVC uses the concept of _Block_.

## Handling blocks by using Template, View, and Controller
A _Block_ is nothing more than a piece of code (typically HTML but can be also JS or CSS) delimited by two comments that mark its endpoints. A block is usually subject to an action in order to render dynamic content in the browser. The management of blocks is a useful feature, for: 
* render a list of values, eg. a list of users.
* content replacements
* content hiding

#### Render a list of values
Supposing we want to show a list of users rather than a single one. On the section about [Dynamic Content](https://github.com/rcarvello/webmvcframework/wiki/Dynamic-content#understanding-blocks), we coded the following templates\home.html.tpl, by using a block named Users. 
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
       <tr>
         <td>User</td>
          <td>email</td>
       <tr>
       <!-- BEGIN Users -->
       <tr>
            <td>{UserName}</td>
            <td>{Email}</td>
       </tr>
       <!-- END Users -->
    </table>

  </body>
</html>
```
As you can guess from the HTML code, the expected dynamic behavior of the web page will be to show a table containing some users. For each user, it will show the username and email. This means that the HTML .... to be continued