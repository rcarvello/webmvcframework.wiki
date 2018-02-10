## Introduction
In this page, we are going to expose a little variation of the [previous example](https://github.com/rcarvello/webmvcframework/wiki/Nesting-of-blocks). We now consider the need of showing a set of custom values that must be assigned to each user we previously have shown.

## Nesting of blocks for showing a subset of custom values
Now supposing the need of having a new column in the [previous table](https://github.com/rcarvello/webmvcframework/wiki/Nesting-of-blocks) containing the user's skills. So we need to rearrange the template templates\nested_blocks.htpl.tpl in the following way:

```html
<!DOCTYPE html>
<html>
<head>
    <title>Users list</title>
</head>
<body>
<h1>Users list</h1>
<h3>{CurrentAction}</h3>
<table border="1">
    <thead>
    <tr>
        <th>User</th>
        <th>Email</th>
        <th>Actions</th>
        <th>Roles</th>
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
                <li><a href="{GLOBAL:SITEURL}/nested_blocks/do_action/{ActionName}/{UserEmail}">{ActionCaption}</a> </li>
                <!-- END UserActions -->
            </ul>
        </td>
        <td>
            <ul>
                <!-- BEGIN {UserEmail}Roles -->
                <li>{UserRoleName}</li>
                <!-- END {UserEmail}Roles -->
            </ul>
        </td>
    </tr>
    <!-- END Users -->
    </tbody>
</table>
</body>
</html>
```

## Summary

## Whats next