A new class, called **Core\Redirect**, built on top of **Core\Response**, which permit in Route Filters or Controller Methods commands like:

````php
// Create a Redirect Response to a location within the application
return Redirect::to('user/profile');

// Create a Redirect Response with a 301 status code
return Redirect::to('user/profile', 301);

// Create a Redirect Response and flash to the Session
return Redirect::to('profile')->with('message', 'Welcome Back!');
```