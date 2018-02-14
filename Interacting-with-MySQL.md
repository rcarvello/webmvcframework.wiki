## Introduction
WebMVC `framework\Model` extends PHP `\MySQLi` class for a native interaction with MySQL. In this page, we show you the basic step of connecting to a MySQL database and retrieving data.

## MySQL interaction
We can modify the [previous example]() and retrieve the array of users from a database. Before we do so, it must be taken into account that: 
* WebMVC uses `\MySqli` to interact with the database
* The `framework\Model` attribute `$sql`, and the methods `updateResultSet()`, and `getResultSet()` are designed for:
  * `updateResultSet() ` executes a query previously stored in the variable `$this->sql`
  * `getResultSet() ` returns the result set of the executed query by means of `updateResultSet() `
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
define("DBNAME","mrp");
/**
 *  MySQL Port
 */
define('DBPORT', '3306');
```

In this example, we modify the models\NestedBlocks model classes by taking a set of users from a database. We assume the availability of the following table called "user" containing the same data of the array $users shown above.

* user    -> table name
* name    -> the first attribute with the person name
* surname -> the second attribute with the family name

For the sake of simplicity, we change only the methods of the previous classes:

```php
//getPeople method of model\UserList class
public function getUsers() {
    $this->sql = "SELECT * FROM people";
    $this->updateResultSet();
    return $this->getResultSet();
}
```

```php
//showPeople method of controllers\UserList class
public function showUsers() {
   $userResultSet = $this->model->getUsers();
   $this->view->setUserBlock($userResultSet);
   $this->render();
}
```

```php
//setUserBlock method of views\UserList class
 public function setUserBlock($userResultSet) {
    $this->openBlock("Users");
    while ($people = $userResultSet->fetch_object()) {
       $this->setVar("FirstName", $people->name);
	   $this->setVar("LastName", $people->surname);
       $this->parseCurrentBlock();
    }
    $this->setBlock();
} 
```
What if you want to execute a SQL query that is different from a select?
You can use the query method of the model. For example to insert a person called "George" in the people table you should use:

`$this->query("insert into people(name) VALUES('George')")`. 

The query method can execute every type of SQL operation (e.g. insert, update, select etc). This method can return:
* false, if an error occurred
* true, if no error occurred and the query is not a select
* a result set if no error occurred and the query is a select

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
