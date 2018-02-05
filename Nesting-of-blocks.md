## Introduction
There are two general purposes of using the nesting of blocks:
1. To show a set of different values when each value, in turn, contains a set of shared values 
2. To show a set of different values when each value, in turn, contains a set of custom values 

## Nesting of blocks for showing a subset of shared values 
We start by showing you the following `templates\nested_blocks.html.tpl`
```html
<!DOCTYPE html>
<html>
<head>
    <title>Users list</title>
</head>
<body>
<h1>Users list</h1>
{CurrentAction}
<table border="1">
    <thead>
    <tr>
        <th>User</th>
        <th>Email</th>
        <th>Actions</th>
    <tr>
    </thead>
    <tbody>
    <!-- BEGIN Users -->
    <tr>
        <td>{UserName}</td>
        <td>{UserEmail}</td>
        <td>
            <ul>
                <!-- BEGIN UserActions -->
                <li><a href="nested_blocks/do_action/{ActionName}/{UserEmail}">{ActionName}</a> </li>
                <!-- END UserActions -->
            </ul>
        </td>
    </tr>
    <!-- END Users -->
    </tbody>
</table>

</body>
</html>
```
As you can guess from the code above the purpose of this template is to representing the static structure of a table of users and to show, for each user, a set of links for performing some actions on a user, e.g. send email, edit or delete a user data.   
To build this, we nested the block `UserActions` inside the main block `Users` we used to show users. Then we designed inside `UserActions` the static representation of an unnumbered list of actions links. Note that, like we have done for the user data,  we coded only the static representation of one action link by representing a call to `doAction()` method of `controller\NestedBlocks` controller and by passing it two parameters: the action name and the user email, their respectively designed by using `{ActionName}` and `{UserEmail}` placeholders.
For dynamically producing the output we code also views\NestedBlocks
// TODO