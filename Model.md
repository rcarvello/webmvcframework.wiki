## Introduction

In an MVC software architecture, a model is a component that has the responsibility for data management. In other words, the model maintains a repository of data and provides the methods for data recording and retrieval.
It is worthwhile to observe that the decomposition into the three components of an MVC architecture reflects the approach of _divide et impera_ in which the controller assumes the role of coordinator that assigns the tasks of data management and data presentation to the model and view components respectively. 

## WebMVC Model

In WebMVC, the instantiation of a model is similar to that of a controller or a view; in fact, it is sufficient to extend the `framework\Model` class. As an example, we can further discuss the problem of showing a list of people in a browser. In the previous section, the list of users, actions, and roles were taken from the controller; while this could be convenient when the problem to solve is of small dimension (we could do without the model), it is more frequent the case where the data are managed by the model. So we can build a models\NestedBlocks in this way:

```php
namespace models;

use framework\Model;

class NestedBlocks extends Model
{
    /**
     * Provides users data.
     *
     * @return array  Array of users in the
     *                format array( array('Username'=>'','UserEmai'=>'') )
     */
    private function getUsersData()
    {
        $users = array(
            array('UserName' => 'Mark', 'UserEmail' => 'mark@email.com'),
            array('UserName' => 'Elen', 'UserEmail' => 'elen@email.com'),
            array('UserName' => 'John', 'UserEmail' => 'john@email.com')
        );
        return $users;
    }


    /**
     * Provides users actions.
     *
     * @return array Array of actions in the format:
     *                       array( array('ActionName'=>'','ActionCaption'=>'') )
     */
    private function getUserActions()
    {
        $userActions = array(
            array("ActionName" => "email" ,"ActionCaption" => "Send email"),
            array("ActionName" => "edit"  ,"ActionCaption" => "Edit information"),
            array("ActionName" => "erase","ActionCaption" => "Delete user")
        );
        return $userActions;
    }

    /**
     * Provides users roles.
     *
     * @return array Array of users roles in the format:
     *                       array ( array("UserEmail"=>'',"UserRoles"=>array(r1,r2...,rn)))
     */
    private function getUsersRoles()
    {
        $usersRoles = array(
                        array(  "UserEmail" => "mark@email.com",
                                "UserRoles" => array("admin","webmaster","moderator")
                        ),
                        array(  "UserEmail" => "elen@email.com",
                                "UserRoles" => array("editor","webmaster","user")
                        ),
                        array(  "UserEmail" => "john@email.com",
                                "UserRoles" => array("user","editor")
                        )
                    );
        return $usersRoles;
    }
}
```

// TODO