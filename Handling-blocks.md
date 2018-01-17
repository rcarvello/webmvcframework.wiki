## Introduction
We can extend the idea of dynamic substitution of a placeholder with a single value to the case where we have to handle a block of content with some actions. For the purpose, WebMVC uses the concept of _Block_.

## Handling blocks by using Template, View, and Controller
A _Block_ is nothing more than a piece of code (typically HTML but can be also Javascript or CSS) delimited by two comments that mark its endpoints. A content inside a block is usually subject to an action in order to render a dynamic page in the browser. The management of blocks is a useful feature, for compute dynamically on:   

* content repetition and/or valorization
* content replacement
* content hiding

#### Repetition and/or dynamic valorizations of the content
Supposing we want to show a list of users rather than a single one like we previously done in the [`controllers\Home`](https://github.com/rcarvello/webmvcframework/wiki/Handling-placeholders#handling-placeholders-by-using-template-view-and-controller). On the section about [Dynamic Content](https://github.com/rcarvello/webmvcframework/wiki/Dynamic-content#understanding-blocks), we introduced and coded the following templates\home.html.tpl, by using a block named Users suitable for this purpose. 
```html
<!DOCTYPE html>
<html>
  <head>
    <title>Users list</title>
  </head>
  <body>
    <p>Users list</p>
    <br />
    <table>
       <thead>
          <tr>
             <th>User</th>
             <th>email</th>
          <tr>
       </thead> 
       <tbody>
          <!-- BEGIN Users -->
          <tr>
              <td>{UserName}</td>
              <td>{UserEmail}</td>
          </tr>
          <!-- END Users -->
       </tbody>
    </table>

  </body>
</html>
```
As you can guess from the HTML code, the expected dynamic behavior of the web page will be to show a table containing some users. For each user, it will show the username and email.   

> This means that the HTML contained in the Users block can be considered as a **template pattern** that must be dynamical **repeated** N times, and **valued** each time with different values representing a user.

... to be continued