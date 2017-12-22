Welcome
To coding and running your first example simply write and save the following **HelloWorld.php** into **controllers** folder:  

```php
<?php
namespace controllers;

use framework\Controller;

class HelloWorld extends Controller
{

    public function sayHello()
    {
        echo "Hello World";
    }
}
```

Then open your favorite web browser and type the following address

```
http://localhost/hello_world/say_hello
```
If the output will be the string "Hello World", congratulations you just joined the WebMVC programmer community.