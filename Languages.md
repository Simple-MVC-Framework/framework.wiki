A language class exists inside the system/Core folder, this class have 2 methods:

* **load** - Loads the language file, can return the data and set the language to use
* **get** - return an language string if it exists, else it will return the value passed

Inside the system/Core/Controller.php file the class is instantiated, resulting in $this->language being available to all controllers.

To use a language inside a controller use the following passing the file to be loaded located in the language/code/filename.php by default the language code will be en.

````php
$this->language->load('file/to/load');
```

The load method can also be passed if the data is to be returned with a true or false and the language code, useful to set a new language on the call:

````php
$this->language->load('file/to/load', 'Nl');
```

The default language can be set in the Config.php file:

````php
//set a default language
define('LANGUAGE_CODE', 'En');
```

Inside the language file set the text, each language should contain the same text in their own language for instance:

````php
//En
$lang['welcomeMessage'] = 'Hello, welcome from the welcome controller!';

//Nl
$lang['welcomeMessage'] = 'Hallo, welkom van de welcome controller!';
```

To use the language strings inside a controller, set a data array and call the get method passing the desired string to return:

````php
$data['welcomeMessage'] = $this->language->get('welcomeMessage');
```

Then in the view echo $data['welcomeMessage'] to print the chosen language.

Welcome example

````php 
namespace App\Controllers;

use Core\View;
use Core\Controller;

class Welcome extends Controller
{
    /**
     * call the parent construct
     */
    public function __construct()
    {
        parent::__construct();
        $this->language->load('Welcome');
    }

    /**
     * define page title and load template files
     */
    public function index()
    {
        $data['title'] = 'Welcome';
        $data['welcomeMessage'] = $this->language->get('welcomeMessage');

        View::rendertemplate('header', $data);
        View::render('Welcome/Welcome', $data);
        View::rendertemplate('footer', $data);
    }

}
```

### Language Changer

Languages can be changed by settings the language code in app/Config.php that's a system wide change, to enable a language change for a user a language changer can be used. A new route exists as of 3.3.0:

````php
Router::any('language/(:any)', 'App\Controllers\Language@change');
```

This allows for routes like these:

````html
<a href='<?=DIR;?>language/cs'>Czech</a>
<a href='<?=DIR;?>language/en'>English</a>
<a href='<?=DIR;?>language/de'>German</a>
<a href='<?=DIR;?>language/fr'>French</a>
<a href='<?=DIR;?>language/it'>Italian</a>
<a href='<?=DIR;?>language/nl'>Dutch</a>
<a href='<?=DIR;?>language/pl'>Polish</a>
<a href='<?=DIR;?>language/ro'>Romanian</a>
<a href='<?=DIR;?>language/ru'>Russian</a>
```

Then each link when clicked will change the language for that user, the language code is stored in a session which falls back to a cookie.