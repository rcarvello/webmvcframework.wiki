## Introduction
WebMVC `framework\Model` extends PHP `\MySQLi` class for a native interaction with MySQL. In this page, we show you the basic step of connecting to a MySQL database and retrieving data.

## MySQL interaction
We can modify the [previous example]() and retrieve the array of users from a database. Before we do so, it must be taken into account that: 
* WebMVC uses `\MySqli` to interact with the database
* The `framework\Model` attribute `$sql`, and the methods `updateResultSet()`, and `getResultSet()` are designed for: 
  * `$sql` is Model public atribute to store any valid SQL statement, e.g SELECT query, INSERT, UPDATE and so on. 
  * `updateResultSet() ` executes a SQL statement previously stored in the variable `$sql`
  * `getResultSet() ` returns the result set of the executed SQL statement by means of `updateResultSet() `
* You must configure the file `config\application.config.php`. Specifically, you must modify the constants **DBHOST**, **DBUSER**, **DBPASSWORD**, **DBNAME** and **DBPORT**. The code belowe shows the section of `config\application.config.php` regarding MySQL configuration:

```php
/**
 * Defines the constants for MySQL database connection parameters.
 */
/**
 *  MySQL Host
 */
define("DBHOST","TOUR_DB_HOST");
/**
 *  MySQL User
 */
define("DBUSER","YOUR_USER");
/**
 * MySQL Password
 */
define("DBPASSWORD","YOUR_PASSWORD");
/**
 *  MySQL Database
 */
define("DBNAME","YOUR_DB_NAME");
/**
 *  MySQL Port
 */
define('DBPORT', '3306');
```

In this example, we modify the models\NestedBlocks model classes by taking a set of users from a database. We assume the availability of the following table called "user" containing the same data of the array $users shown above.    


// TODO

## Summary

To run an MVC instance of an application we have seen how to:
* create and run a controller and its methods calling them from the URL
* create a views class linking it to a template file
* substitute a dynamic variable to a placeholder inside a template
* declare a block subject that must be transformed, for example in a list of values, within a template
* created the model class taking the result set from a database of people.

Pay attention to the flow of operations when you define an MVC application in WebMVC:
1. The URL calls a controller method (either with or without parameters)
2. The controller runs the method and retrieves data from the model
3. The data retrieved from the model are sent to the view by the controller
4. The view organizes the data for the presentation.
5. Finally, WebMVC sends the output of the execution to the user. 
