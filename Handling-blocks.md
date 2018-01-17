## Introduction
We can extend the idea of dynamic substitution of a placeholder with a single value to the case where we have to handle a block of content with some actions. For the purpose, WebMVC uses the concept of _Block_.

## Handling blocks by using Template, View, and Controller
A _Block_ is nothing more than a piece of code (typically HTML but can be also Javascript or CSS) delimited by two comments that mark its endpoints. A content inside a block is usually subject to an action in order to render a dynamic page in the browser. The management of blocks is a useful feature, for compute dynamically on:   

* content repetition and/or valorization
* content replacement
* content hiding

#### Repetition and/or dynamic valorizations of the content
Supposing we want to show a list of users rather than a single one like we previously done in the [`controllers\Home`](https://github.com/rcarvello/webmvcframework/wiki/Handling-placeholders#handling-placeholders-by-using-template-view-and-controller). On the section about [Dynamic Content](https://github.com/rcarvello/webmvcframework/wiki/Dynamic-content#understanding-blocks), we introduced and coded the following templates\user_manager.html.tpl, by using a block named Users suitable for this purpose. 
```html
<!DOCTYPE html>
<html>
<head>
   <title>Users list</title>
</head>
<body>
   <h1>Users list</h1>
   <table>
      <thead>
         <tr>
            <th>User</th>
            <th>Email</th>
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


In the HTML code, two comments have been added, and they together wrap the block of code that will be dynamically replaced many times in the HTML file. These comments mark the BEGIN and the END of a block of name `Users`. This means that WebMVC will be able to recognize the block.    

Now, we can write the code of `views\UserManager` and `controllers\UserManager` in order to show a list of users.

```php
<?php
namespace views;

use framework\View;

class UserManager extends View
{
    public function __construct($tplName = null)
    {
        if (empty($tplName)) {
            $tplName = "/user_manager";
		}
        parent::__construct($tplName);
    }

    public function setUserBlock($users)
    {
        $this->openBlock("Users");
        foreach ($users as $user){
            $this->setVar("UserName",$user["UserName"]);
            $this->setVar("UserEmail",$user["UserEmail"]);
            $this->parseCurrentBlock();
        }
        $this->setBlock();
    }
}
```
We have created a method in the view that uses the block `Users `and processes it with all the values contained into the `$users `received as a parameter; specifically, we:

* Consider the block `Users `by invoking the `openBlock `method inherited from `framework\View`. This means that, from now, each future action of the setVar method will be restricted to the HTML contained inside the block Users. 

* Then, loop inside $users and for each element we: 
     1. Call the setVar method to replace the placeholders {UserName} and {UserEmail} with the value represented by the current element referenced by $users, that we assigned to a variable $user;
     2. Call the `parseCurrentBlock()` to instruct the View to process the opened block (that contains {UserName} and {Email}). Then, if further user remain in $users, the method arranges the things for the next block. This means that the placeholders contained in the block will be valorized, by invoking once again setVar, as long as there is a couple of username and email in $users. 

* By calling the `setBlock `method, we close the active opened block; as a result, its content will result dynamically valorized and ready to be shown.