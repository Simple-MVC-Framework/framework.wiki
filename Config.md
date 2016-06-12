- [Config](#config)
- [App](#app)
- [Auth](#auth)
- [Cache](#cache)
- [Database](#database)
- [Languages](#languages)
- [Mail](#mail)
- [Modules](#modules)
- [Routing](#routing)
- [Session](#session)

##Config

Settings for the framework setup in **app/Config.php**

Set the timezone to your local

````php
date_default_timezone_set('Europe/London');
```

Next, set the application web URL, Once the **SITEURL** is set it can be used to get the application address.

````php
define('SITEURL', 'http://example.com/');
```

Set the **base URL​** if on the root of a domain it's a single **'/'** otherwise it's **/foldername/**

````php
define('DIR', '/');
```

If using a database the database credentials will need adding:

````php
define('DB_TYPE', 'mysql');
define('DB_HOST', 'localhost');
define('DB_NAME', 'database name');
define('DB_USER', 'root');
define('DB_PASS', 'root');
define('PREFIX', 'nova_');
```

The prefix is optional but **highly recommended**, it's very useful when sharing databases with other applications, to avoid conflicts. The prefix should be the starting pattern of all table names like **nova_**users

Nova provides a **session helper** class, in order to avoid session conflicts a prefix is used.

````php
define('SESSION_PREFIX', 'nova_');
```

The following tells the framework what theme folder to use for views

````php
define('TEMPLATE','default');
```

Set the default language
````
define('LANGUAGE_CODE', 'en');
````

set the application name:
````
define('SITETITLE', 'Nova');
````

Set encryption key - used for encrypting cookies
````
define('ENCRYPT_KEY', '');
````

By default errors are logged but not displayed, to display them set this to true
````
Config::set('logger', array(
    'displayErrors' => false,
));
````

The default theme comes with a profiler, similar to browsers inspector to turn on:
````
Config::set('profiler', array(
    'useForensics' => false,
    'withDatabase' => false,
));
````

#App

Turn debugging on by setting to true
````php
'debug' => false
````

Assign the defined site url
````php
'url'  => SITEURL
````

Assign the site name
````php
'name' => SITETITLE
````

Turn on multilingual support
````
'multilingual' => false,

'locale' => LANGUAGE_CODE
````

Assign encryption key
````php
key' => ENCRYPT_KEY
````

Turn on csrf
````php
'csrf' => true
````

Service providers
````php
'providers' => array(
    'Auth\AuthServiceProvider',
    'Cache\CacheServiceProvider',
    'Routing\RoutingServiceProvider',
    'Cookie\CookieServiceProvider',
    'Database\DatabaseServiceProvider',
    'Encryption\EncryptionServiceProvider',
    'Hashing\HashServiceProvider',
    'Log\LogServiceProvider',
    'Mail\MailServiceProvider',
    'Pagination\PaginationServiceProvider',
    'Auth\Reminders\ReminderServiceProvider',
    'Session\SessionServiceProvider',
    'Validation\ValidationServiceProvider',
)
````

Set manifest path
````php
'manifest' => STORAGE_PATH
````

Set alias paths
````php
'aliases' => array(
    // The Core Tools.
    'Errors'        => '\Core\Error',

    // The Helpers.
    'Mail'          => '\Helpers\Mailer',
    'Assets'        => '\Helpers\Assets',
    'Csrf'          => '\Helpers\Csrf',
    'Date'          => '\Helpers\Date',
    'Document'      => '\Helpers\Document',
    'Encrypter'     => '\Helpers\Encrypter',
    'FastCache'     => '\Helpers\FastCache',
    'Form'          => '\Helpers\Form',
    'Ftp'           => '\Helpers\Ftp',
    'GeoCode'       => '\Helpers\GeoCode',
    'Hooks'         => '\Helpers\Hooks',
    'Inflector'     => '\Helpers\Inflector',
    'Number'        => '\Helpers\Number',
    'RainCaptcha'   => '\Helpers\RainCaptcha',
    'ReservedWords' => '\Helpers\ReservedWords',
    'SimpleCurl'    => '\Helpers\SimpleCurl',
    'TableBuilder'  => '\Helpers\TableBuilder',
    'Tags'          => '\Helpers\Tags',
    'Url'           => '\Helpers\Url',

    // The Forensics Console.
    'Console'       => '\Forensics\Console',

    // The Support Classes.
    'Arr'           => '\Support\Arr',
    'Str'           => '\Support\Str',

    // The Support Facades.
    'App'           => '\Support\Facades\App',
    'Auth'          => '\Support\Facades\Auth',
    'Cache'         => '\Support\Facades\Cache',
    'Config'        => '\Support\Facades\Config',
    'Cookie'        => '\Support\Facades\Cookie',
    'Crypt'         => '\Support\Facades\Crypt',
    'DB'            => '\Support\Facades\Database',
    'Event'         => '\Support\Facades\Event',
    'Hash'          => '\Support\Facades\Hash',
    'Input'         => '\Support\Facades\Input',
    'Language'      => '\Support\Facades\Language',
    'Mailer'        => '\Support\Facades\Mailer',
    'Paginator'     => '\Support\Facades\Paginator',
    'Password'      => '\Support\Facades\Password',
    'Redirect'      => '\Support\Facades\Redirect',
    'Request'       => '\Support\Facades\Request',
    'Response'      => '\Support\Facades\Response',
    'Session'       => '\Support\Facades\Session',
    'Validator'     => '\Support\Facades\Validator',
    'Log'           => '\Support\Facades\Log'
)
````

#Auth

Configuration options for use within the Auth system.

Set default authentication driver, can be database or extended
````php
'driver' => 'extended'
````

Set authentication model
````php
'model' => 'App\Models\User'
````

Set authentication table
````php
'table' => 'users'
````

Password Reminder Settings
````php
/*
| Here you may set the settings for password reminders, including a view
| that should be used as your password reminder e-mail. You will also
| be able to set the name of the table that holds the reset tokens.
|
| The "expire" time is the number of minutes that the reminder should be
| considered valid. This security feature keeps tokens short-lived so
| they have less time to be guessed. You may change this as needed.
|
*/
'reminder' => array(
    'email'  => 'Emails/Auth/Reminder',
    'table'  => 'password_reminders',
    'expire' => 60,
)
````

#cache

Set Default storage, options:
*. ssdb 
*. predis
*. redis
*. mongodb 
*. files
*. sqlite 
*. auto
*. apc
*. wincache
*. xcache
*. memcache 
*. memcached


````php
'storage'   =>  'files'
````

Default Path for Cache on HDD. Use full PATH like /home/username/cache. Keep it blank '', it will automatic setup for you.

Set path
````php
'path' =>  STORAGE_PATH .'Cache' , // default path for files
'securityKey' =>  '',
````


#Database

#Languages

#Mail

#Modules

#Routing

#Session