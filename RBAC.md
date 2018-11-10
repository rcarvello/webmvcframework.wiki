WebMVC uses the user role-based security model, known as RBAC, which is "Role Based Access Control". RBAC establishes that:
a) Each user must be assigned a role.
b) Afterwards, only the users who, after logging in, have certain roles can access the web application pages.
WebMVC, to implement a) and b) will offer you services for:
1) Define and establish database tables in which to store: users, credentials, roles and assignment of a role to users
2) Implement a login mechanism for the application
3) Implement a mechanism to establish that the execution of a given controller is allowed only to an authenticated user and / or who has the appropriate role.

## How to define and establish database tables in which to store: users, credentials, roles and assignment of a role to users.

You can use the rbac.sql script to automatically create these tables. The generated tables will also contain sample data for users and roles.
These tables are designed to be automatically used by the framework.
Specifically, the "framework / User.php" class will use the data in these tables to implement the following methods that you can use during the development of your MVC classes:

First of all "getter" methods:

```php  

    /**
     * Gets user id
     * @return mixed
     */
    public function getId()
    {
        return $this->id;
    }

    /**
     * Gets user email
     * @return mixed
     */
    public function getEmail()
    {
        return $this->email;
    }

    /**
     * Gets user password
     * @return mixed
     */
    public function getPassword()
    {
        return $this->password;
    }

    /**
     * Gets user role
     * @return mixed
     */
    public function getRole()
    {
        return $this->role;
    }

```
Here are some useful methods to manage user login and logout:
```php     
   /**
     * Login user
     *
     * @param string $ mail User email
     * @param string $ password User password
     * @return bool True if login ok, else false
     */
    public function login ($ email, $ password)


   /**
     * Logout user
     *
     * @return bool always true
     */
    public function logout ()

   
   /**
     * Checks if user is logged
     *
     * @return bool True or False
     */
    public function isLogged ()

   /**
     * Checks if user is logged in. If none it redirects.
     *
     * @param string $ redirect The Controller url path to redirect if user is not logged in.
     * If null it redirects to the default login page.
     * @param null | string $ returnLink The return link after loggin in with the the dafault
     * login page
     * @param null | string $ LoginWarningMessage A custom warning message to show
     *
     */
    public function checkForLogin ($ redirect = null, $ returnLink = null, $ LoginWarningMessage = null)
    
   /**
     * Auto login by using Cookies
     * Note:
     * It uses ChiperService class to decrypt Cookie
     *
     * @uses ChiperService
     *
     */
    public function autoLoginFromCookies()
```

If you want to use your own tables to store and manage users and roles you need to instruct WebMVC on how to go to retrieve information.
In this case it will be necessary to modify the file config/security.config.php

```php  
/ **
 * security.config.php
 *
 * Main application security configuration parameters.
 * You can change those values ​​according to your security
 * MySQL environment
 * /

/ **
 * Defines the constants for MySQL database User table.
 * Class User uses these information.
 * /

/ **
 * Constant for the User MySQL Table
 * /
define ( "user_table", "user");

/ **
 * Defines a constant for INT
 * /
define ( "USER_ID", "id_user");

/ **
 * Defines a constant for the UNIQUE email field of the MySQL User Table
 * Email is used as credential
 * /
define ( "USER_EMAIL", "Email");

/ **
 * Defines a constant for the password field of the MySQL User Table
 * Password is used as credential
 * /
define("USER_PASSWORD","password");

/ **
 * Defines a constant for the role field of the MySQL User Table
 * User role defines access levels criteria managed by RBAC Engine
 * /
define ('USER_ROLE', 'id_access_level');

/ **
 * Defines a constant for the Administrator role id
 *
 * /
define ('ADMIN_ROLE_ID', 100);

/ **
 *  Defines a constant for the enabled field 
 *  User enable can temporary disable users. Values ​​must be 1 or -1
 * /

define ('USER_ENABLED', 'enabled');

/ **
 * Defines the constants for Cookie Chiper
 * /
```