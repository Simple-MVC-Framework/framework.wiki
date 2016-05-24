All the classes of the **Auth** system live in the namespace **\Auth\** and is implemented as a reference structure for User Authentication in the **\App\** namespace.

To note that additional Route Filters are added, to support this reference implementation and the proper configuration of **Helpers\Encrypter** is needed, as a valid ENCRYPT_KEY, is required.

Being a Users Management, of course, a Database is required and in **scripts/nova_users.sql** you will find the associated MySQL dump for the users Table.

The **App\Controllers\Users** implements also a small private area for the authenticated User. As in a simple Dashboard and a Profile page, where the users have the ability to change their password.

**Important: This uses the Database API (not the Database helper) living in the namespace \Database\, then if you choose to use this Auth System, you should use that new Database API in the whole application and to not touch the Helpers\Database instances.**

The used Users Model and the Database's Connection should be configured to return objects (stdClass instances) for data Records, this is also the default. It doesn't work if the used Model return named arrays for Records.

The reference implementation contains a class called **App\Controllers\Users** which control the Users log in and log out, as a base for your Users management.

The main Auth System classes are:

* **Auth\Auth** - aliased as \Auth, which contains a simple manager of the current Guard instance.

* **Auth\Guard** - the Authentication Guard, which handle the User authentication.

* **Auth\Model** - an Users base Model, built on top of Database\Model and configurable via a Config entry.

The offered services are: User Login with remembering - the solution use a strong encrypted Cookie for remembering the authenticated user. I.e.

````php
// Prepare the Authentication credentials.
$credentials = array(
    'username' => Request::post('username'),
    'password' => Request::post('password')
);

// Prepare the 'remember' parameter.
if (Request::post('remember') == 'on') {
    $remember = true;
} else {
    $remember = false;
}

if(Auth::attempt($credentials, $remember)) {
    // User is authenticated there.
}
````

User Logout - using a simple command:

````php
Auth::logout();
//Authentication check, via a boolean command:

if(Auth::check()) {
    // User is authenticated there.
}
```

Current User information - the Auth have the ability to retrieve the authenticated User information, in a stdClass instance, fetched via PDO::FETCH_OBJ. No ORM Entities or data arrays are supported.

````php
if(Auth::check()) {
    // User is authenticated there, retrieve its Record.
    $user = Auth::user();

   // Do something cool there.
}
```

Finally, to note that this Auth System does NOT offer support for User Registration or Credentials Recovery, being all about a simple, yet secure and strong, User Authentication.